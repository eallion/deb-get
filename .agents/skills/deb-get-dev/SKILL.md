---
name: deb-get-dev
description: eallion/deb-get 仓库开发规范。新增、修改、删除 deb-get 软件包脚本，或维护 manifest、README、overrides、scripts 与 GitHub Actions 前加载。
---

# deb-get 开发规范

适用于 `/home/eallion/WorkSpace/deb-get` 的软件包与自动化维护。

## 硬性规则

- 只在当前仓库工作；禁止 `git push`、`git rebase`、`git reset`；临时文件只放 `/tmp/opencode`。
- 包脚本放在 `eallion/packages/`，**无 shebang、无 `.sh` 后缀**，文件名必须等于上游 deb 的 `Package` 字段，不是仓库名或应用显示名：
  - `jsdelivr/globalping-cli` → `globalping`
  - `LewisOrton/tailremote` → `tailremote`
  - `margbug01/MyDouyin` → `mydouyin`
  - `yetone/alma-releases` → `alma`
- 新增前先查官方 `01-main` 是否已有同名包：
  ```bash
  curl -fsSL https://raw.githubusercontent.com/wimpysworld/deb-get/main/01-main/manifest | grep -x '<pkg>'
  ```
- 同一软件但使用不同包名维护时，必须写入 `eallion/overrides`，并在 README 说明有意覆盖（例如 `antigravity-app` 对应官方 `antigravity`）。
- 修改包脚本后同步：
  - `eallion/manifest`：字母序插入/删除
  - `README.md`：软件清单表格行；必要时同步「特殊软件与版本选择说明」及章节编号
- 提交信息沿用仓库风格：`feat: <pkg>`、`fix(<scope>): ...`、`chore: ...`、`docs: ...`。
- 提交前必须跑第 4 节校验；通过后主动本地提交，不推送。

## 包脚本模式

### 1. GitHub Release 标准 `.deb`

参考 `tailremote`、`globalping`、`alma`：

```bash
DEFVER=1
ARCHS_SUPPORTED="amd64 arm64"

get_github_releases "<owner>/<repo>" "latest"

if [ "${ACTION}" != "prettylist" ]; then
    case "${HOST_ARCH}" in
        amd64) TARGET_ARCH="amd64" ;;
        arm64) TARGET_ARCH="arm64" ;;
        *) TARGET_ARCH="" ;;
    esac

    if [ -n "${TARGET_ARCH}" ]; then
        URL=$(grep -E "browser_download_url.*/<asset>-[^\"/]*-linux-${TARGET_ARCH}\.deb\"" "${CACHE_FILE}" 2>/dev/null | head -n 1 | cut -d '"' -f 4)
        VERSION_PUBLISHED=$(cut -d '/' -f 8 <<< "${URL}" | sed -E 's/^v//')
    fi
fi
```

- 资产匹配必须用实际 Release 的命名验证：
  - `globalping_1.7.0_linux_amd64.deb`（`linux_amd64` 下划线，不是 `linux-amd64`）
  - `tailremote_2.4.0_amd64.deb`（同时存在无版本号 `tailremote-amd64.deb`，必须匹配带版本号的下划线形式）
  - 排除 `.blockmap`
- 只有上游提供对应架构 `.deb` 时才写入 `ARCHS_SUPPORTED`（例如 `mydouyin` 当前只有 amd64）。
- 上游无稳定版、只有 nightly 时使用列表模式（不带 `"latest"`），包名使用 `<id>-nightly`，版本把 `-` 转为 `~`。

### 2. 上游无 `.deb`，用 `post_download` 包装

参考 `antigravity-app`、`tor-browser`：

- 下载的是 tar.gz / AppImage / 裸二进制时，`FILE="<pkg>.deb"`，在 `post_download()` 中解包/构建最小 deb：
  - 建 `DEBIAN/control`，`Package` 必须与脚本名一致
  - 使用 `${ELEVATE} dpkg-deb --build --root-owner-group ...`
  - 失败路径清理 `${tmp}`
- 桌面应用必须安装：
  - `/usr/share/applications/<name>.desktop`
  - 对应的 `/usr/share/icons/hicolor/.../<Icon 名>` 图标文件；`Icon=` 只是名称，**不会自动找到图标**
- Electron 应用注意：
  - `chrome-sandbox` 必须 `root:root` 且 `4755`；在 `dpkg-deb --build` 前 `chmod 4755`
  - 二进制改名时保留兼容链接（例如 `/opt/Antigravity/antigravity -> antigravity-app`）
- 便携/自更新应用（Tor Browser）不要把程序装到 root 所有的 `/opt`；deb 只装 launcher，首次运行时下载并验签到用户目录。

### 3. 官方 APT 源

参考 `tor`：

```bash
ASC_KEY_URL="https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc"
APT_LIST_NAME="torproject"
APT_REPO_URL="https://deb.torproject.org/torproject.org ${UPSTREAM_CODENAME} main"
CODENAMES_SUPPORTED="jammy noble resolute bookworm trixie forky sid"
```

- 必须查官方仓库 `dists/` 实际存在的 suite，不能凭感觉写 `CODENAMES_SUPPORTED`。
- 确认目标 suite 和架构在 `binary-<arch>/Packages` 中确实有包。
- 跨架构/多发行版复杂依赖（例如需要 `dpkg --add-architecture i386` 的 Steam）不适合直接做成 deb-get 包。

### 4. 上游已收录或仓库删除

- 官方 `01-main` 新增同名同软件包：删除本仓库副本及 manifest、README 行、相关说明，避免 `check-upstream` 报重复。
- 上游 GitHub 仓库 404/已删除：删除包脚本、manifest、README 行及所有引用，重新跑校验。
- 两个项目同名时先找官方生态目录确认正主（例如 ArtCraft launcher 目录的 `repo` 字段决定 MailCraft 来源）。

## 校验与提交

```bash
# 语法
for p in eallion/packages/*; do bash -n "$p"; done

# manifest ↔ packages 双向一致
tail -n +2 eallion/manifest | while read -r p; do [ -f "eallion/packages/$p" ] || echo "MISSING $p"; done
for p in eallion/packages/*; do grep -qx "$(basename "$p")" eallion/manifest || echo "UNLISTED $p"; done

# 上游重复检查
scripts/check-upstream --no-fail
scripts/check-upstream --prune | sed '/^$/d' | wc -l
```

新增包还必须：

1. 下载真实 Release 资产并用 `dpkg-deb -f` 检查 `Package`、`Version`、`Architecture`、`Depends`。
2. 用真实 Release JSON 模拟 deb-get 过滤逻辑，确认 `VERSION_PUBLISHED` 和 `URL` 对 `amd64` / `arm64` 正确。
3. 若用 `post_download`，在 `/tmp/opencode` 实际生成一次 deb，`dpkg-deb -c` 检查内容/权限。
4. `apt-get -s install /tmp/opencode/.../pkg.deb` 模拟依赖解析。
5. 清理 `/tmp/opencode` 临时文件后提交。

## 提交前注意

- `git ls-remote origin refs/heads/main` 确认远端是否已包含当前提交；已推送的提交不要 amend/改写历史，新增后续 commit。
- 不要提交 `report.md`、`*.deb`、`*.json_extract`、临时脚本等生成文件。
- 提交后汇报：包名、架构、匹配规则、版本提取方式、校验结果、commit hash、未推送状态。

相关 bug 修复清单见 `deb-get-debug` skill。
