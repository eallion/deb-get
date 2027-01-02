# eallion/deb-get

基于 [deb-get](https://github.com/wimpysworld/deb-get) 的个人第三方软件包扩展仓库（External Repository）。

本仓库仅提供软件包解析与抓取定义，不存储任何 `.deb` 实体文件。所有安装包均在客户端执行时通过 GitHub API 或官方节点动态解析并下载自官方 Release。

## 客户端接入方式

在 Ubuntu 客户端执行以下命令添加本仓库：

```bash
echo "https://raw.githubusercontent.com/eallion/deb-get/main/eallion" | sudo tee /etc/deb-get/eallion.repo
sudo deb-get update
```

## 基础使用（标准软件）

对于标准软件，直接执行对应的安装命令即可，后续通过 `sudo deb-get upgrade` 自动追踪更新。

以 `anyzone` 为例：

```bash
# 安装
sudo deb-get install anyzone

# 全量更新
sudo deb-get update
sudo deb-get upgrade
```

## 已收录软件清单

| 软件名 (APP) | 上游来源 | 基础安装命令 |
| :--- | :--- | :--- |
| `alma` | [yetone/alma-releases](https://github.com/yetone/alma-releases) | `sudo deb-get install alma` |
| `anicraft` | [storytold/anicraft](https://github.com/storytold/anicraft) | `sudo deb-get install anicraft` |
| `antigravity-app` | [antigravity.google](https://antigravity.google) | `sudo deb-get install antigravity-app` |
| `anyzone` | [eallion/anyzone](https://github.com/eallion/anyzone) | `sudo deb-get install anyzone` |
| `artcraft-launcher` | [storytold/craft-launcher](https://github.com/storytold/craft-launcher) | `sudo deb-get install artcraft-launcher` |
| `brows3` | [rgcsekaraa/brows3](https://github.com/rgcsekaraa/brows3) | `sudo deb-get install brows3` |
| `cadcraft` | [storytold/cadcraft](https://github.com/storytold/cadcraft) | `sudo deb-get install cadcraft` |
| `capy` | [capy.ai](https://capy.ai/download) | `sudo deb-get install capy` |
| `craft-anything` | [storytold/craft-anything](https://github.com/storytold/craft-anything) | `sudo deb-get install craft-anything` |
| `designcraft` | [storytold/designcraft](https://github.com/storytold/designcraft) | `sudo deb-get install designcraft` |
| `easytier` | [EasyTier/Easytier](https://github.com/EasyTier/Easytier) | `sudo deb-get install easytier` |
| `effectcraft` | [storytold/effectcraft](https://github.com/storytold/effectcraft) | `sudo deb-get install effectcraft` |
| `figcraft` | [storytold/figcraft](https://github.com/storytold/figcraft) | `sudo deb-get install figcraft` |
| `filmcraft` | [storytold/filmcraft](https://github.com/storytold/filmcraft) | `sudo deb-get install filmcraft` |
| `flclash` | [chen08209/FlClash](https://github.com/chen08209/FlClash) | `sudo deb-get install flclash` |
| `fluxdown` | [zerx-lab/FluxDown](https://github.com/zerx-lab/FluxDown) | `sudo deb-get install fluxdown` |
| `freeai-desktop` | [freeai.com](https://www.freeai.com) | `sudo deb-get install freeai-desktop` |
| `freecode-desktop` | [freecode.sh](https://freecode.sh) | `sudo deb-get install freecode-desktop` |
| `genoffice` | [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | `sudo deb-get install genoffice` |
| `globalping` | [jsdelivr/globalping-cli](https://github.com/jsdelivr/globalping-cli) | `sudo deb-get install globalping` |
| `kubo` | [ipfs/kubo](https://github.com/ipfs/kubo) | `sudo deb-get install kubo` |
| `lightcraft` | [storytold/lightcraft](https://github.com/storytold/lightcraft) | `sudo deb-get install lightcraft` |
| `linuxqq` | [im.qq.com](https://im.qq.com/linuxqq/) | `sudo deb-get install linuxqq` |
| `loopcraft-nightly` | [storytold/loopcraft](https://github.com/storytold/loopcraft) | `sudo deb-get install loopcraft-nightly` |
| `magpie` | [yetone/magpie](https://github.com/yetone/magpie) | `sudo deb-get install magpie` |
| `magpie-daily` | [yetone/magpie](https://github.com/yetone/magpie) | `sudo deb-get install magpie-daily` |
| `magpie-every` | [yetone/magpie](https://github.com/yetone/magpie) | `sudo deb-get install magpie-every` |
| `materialcraft` | [storytold/materialcraft](https://github.com/storytold/materialcraft) | `sudo deb-get install materialcraft` |
| `moke` | [talebook/moke](https://github.com/talebook/moke) | `sudo deb-get install moke` |
| `motty` | [t8y2/motty](https://github.com/t8y2/motty) | `sudo deb-get install motty` |
| `mydouyin` | [margbug01/MyDouyin](https://github.com/margbug01/MyDouyin) | `sudo deb-get install mydouyin` |
| `mygit` | [Binaryify/MyGit](https://github.com/Binaryify/MyGit) | `sudo deb-get install mygit` |
| `notecraft` | [AlienTechSoftware/notecraft](https://github.com/AlienTechSoftware/notecraft) | `sudo deb-get install notecraft` |
| `orca-ide` | [stablyai/orca](https://github.com/stablyai/orca) | `sudo deb-get install orca-ide` |
| `oxideterm` | [AnalyseDeCircuit/oxideterm](https://github.com/AnalyseDeCircuit/oxideterm) | `sudo deb-get install oxideterm` |
| `piclist` | [Kuingsmile/piclist](https://github.com/Kuingsmile/piclist) | `sudo deb-get install piclist` |
| `qoder` | [qoder.com](https://qoder.com) | `sudo deb-get install qoder` |
| `qoder-cn` | [qoder.cn](https://qoder.cn) | `sudo deb-get install qoder-cn` |
| `qoder-cn-ide` | [qoder.cn](https://qoder.cn) | `sudo deb-get install qoder-cn-ide` |
| `qoder-ide` | [qoder.com](https://qoder.com) | `sudo deb-get install qoder-ide` |
| `river-pilot` | [river.ai/pilot](https://river.ai/pilot) | `sudo deb-get install river-pilot` |
| `soundcraft` | [storytold/soundcraft](https://github.com/storytold/soundcraft) | `sudo deb-get install soundcraft` |
| `stashwick` | [wolgy/Stashwick](https://github.com/wolgy/Stashwick) | `sudo deb-get install stashwick` |
| `stencilcraft-nightly` | [storytold/stencilcraft](https://github.com/storytold/stencilcraft) | `sudo deb-get install stencilcraft-nightly` |
| `switch-hosts` | [oldj/switchHosts](https://github.com/oldj/switchHosts) | `sudo deb-get install switch-hosts` |
| `tailremote` | [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | `sudo deb-get install tailremote` |
| `texturecraft` | [storytold/texturecraft](https://github.com/storytold/texturecraft) | `sudo deb-get install texturecraft` |
| `tor` | [torproject.org](https://www.torproject.org/) | `sudo deb-get install tor` |
| `tor-browser` | [torproject.org](https://www.torproject.org/) | `sudo deb-get install tor-browser` |
| `variety` | [varietywalls/variety](https://github.com/varietywalls/variety) | `sudo deb-get install variety` |
| `winc` | [DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc) | `sudo deb-get install winc` |
| `workbuddy` | [workbuddy.cn](https://www.workbuddy.cn) | `sudo deb-get install workbuddy` |
| `workbuddy-code` | [workbuddy.cn/cli](https://www.workbuddy.cn/cli/) | `sudo deb-get install workbuddy-code` |
| `zcode` | [zcode.z.ai](https://zcode.z.ai) | `sudo deb-get install zcode` |

---

## 版本通道选择（正式版与测试版）

### 默认通道：锁定稳定正式版
所有 GitHub 托管的软件包默认均通过过滤规则自动排除 `alpha`、`beta`、`rc`、`preview`、`dev`、`nightly` 构建，确保默认安装和升级时仅拉取正式发布的稳定版本。

### 可选通道：体验预发布/测试版
如果需要安装或测试上游的最新 Alpha / Beta / Pre-release 版本，可以在执行命令时通过环境变量指定通道：

```bash
# 方式 1：指定 beta 通道
sudo DEBGET_CHANNEL=beta deb-get install <app>

# 方式 2：开启预发布标记
sudo DEBGET_PRERELEASE=1 deb-get install <app>
```

> **注意**：由于 `sudo` 默认会重置环境变量，若希望临时传入的环境变量生效，请确保已按照下方说明配置了 `/etc/sudoers.d/debget_token` 中的环境变量保留规则。

---

## GitHub API 请求配额与速率限制优化

### 背景与限流说明
GitHub API 对未提供认证 Token 的匿名 IP 请求限制为 **60 次/小时**。当收录的软件较多或频繁运行 `deb-get update` 时，容易触发 HTTP 403 速率限制（Rate Limit Exceeded）。

配置 GitHub Personal Access Token（经典 Token 仅需默认读取权限或无 scope 的细粒度 Token 即可）后，API 请求配额将直接提升至 **5000 次/小时**。

### 第一步：配置 Sudo 环境变量保留（必须执行）
Ubuntu 的 `sudo` 默认启用了安全策略 `env_reset`，**执行任何 `sudo` 命令时都会强制清空自定义环境变量**（包括从 `/etc/environment` 或用户 Shell 中导出的变量）。

因此，必须配置一行 Sudoers 白名单规则，允许 `sudo` 保留 `DEBGET_TOKEN` 及可选通道变量：

```bash
echo 'Defaults env_keep += "DEBGET_TOKEN DEBGET_CHANNEL DEBGET_PRERELEASE"' | sudo tee /etc/sudoers.d/debget_token
```

> 配置此白名单后，无论通过以下哪种方式设置变量，执行 `sudo deb-get update` 或 `sudo DEBGET_CHANNEL=beta deb-get install <app>` 时都能正常读取变量，无需每次手动添加 `-E` 参数。

---

### 第二步：选择环境变量注入方式

#### 方案 A：跨 Shell 统一标准方案（推荐）
直接将 Token 写入系统级环境配置文件 `/etc/environment`（注意：**值不要加引号**，`pam_env` 不保证剥离引号）：

```bash
echo 'DEBGET_TOKEN=ghp_你的GitHubToken' | sudo tee /etc/environment
```

* **优势**：
  * 符合 POSIX 与 Linux PAM 标准；
  * **完全跨 Shell 兼容**：对 Fish、Bash、Zsh 均原生通用，登录系统后自动全局生效。
* **注意**：
  * `/etc/environment` 由 PAM（`pam_env`）在**登录会话**时读取。修改后需**注销并重新登录**（或重启）才会生效；已打开的 Shell 终端不会自动刷新，`sudo deb-get update` 读取的是 Shell 启动时的环境快照；
  * 若此前曾在 `systemd --user` 环境（`systemctl --user set-environment`）设置过同名变量，图形会话内的进程会优先使用 systemd 环境的值，请一并清除（`systemctl --user unset-environment DEBGET_TOKEN`），避免与 `/etc/environment` 不一致。

#### 方案 B：各 Shell 独立配置方案
如果偏好在个人用户的 Shell 配置中独立维护：

* **Fish**（编辑 `~/.config/fish/config.fish`）：
  ```fish
  set -gx DEBGET_TOKEN "ghp_你的GitHubToken"
  ```
* **Bash**（编辑 `~/.bashrc`）：
  ```bash
  export DEBGET_TOKEN="ghp_你的GitHubToken"
  ```
* **Zsh**（编辑 `~/.zshrc`）：
  ```zsh
  export DEBGET_TOKEN="ghp_你的GitHubToken"
  ```

*(注：如果未执行上述第一步的 sudoers 白名单配置，则每次运行命令必须使用 `sudo -E deb-get update` 显式透传环境变量)*

---

## 特殊软件与版本选择说明

针对上游存在多版本、不同架构变体或非 GitHub 托管的特殊场景，本仓库作了如下区分与处理：

### 1. EasyTier：核心服务（CLI）
* **说明**：去中心化 Mesh VPN 核心服务（CLI / 无头环境 / 服务器）。上游的 GUI 包 `easytier-gui` 已由 deb-get 官方 `01-main` 收录，本仓库只保留 `easytier` 核心服务。
* **安装方式**：
  ```bash
  sudo deb-get install easytier
  ```

### 2. Linux QQ：腾讯官方动态直链与验签
* **特性说明**：Linux QQ 非 GitHub 托管，由腾讯 CDN 官方维护，下载直链具有防盗链动态过期签名。
* **处理逻辑**：脚本内已内置自动化请求腾讯官方 RPC 验签接口（`UrlSign/GetSign`），确保拉取到的直链带有有效时效安全参数。
* **安装方式**：
  ```bash
  sudo deb-get install linuxqq
  ```

### 3. Magpie：官方无 .deb，运行时包装为 deb
* **特性说明**：上游仅发布 `magpie-linux-<arch>` 裸二进制，不提供 `.deb`；且每日多次发版，官方提供了三个更新通道（`magpie update channel stable|daily|every`，见官网文档）。本仓库把三个通道全部做成独立包：
  * **`magpie`（Stable，推荐）**：每周发布 1 个、公开满 3 天的版本，版本来自官网 feed `https://usemagpie.ai/api/latest?channel=stable`；
  * **`magpie-daily`（Daily）**：每天发布 1 个通过测试的版本，feed 为 `https://usemagpie.ai/api/latest?channel=daily`；
  * **`magpie-every`（Every）**：随每个版本发版（每天多次），feed 为 `https://usemagpie.ai/api/latest?channel=every`。
* **包装方式**：脚本在 `post_download` 阶段把官方二进制包装为最小 `.deb`（`/usr/bin/magpie` + 桌面入口）。三个包共用同一个二进制，deb 之间互为 `Conflicts`，同一时刻只能安装其中一个。
* **依赖**：`libwebkit2gtk-4.1-0`、`libgtk-3` 等桌面库，由 deb 的 `Depends` 声明。
* **注意**：通道间切换时版本号可能降低（如 `every`→`stable`），deb-get 不会自动降级，需先 `sudo deb-get remove <旧包>` 再安装目标通道包。
* **安装方式**：
  ```bash
  # 稳定版（每周更新，推荐）
  sudo deb-get install magpie

  # 每日版（每天更新）
  sudo deb-get install magpie-daily

  # 每次发版随更（每天多次）
  sudo deb-get install magpie-every
  ```

### 4. ArtCraft Craft Apps 与 Launcher：本仓库收录的 15 个应用
* **特性说明**：合并 [getartcraft.com/apps](https://getartcraft.com/apps) 与 [craft-launcher](https://github.com/storytold/craft-launcher) 应用目录（launcher-catalog.toml）共 23 个应用（19 个 storytold 官方 + 3 个 community：`solidcraft`、`mailcraft`、`notecraft`）。其中 8 个应用（`deckcraft`、`gridcraft`、`mailcraft`、`pdfcraft`、`photocraft`、`solidcraft`、`vectorcraft`、`wordcraft`）已被 deb-get 官方 `01-main` 收录，本仓库提供剩余 15 个：`anicraft`、`artcraft-launcher`、`cadcraft`、`craft-anything`、`designcraft`、`effectcraft`、`figcraft`、`filmcraft`、`lightcraft`、`loopcraft-nightly`、`materialcraft`、`notecraft`、`soundcraft`、`stencilcraft-nightly`、`texturecraft`。
* **下载来源**：有稳定版的应用使用 GitHub 官方 Release 的 `.deb` 资产（`https://github.com/<owner>/<app>/releases/latest`），资产命名 `linux-x86_64` / `linux-aarch64`，已按 `HOST_ARCH` 映射；仅发布 nightly 构建的应用（`loopcraft`、`stencilcraft` 等）改用 release 列表模式，deb 安装包名为 `*-nightly`。
* **注意**：均为 early alpha / in development 阶段，发布频繁，`deb-get upgrade` 会经常提示更新，属正常现象。部分应用（如 `filmcraft`、`soundcraft`、`effectcraft`、`notecraft`、`loopcraft-nightly`）依赖 `libasound2` 音频库。
* **安装方式**：
  ```bash
  sudo deb-get install anicraft
  sudo deb-get install artcraft-launcher
  sudo deb-get install cadcraft
  sudo deb-get install craft-anything
  sudo deb-get install designcraft
  sudo deb-get install effectcraft
  sudo deb-get install figcraft
  sudo deb-get install filmcraft
  sudo deb-get install lightcraft
  sudo deb-get install loopcraft-nightly
  sudo deb-get install materialcraft
  sudo deb-get install notecraft
  sudo deb-get install soundcraft
  sudo deb-get install stencilcraft-nightly
  sudo deb-get install texturecraft
  ```

### 5. Antigravity App：官方 tarball 包装为 deb
* **特性说明**：deb-get 官方 `01-main` 仍保留 `antigravity` 包，但其脚本按旧版 `.deb` 资产匹配；Google 现在只为 Antigravity App 2.x 发布 Linux tarball，导致官方脚本取不到 URL。本仓库以独立包名 `antigravity-app` 维护，从 Google 官方下载页读取 tarball 链接，在 `post_download` 阶段包装为 deb。
* **兼容处理**：2.42.0 起 Linux 主程序由 `antigravity` 改名为 `antigravity-app`；包内保留 `/opt/Antigravity/antigravity` → `/opt/Antigravity/antigravity-app` 兼容链接，旧桌面项和启动脚本仍可工作。新包通过 `Conflicts`/`Replaces` 替换官方 `antigravity`，并清理 deb-get 的旧跟踪项。
* **有意覆盖**：`antigravity-app` 已登记在 `eallion/overrides`，表示与官方 `01-main` 的 `antigravity` 是同一软件但采用本仓库实现；本地执行 `scripts/check-upstream` 会将其列为有意覆盖。由于包名不同，新的 workflow（按包名对比）不会把它当作重名报告。
* **安装方式**：
  ```bash
  sudo deb-get install antigravity-app
  ```

### 6. Tor Browser：仅打包启动器，浏览器由内置更新器更新
* **设计说明**：Tor Browser 是便携式应用，程序、配置和数据都在安装目录内，且安装目录必须对运行用户可写；如果把 tar 包直接装到 `/opt`（root 所有），内置更新器会失效。因此本 deb 只包含 `/usr/bin/tor-browser` 启动器和桌面入口，首次运行时由启动器下载官方 tar 包并校验 GPG 签名，解压到 `~/.local/share/tor-browser`，之后直接启动；后续版本更新交给 Tor Browser 内置更新器。
* **版本与下载**：启动器版本固定为 `1.0`（与 Tor Browser 版本解耦）；启动器运行时从 `https://aus1.torproject.org/torbrowser/update_3/release/download-<platform>.json` 获取当前稳定版与下载地址，支持 `amd64` / `arm64`，并尊重 `https_proxy` 等代理环境变量。
* **安全校验**：下载后从 WKD 获取 Tor Browser Developers 公钥，校验硬编码指纹 `EF6E286DDA85EA2A4BA7DE684E2C6E8793298290`，再用 `gpg --verify` 确认签名；验签失败不会解压或安装。
* **图标**：使用 Tor Project 官方 Brand Assets 中的 Tor Browser stable SVG 图标（`styleguide.torproject.org/static/images/tor-browser/stable/stable.svg`）。
* **依赖与冲突**：`Depends: curl, gnupg, xz-utils`；`Conflicts: torbrowser-launcher`（避免与 Ubuntu universe 的同功能包冲突）。
* **卸载行为**：`sudo deb-get remove tor-browser` 只删除启动器和桌面入口，`~/.local/share/tor-browser` 中的浏览器和用户数据保留；如需彻底清理，请手动删除该目录。
* **安装方式**：
  ```bash
  sudo deb-get install tor-browser
  ```

### 7. Tor：Tor Project 官方 APT 源
* **来源**：使用 Tor Project 官方 APT 仓库 `https://deb.torproject.org/torproject.org`，签名公钥 `A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc`。
* **支持发行版**：Ubuntu `jammy` / `noble` / `resolute`，Debian `bookworm` / `trixie` / `forky` / `sid`。
* **安装方式**：
  ```bash
  sudo deb-get install tor
  ```

### 8. freecode Desktop：官方 APT 源
* **来源**：使用 freecode 官方 APT 仓库 `https://releases.freecode.sh/native/desktop-linux`（suite `freecode`，component `main`，仅 `amd64`）。
* **签名**：通过官方 `freecode-desktop.asc` 校验仓库；安装后的 deb 自带 `/etc/apt/sources.list.d/freecode.sources` 与 `/usr/share/keyrings/freecode-desktop.asc`。
* **安装方式**：
  ```bash
  sudo deb-get install freecode-desktop
  ```

### 9. FreeAI Desktop：官网 electron-builder 清单取版本
* **来源**：非 GitHub 托管，官方下载站 `https://www.freeai.com/desktop/`。assets 文件名含版本号（`FreeAI-<version>-linux-amd64.deb`），无固定 latest 直链。
* **取版本方式**：脚本用 `get_website` 抓取官方 electron-builder 生成的 `https://www.freeai.com/desktop/latest-linux.yml`，从中读取 `version:` 字段，再拼出对应架构的 `.deb` 地址；支持 `amd64` / `arm64`。
* **注意**：上游 deb 只带 `usr/share/icons/hicolor/1024x1024/apps/freeai-desktop.png`，该尺寸目录未登记在 hicolor 主题中，桌面环境查不到图标。脚本在 `post_download` 阶段重打包，把同一图标补进标准尺寸目录（16–512）；其余内容保持上游原样。
* **安装方式**：
  ```bash
  sudo deb-get install freeai-desktop
  ```

### 10. WorkBuddy 与 WorkBuddy Code：官方 update 接口取版本
* **来源**：WorkBuddy 官网 `https://www.workbuddy.cn` 与 WorkBuddy Code 页面 `https://www.workbuddy.cn/cli/`；通过官方 `https://www.workbuddy.cn/v2/update?platform=...` 接口获取最新版本与 `.deb` 地址，支持 `amd64` / `arm64`。
* **包名说明**：`workbuddy` 对应 WorkBuddy Desktop；官方 WorkBuddy Code IDE 的 deb 内 `Package` 仍为旧名 `codebuddy-cn`（命令 `buddycn`），而 deb-get 以脚本名作为 dpkg 包名跟踪安装状态，因此 `workbuddy-code` 在 `post_download` 中把官方 deb 的 `Package` 改为 `workbuddy-code`，与官方产品名保持一致。重打包约需 1 分钟并占用额外临时磁盘空间。
* **版本处理**：接口 `.version` 形如 `5.11.8.45417984`（最后一段为构建号），而 deb 的 `Version` 为 `5.11.8`；脚本去掉最后一段，使其与已安装版本比较一致。
* **安装方式**：
  ```bash
  sudo deb-get install workbuddy
  sudo deb-get install workbuddy-code
  ```

### 11. Qoder 系列：官方桌面应用与 IDE
* **包名说明**：4 个包名均跟随官方 deb 的 `Package` 字段。`qoder` / `qoder-cn` 是 Qoder 独立桌面应用（国际版 / 中国版）；`qoder-ide` / `qoder-cn-ide` 是 Qoder IDE（国际版 / 中国版）。全部支持 `amd64` / `arm64`。
* **桌面应用取版本方式**：`qoder` 读取官方 `https://download.qoder.com/qoder-app/releases/latest-linux.yml`，`qoder-cn` 读取 `https://static.qoder.com.cn/qoder-app/releases/latest-linux.yml`，从 `version:` 字段取当前版本，再拼出对应架构的 `.deb` 直链。官方 deb 的 `Version` 带 epoch（形如 `1:0.6.13`），脚本发布的版本号同步带上 `1:`，确保升级比较正确。
* **国际版 IDE 取版本方式**：`qoder-ide` 调用官方更新接口 `https://center.qoder.sh/algo/api/update/linux-<arch>-deb/stable/0000000000000000000000000000000000000000`，直接读取返回的 `url` 与 `productVersion`。
* **中国版 IDE 取版本方式**：`qoder-cn-ide` 读取官方更新日志 `https://changelog.qoder.cn/ide` 最新版本的版本号，下载地址为官方最新直链（上游路径拼写为 `lastest`）。
* **安装方式**：
  ```bash
  sudo deb-get install qoder
  sudo deb-get install qoder-cn
  sudo deb-get install qoder-ide
  sudo deb-get install qoder-cn-ide
  ```

### 12. ZCode：官方下载页直链
* **来源**：Z.ai 官方 ZCode 下载页 `https://zcode.z.ai/cn`，从页面提取当前版本的 `.deb` 直链，支持 `amd64` / `arm64`。
* **版本处理**：脚本发布版本取下载链接中的语义版本（如 `4.2.4`）；官方 deb 的 `Version` 带构建号（如 `4.2.4-14551`）。跨版本升级可正常识别，同一版本重建不会触发更新。
* **安装方式**：
  ```bash
  sudo deb-get install zcode
  ```

### 13. River Pilot：GitHub Release 与 latest.json 构建号
* **来源**：GitHub [riverai-org/river-pilot](https://github.com/riverai-org/river-pilot)，官方页面 `https://river.ai/pilot`。通过 `releases/latest/download` 获取 `.deb`，支持 `amd64`（x86_64）与 `arm64`（aarch64）。
* **版本处理**：deb 实际 `Version` 为 `0.0.0.<YYYYMMDD>.<HHMMSS>+g<hash>-1`，由 Release 资产 `latest.json` 的 `build_timestamp` 与 `build_id` 计算，确保与已安装版本精确匹配。
* **安装方式**：
  ```bash
  sudo deb-get install river-pilot
  ```
---

## 上游收录检查与通知

GitHub Actions `Upstream Check`（`.github/workflows/upstream-check.yml`，每天 03:00 UTC 定时 + 手动触发，只读权限）对比本仓库 `eallion/manifest` 与 `deb-get` 官方仓库（`wimpysworld/deb-get` 的 `01-main`）的包名，把本仓库中已出现在官方 `01-main` 的同名包列成报告并写入 Job Summary；只有发现重名时才通过 Email 发送通知，不自动修改仓库。`validate.yml` 在 push / PR 时校验 manifest 一致性与脚本语法。

通知仅在发现重名时发送（无重名不发送）；检查成功或失败都会发送通知。

通知所需的 GitHub Secrets：

- Email：`SMTP_HOST`、`SMTP_PORT`、`SMTP_USER`、`SMTP_PASS`、`MAIL_FROM_ADDRESS`、`EMAIL_TO`。使用 Resend 时：`SMTP_HOST=smtp.resend.com`，`SMTP_PORT=465`（SSL）或 `587`（STARTTLS），`SMTP_USER=resend`，`SMTP_PASS` 填 Resend API Key，`MAIL_FROM_ADDRESS` 填已验证域名下的发件地址（如 `deb-get <noreply@example.com>`）。

本地可执行 `scripts/check-upstream` 查看对比报告。

## 维护规范

1. 新增软件脚本统一放置于 `eallion/packages/` 目录下，文件名为上游 `.deb` 的实际 `Package` 注册名；
2. 脚本无 Shebang，无 `.sh` 后缀，需确保可通过 `bash -n` 语法检测；
3. 将新增的软件名按字母升序追加至 `eallion/manifest` 文件中；
4. 提交代码时会自动触发 GitHub Actions 进行清单格式与脚本语法校验；
5. 新增包前先运行 `scripts/check-upstream`，确认上游 `01-main` 尚未收录。

