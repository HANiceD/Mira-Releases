# Mira v0.1.33

![全新 R1 形象的 Mira 与肩上的橘猫，搭配深底暖陶色调与金色四角星 Mira 字标](https://raw.githubusercontent.com/HANiceD/Mira-Releases/main/notices/assets/v0.1.33-4x1.webp)

发布日期 / Release Date: `2026-12-02`

---

# Mira 0.1.33 更新公告

发布日期：2026-12-02

Mira 0.1.33 启用全新 R1 品牌形象与 25 款原创伙伴头像，带来同账号智能模型组与 OpenAI 混合账号组、插件引擎本机新能力、原生 Agent-Net 设备连接以及多项桌面与手机端体验升级。

**升级提示：**
- **桌面端：** 请安装新版桌面应用或完成桌面更新，以获得 R1 应用图标、新排版及 macOS 灵动岛默认形象。
- **手机端（整包更新）：** iOS 与 Android 用量小组件新增 Antigravity 原生资源及 R1 应用图标，需安装新版手机安装包（TestFlight / Android APK）以启用原生更新。
- **重要数据说明：** 升级后将不可逆清理此前已删除任务残留的本地历史记录，活跃任务不受影响。

## 更新亮点

### 全新 Mira 品牌形象与原创伙伴头像
- **R1 主形象、默认头像与 25 款原创伙伴头像：** 启用定稿的 R1 主形象、独立默认 R1 头像与 25 款原创伙伴头像；已有伙伴此前保存的头像副本及历史头像兼容原样保留。
- **主图标与 6 款可选应用图标：** 桌面与手机端同步更新 R1 主图标及 6 款可选图标。
- **新建页与 macOS 灵动岛：** 优化桌面新建页留白排版并更新 macOS 灵动岛默认形象。

### 智能模型组、混合账号组与模型体验
- **智能模型组与 Antigravity 交接：** 支持同账号智能模型组编排与 Antigravity 交接。
- **同账号 OpenAI 混合账号组：** 同一账号下的 OpenAI 登录与 API Key 可编入同一账号组并支持出错换路（跨账号供应商分享保持关闭）。
- **用量与模型列表细节：** 自建订阅补齐周配额与当日费用；自定义模型支持上传图标；Codex 短周期刷新保留已发现模型并加入检查退避；Pi 新任务阻止目录已失效模型并区分未发送原因；Ark 与 TokenRhythm 补充人民币参考价。

### 插件引擎新能力与 10 款插件升级
- **已批准插件引擎本机新能力：** 支持斜杠调用宿主技能、辅助标题、同机 worktree、Learn 技能捕获、目标模式与经显式授权的个人消息渠道；支持对话内安装插件包、插件工作目录快捷入口、设备码安全授权及经独立批准的任务查询。
- **插件页焕新与 10 款插件升级：** 桌面插件页按 Mira 布局重新编排，手机插件目录选择更清晰。同批升级：
  - `mira-github 1.5.55`（恢复完整 PR 工作流；后台跟进与自动合并保持关闭）
  - `mira-gitlab 1.4.2`（支持宿主管理 `glab` 连接与 MR 卡片；后台跟进与自动合并保持关闭）
  - `baguette-simulator 0.3.49`（设备模拟器 Baguette 0.5.1）
  - `zcode-acp 0.3.3`（ZCode 适配器 0.94.1）
  - `agentcompass 0.6.3`（AgentCompass 路由核心 0.7.10）
  - `agy-acp 0.5.2`、`dsh-acp 0.4.1`、`163-mail 0.2.5`、`mira-contacts 1.3.5`、`x-manager 1.0.17`

### 桌面对话、伙伴、设备连接与手机端
- **桌面阅读与交互：** 副对话先打开再发送，长对话分支复制提速、文字选区更准，快捷键设置支持实时搜索，恢复任务内全量图片画廊、消息导航预览与长图导出圆形勾选，关闭视频预览即时释放资源。
- **伙伴、个人消息渠道与自动化：** 更新伙伴欢迎语与插话状态恢复，群聊按授权字段显示群昵称，个人飞书优化文件处理；自动化支持原子绑定检查、本机换引擎与前置脚本精准报错，安全代输入更稳。
- **设备连接与运行稳定性：** 引入原生 Agent-Net 运行时（Apple Silicon 原生加速，其余平台自动回退 WASM，NAT-PMP/UPnP 保持关闭）；弱网与慢速中继优先保障控制与任务操作并支持重连，设备改名跨网络保留，两端活跃计数对齐；凭据备份仅在显式重登时恢复，本地数据库新增只读诊断与损坏隔离。
- **手机端：** iOS 与 Android 原生用量小组件及手机用量页加入 Antigravity 图标与配额显示；修复断网与锁屏后的登录态保持，优化列表滚动恢复与图片缓存。

---

# Mira 0.1.33 Release Notes

Release Date: 2026-12-02

Mira 0.1.33 launches our new R1 brand identity and 25 original companion avatars alongside smart model groups, same-account OpenAI mixed account groups, new local capabilities for approved plugin engines, native Agent-Net device networking, and desktop and mobile upgrades.

**Upgrade Notes:**
- **Desktop:** Install the updated desktop app or complete desktop update to get the R1 app icons, refreshed layout, and macOS Dynamic Island mascot.
- **Mobile (Full App Update):** iOS and Android native usage widgets add Antigravity native assets and R1 app icons—install the updated mobile app (TestFlight / Android APK) to enable them.
- **Important Data Cleanup Notice:** Upgrading permanently purges residual local history from previously deleted tasks while leaving active tasks intact.

## Highlights

### New Mira R1 Brand Identity & Original Companion Avatars
- **R1 Look, Standalone Default & 25 Original Companion Avatars:** Adopts the finalized R1 look, standalone default R1 avatar, and 25 original companion avatars; existing saved companion avatars and legacy compatibility remain unchanged.
- **Primary Icon & 6 Selectable App Icons:** Updates the primary R1 icon and 6 selectable app icons across desktop and mobile.
- **New-Session Layout & macOS Dynamic Island:** Refreshes desktop new-session framing and updates the default macOS Dynamic Island mascot.

### Smart Model Groups, Mixed Account Groups & Model Experience
- **Smart Model Groups & Antigravity Handoff:** Adds same-account smart model group routing and Antigravity handoff.
- **Same-Account OpenAI Mixed Account Groups:** Combine OpenAI sign-ins and API keys on the same account into one group with automatic error fallback (cross-account provider sharing remains closed).
- **Usage & Model Details:** Self-hosted subscriptions add weekly quota and daily cost estimates; custom models support uploaded icons; Codex preserves discovered models on short refresh cycles with check backoff; Pi blocks expired catalog models in new tasks and explains unsent reasons clearly; Ark and TokenRhythm add CNY reference pricing.

### Plugin Engine Capabilities & 10 Plugin Updates
- **Local Capabilities for Approved Plugin Engines:** Adds slash-triggered host skills, helper titles, local worktrees, Learn capture, goals, and authorized personal channels, plus in-chat plugin installation, working-directory shortcuts, device-code authorization, and separately approved task queries.
- **Refreshed Plugin Page & 10 Plugin Updates:** Refreshes the desktop plugin page layout and clarifies mobile plugin directory selection. Updates 10 Global plugins:
  - `mira-github 1.5.55` (full PR workflow restored; background follow-up and auto-merge remain closed)
  - `mira-gitlab 1.4.2` (host-managed `glab` connection & MR cards; background follow-up and auto-merge remain closed)
  - `baguette-simulator 0.3.49` (Baguette 0.5.1)
  - `zcode-acp 0.3.3` (ZCode adapter 0.94.1)
  - `agentcompass 0.6.3` (AgentCompass routing core 0.7.10)
  - `agy-acp 0.5.2`, `dsh-acp 0.4.1`, `163-mail 0.2.5`, `mira-contacts 1.3.5`, `x-manager 1.0.17`

### Desktop Chat, Companions, Device Networking & Mobile
- **Desktop Reading & Interaction:** Side follow-ups open first and send once confirmed; faster branch copying and tighter text selection in long chats; live search in keyboard shortcuts; session image gallery, message navigation previews, and circular export selection return; closing video previews releases playback resources promptly.
- **Companions, Personal Channels & Automations:** Refreshes companion welcome copy and steer recovery; displays authorized group nicknames; improves personal Feishu file handling; adds atomic binding checks, local engine switching, accurate pre-run script error lines, and steadier input handoff.
- **Device Networking & Reliability:** Introduces the native Agent-Net runtime (native acceleration on Apple Silicon, automatic WASM fallback elsewhere; NAT-PMP/UPnP remains off); prioritizes control and task actions on slow relays with automatic reconnects, keeps custom device names across networks, and aligns active counts across desktop and mobile; credential backups restore only on explicit sign-in; adds read-only local DB diagnostics and corruption isolation.
- **Mobile:** Adds Antigravity icons and quota display to the mobile usage screen and native iOS and Android widgets; preserves sign-in across offline locks and improves list scroll recovery and image caching.

---

## 下载与校验 / Downloads & Checksums

| 平台 / Platform | 文件名 / File | 大小 / Size | SHA-256 |
| --- | --- | --- | --- |
| macOS Apple Silicon | `mira-0.1.33-arm64.dmg` | 298,681,815 B | `5be3129a98b273f68c64769c90fc4236579a5ca8351a90811b114d3d2ea8e075` |
| macOS Intel | `mira-0.1.33-x64.dmg` | 311,512,161 B | `d08a716950958d6a49c99604b58dafe1685b78dafc265ded25081cf032521a95` |
| Windows x64（内测 / Unsigned Beta） | `mira-0.1.33-Setup.exe` | 254,126,471 B | `18c5846fa9098ab74696faf71a9c8f0f76d93d9193b3f8aecc14f111a3d327bd` |
| Android APK | `mira-0.1.33-android.apk` | 329,804,899 B | `04f480a729b5177f408ace14bd533fc644dab4b32ae8e2e467b1cc835cc30391` |
| iOS TestFlight | Build `2026120201` | — | https://testflight.apple.com/join/bPcJSNqr |

> Windows 安装包在获得可信代码签名前继续作为未签名内测版提供。详见 `UNSIGNED.txt`。
