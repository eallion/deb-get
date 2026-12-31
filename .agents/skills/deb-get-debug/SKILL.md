---
name: deb-get-debug
description: eallion/deb-get 的 bug 修复技巧。修复桌面图标、Electron setuid、二进制改名、便携应用 launcher、GPG 验签、资产命名、上游重名/删库以及 Actions 通知问题时加载。
---

# deb-get Bug 修复技巧

基于近期真实修复整理。修复前先确认根因和上游官方数据，不要凭经验猜。

## 通用排查流程

1. 读报错/现象，确认是包脚本、deb 内容、上游资产还是 workflow 的问题。
2. 查上游官方数据：
   - GitHub Release 实际资产名、tag、prerelease
   - 官方下载页/更新 manifest 的 URL 与版本
   - 官方 APT 源的 `dists/<suite>/binary-<arch>/Packages`
   - 官方 `01-main` manifest 是否已有同名包
3. 用真实数据模拟，不只看脚本语法。
4. 最小改动修复，同步 README/说明；清理临时文件后本地提交。
5. 验证前不要声称修复成功；记录实际命令输出。

## 桌面集成问题

### Dash/应用菜单没有图标

`Icon=foo` 只是图标名称，deb 必须实际安装图标文件：

```text
/usr/share/icons/hicolor/scalable/apps/foo.svg
```

- 不要用占位图代替官方图标；使用上游官方品牌资源（例如 Google `favicon.svg`、Tor styleguide 的 Tor Browser stable SVG）。
- 修复后 `dpkg-deb -c` 确认图标文件存在，且 `.desktop` 的 `Icon=` 与文件名一致。
- 已安装用户需要 `deb-get reinstall <pkg>` 才会拿到新图标。

### Electron chrome-sandbox 权限

Electron 需要：

```text
-rwsr-xr-x root/root ... chrome-sandbox
```

在 `post_download()` 里、`dpkg-deb --build --root-owner-group` 之前：

```bash
chmod 4755 "${tmp}/pkg/opt/Antigravity/chrome-sandbox"
```

`--root-owner-group` 负责 root 属主，但不会自动补 setuid 位。

### 上游二进制改名

Antigravity 2.42.0 将 Linux 主程序 `antigravity` 改为 `antigravity-app`，官方 changelog 未说明。修复：

- 保留旧路径兼容链接：
  ```bash
  ln -sf antigravity-app "${tmp}/pkg/opt/Antigravity/antigravity"
  ```
- desktop `Exec` 使用新路径或通过兼容链接。
- 不要硬编码旧二进制名而不检查 tarball 实际文件列表。

### 便携/自更新应用的 launcher 模式

Tor Browser 这类应用程序、配置、数据都在安装目录且必须用户可写；直接装 `/opt`（root 所有）会让内置更新失效。

- deb 只装启动器 + desktop + 图标。
- 首次运行时下载、验签、解压到 `~/.local/share/<app>`。
- 后续更新交给应用内置更新器，不把浏览器版本写进 deb 版本号。
- 执行 `start-tor-browser.desktop` 前必须 `cd` 到安装目录，否则其 shebang `#!/usr/bin/env ./Browser/execdesktop` 会因相对路径找不到而失败。

## 下载与验签问题

- 上游元数据接口可能变更：`downloads.json` 可能标 deprecated，优先查当前接口（如 `download-linux-x86_64.json`）。
- GPG 验签不能只看 `Good signature`：
  - 硬编码主密钥指纹并校验 keyring 中存在该指纹；
  - 签名可能由 signing subkey 生成；`gpg --status-fd 1 --verify` 的 `VALIDSIG` **最后一个字段**才是主密钥指纹，不能只比较第一个字段；
  - 使用临时 `GNUPGHOME`；
  - 验签失败必须在解压前退出；
  - 下载失败要给出明确错误，不静默重试；curl/gpg 尊重 `https_proxy`。

## 上游/包脚本问题

### 官方 01-main 脚本失效，本仓库覆盖

`antigravity` 官方脚本仍匹配 `Antigravity.deb`，而 Google manifest 只提供 AppImage/tarball，导致 `URL=` 报错。

- 本仓库用不同包名维护（`antigravity-app`），并在 `eallion/overrides` 登记；
- deb control 写 `Conflicts: antigravity`、`Replaces: antigravity`；
- `post_download` 清理 `/etc/deb-get/installed` 里旧的 `antigravity` 跟踪行，避免 `deb-get update` 继续跑坏脚本；
- 不能只靠同包名覆盖官方坏脚本，`update` 仍可能处理官方源。

### 资产命名错误

必须按真实资产名写正则，不要凭经验：

- `globalping_1.7.0_linux_amd64.deb` 使用下划线 `linux_amd64`；
- `tailremote` 上游 v2.6.1 起只发布无版本号 `tailremote-amd64.deb` / `tailremote-arm64.deb`，版本从 Release tag 提取；
- 过滤 `.blockmap`，只取 `.deb`；
- 先模拟 cache 过滤后 `URL`/`VERSION_PUBLISHED` 是否为空。

### 上游仓库删除或官方收录

- 上游 404：删除包脚本、manifest 行、README 表格行及所有引用。
- 官方 `01-main` 收录同名同软件包：删除本仓库副本，更新 README 特殊说明和编号；`eallion/overrides` 只在仍有覆盖包时保留。
- 两个同名项目：查官方生态目录确认正主（例如 ArtCraft launcher 目录的 `repo` 字段）。

## Actions 通知问题

- 条件：仅当 `steps.check.outputs.has_overlap == 'true'` 时通知；无重名不发邮件。
- 检测到重名后无论检查成功/失败都通知：
  - 通知相关步骤使用 `if: always() && ...`
  - 依赖的「检查通知配置」步骤也必须 `if: always()`，否则前一步失败时其输出为空，通知步骤被跳过
  - 邮件/正文追加 `检查结果` 与运行链接
- 不要擅自更换发信配置：用户明确只改通知逻辑时保留原 SMTP/`action-send-mail` 配置；若要改 Resend，先确认用户要求。
- 若使用 Resend SMTP：`SMTP_HOST=smtp.resend.com`，`SMTP_USER=resend`，`SMTP_PASS` 填 API Key；发件地址必须单独用 `MAIL_FROM_ADDRESS`，不能复用 `SMTP_USER`。
- 邮件步骤保持 `continue-on-error: true`；PushPlus 缺少 `PUSHPLUS_URL` 时 warning 跳过。
- 修改 workflow 后必须：
  - `python3 -c 'import yaml; yaml.safe_load(...)'` 校验 YAML
  - 提取 shell 步骤 `bash -n`
  - 用假 curl 拦截验证 jq payload，不实际发信

## Git 历史修复

- 本地提交可能已被用户推送到远端；amend 前先 `git ls-remote origin refs/heads/main` 与 `git rev-parse HEAD^` 比对。
- 已推送提交不要 amend/改写历史；基于 `origin/main` 新增 commit。
- 禁止 `git reset` / `git rebase`；如需要把本地提交重新接到 `origin/main`，使用 `git commit-tree` + `git update-ref` 构造新提交。

## 修复完成检查

- `bash -n` 所有改动包脚本；`dpkg-deb -c` 检查权限/图标/桌面项。
- manifest ↔ packages 双向一致；README 表格行数与 manifest 一致。
- `scripts/check-upstream --no-fail` 通过，`--prune` 为 0 或预期值。
- 清理 `/tmp/opencode` 临时目录与仓库内 `report.md` 等生成文件。
- 本地提交（不推送），汇报 commit hash 与实际验证输出。
