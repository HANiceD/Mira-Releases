# Mira v0.1.35

![R1 形象的 Mira 与肩上的橘猫，搭配深底暖陶色调与金色四角星 Mira 字标](https://raw.githubusercontent.com/HANiceD/Mira-Releases/main/notices/assets/v0.1.35-4x1.webp)

发布日期 / Release Date: `2026-12-06`

---

# Mira 0.1.35 更新公告

发布日期：2026-12-06

Mira 0.1.35 是官方云端服务下线前的最终独立运行过渡版本，请桌面端与手机端用户务必升级。升级后，即使官方云端服务完全不可达，已有账号与本地任务、历史对话、伙伴、记忆、插件与自带模型配置仍可直接进入主界面，不再被迫退出登录；同时支持桌面端本机中转与远程直连。

**升级提示：**
- **7–14 天升级窗口：** 请在官方云端服务正式下线前的 7–14 天过渡窗口内完成本版升级，确保后续离线或切换自建中转期间无损续用全部本地数据。
- **手机端（整包更新）：** 由于包含原生依赖与离线守护底座更新，iOS（TestFlight Build `2026120601`）与 Android（APK `versionCode=23`）须安装 0.1.35 新版整包，不能仅靠旧版热更替代。

## 更新亮点

### 7–14 天升级窗口与零丢数据离线直入
- 官方云端不可达或停服后，桌面与手机客户端均会静默兜底并保留已登录账号，直接进入本地工作区继续使用历史任务、伙伴、记忆、已安装插件及自带 API Key 与本机 CLI，不再清空状态或被迫退登。

### 本机中转（47820）与手机端远程连接方案
- 桌面端内置本机中转监听（默认端口 `47820`）并优化跨设备断网重连，设置页新增场景化连接引导：
  - **电脑连电脑：** 支持局域网或虚拟组网内直连桌面端自建中转服务。
  - **手机连电脑（推荐方案）：** 正式手机客户端校验证书链，建议通过 **Tailscale Serve**、**Cloudflare Tunnel** 或 **Caddy** 为本机 `127.0.0.1:47820` 提供受信任 `https://` 地址，随时随地安全远程连接。
  - **自有服务器部署：** 如已有 Linux 服务器，也可在设置引导中选用 **SSH 模式 A** 部署个人中转。

### R1 品牌形象、25 款原创伙伴头像与无损保留
- 完整同步 R1 主形象、独立默认 R1 头像与 25 款原创伙伴头像，并保持既有兼容头像键与老用户已保存头像副本原样无损；同步更新手机端应用图标与桌面离线过渡提示、登录恢复界面排版。

---

# Mira 0.1.35 Release Notes

Release Date: 2026-12-06

Mira 0.1.35 is the final standalone transition release before official cloud services shut down—all desktop and mobile users should install this update. Once upgraded, if official cloud servers become unreachable, existing accounts, local tasks, conversation history, companions, memories, plugins, and custom model configurations remain intact and open straight into the workspace without forcing sign-out.

**Upgrade Notes:**
- **7–14 Day Upgrade Window:** Please upgrade both desktop and mobile clients within the 7–14 day transition window before official cloud shutdown so your local workspaces and accounts continue without interruption.
- **Mobile (Full App Reinstall):** Because 0.1.35 updates native dependencies and the offline resilience runtime, iOS (TestFlight Build `2026120601`) and Android (APK `versionCode 23`) require installing the updated full app package rather than an OTA patch alone.

## Highlights

### 7–14 Day Upgrade Window & Zero-Loss Offline Entry
- When official cloud endpoints fail or return errors, Mira falls back silently without blocking modals and opens saved accounts directly into the local workspace—preserving tasks, history, companions, memories, plugins, BYO API keys, and local CLI tools.

### Built-in Local Relay (47820) & Mobile Remote Connection Guides
- Desktop includes a built-in self-hosted relay host (default port `47820`) and resilient reconnection, with scenario guides in Settings:
  - **Desktop to Desktop:** Connect directly over LAN or virtual mesh networks.
  - **Mobile to Desktop (Recommended):** Official mobile apps enforce TLS certificate chain validation; expose `127.0.0.1:47820` over a trusted `https://` URL using **Tailscale Serve**, **Cloudflare Tunnel**, or **Caddy**.
  - **Self-Owned Server Deployment:** Deploy your own relay via **SSH Mode A** from Settings.

### R1 Brand Identity, 25 Original Companion Avatars & Legacy Preservation
- Ships the finalized R1 main look, standalone default R1 avatar, and 25 original companion avatars while preserving existing saved companion portraits and legacy compatibility keys without loss. Updates mobile app icons and refines desktop offline banner and login recovery layouts.

---

## 下载与校验 / Downloads & Checksums

| 平台 / Platform | 文件名 / File | 大小 / Size | SHA-256 |
| --- | --- | --- | --- |
| macOS Apple Silicon | `mira-0.1.35-arm64.dmg` | 302,673,723 B | `4d023ed9fee94840c561e5aa5ae9a6593f70975060d76884bcaf03de5083f2d9` |
| macOS Intel | `mira-0.1.35-x64.dmg` | 315,494,975 B | `189d3d32c10dec526dd5f7e68e66af78d76a8fcbe349275e8ae31f48c2910cf8` |
| Windows x64 | `mira-0.1.35-Setup.exe` | 257,682,811 B | `1ae7ea210106c6d00e7e7e2e78fa2bb8cf136f2bf57ef6e4dff57b61e679b7ae` |
| Android APK | `mira-0.1.35-android.apk` | 330,314,527 B | `7909ada475b0e774a23972160f77a455e67787d25530758b21d803f2fec91a91` |
| iOS TestFlight | Build `2026120601` | — | https://testflight.apple.com/join/bPcJSNqr |
