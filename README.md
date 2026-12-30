# dsh-mobile-gateway

**简体中文** · [English](README_EN.md)

<p>
  <img src="https://img.shields.io/badge/version-0.4.21-4D6BFE" alt="version 0.4.21">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white" alt="Node.js 20+">
  <img src="https://img.shields.io/badge/DSH-%3E%3D0.3.0--rc.3%20%3C0.4.0-5B4BF5" alt="DSH >=0.3.0-rc.3 <0.4.0">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
</p>

> **配套 App（必须）：** 在 App Store 下载 **[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)**（iPhone / iPad，iOS 17+）。
> 本仓库是 DSH 桌面端插件，**必须配合这个 App 使用**；App 源码、完整说明与连接配对教程见 **[suntxy/dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios)**（[连接配置 / 配对](https://github.com/suntxy/dsh-mobile-ios#connection)）。

**DeepSeek Harness 桌面端插件，与 [dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)（[dsh mobile](https://github.com/suntxy/dsh-mobile-ios)）iOS App 配套使用。**

插件运行在 Mac 的 DSH 桌面端中，把会话、审批、提问、文件、结果与定时任务通过受设备令牌保护的 HTTP / WebSocket 网关提供给 iPhone / iPad。它不是独立 App，也不替代 DSH 桌面端：**Mac 上安装本插件，手机上安装并打开 dsh mobile，两边配对后即可远程查看和操作 Mac 上的 DSH 会话。**

## 使用说明（3 步上手）

1. **在 Mac 的 DSH 安装本插件** → 重启 DeepSeek Harness；DSH **设置 → 手机连接** 出现即安装成功（详细步骤见下方「快速开始」第 2–3 步）。
2. **在 iPhone / iPad 下载 App**：在 App Store 搜索并下载 **[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)**。若所在 App Store 区域未上架，可按 [iOS 仓库 dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios) 的「从源码构建」安装。
3. **在 App 中扫码配对**：DSH **设置 → 手机连接 → 生成配对码** → 打开 App 点 **扫码配对**（同一 Wi‑Fi 也可选「附近的 Mac」）→ 点 **连接并配对**。配对一次即可：同一 Wi‑Fi 自动走局域网，异地自动切换 Tailscale。

## 配套组成

| 组件 | 位置 | 作用 |
|---|---|---|
| DSH 桌面端 | Mac 上已安装的 DeepSeek Harness | 运行 Agent、会话、工作区、工具和宿主能力 |
| **dsh-mobile-gateway** | 本仓库，安装进 DSH | 在 Mac 上提供本机网关与桌面「设置 → 手机连接」面板，准备局域网与 Tailscale 通道 |
| **dsh mobile terminal**（dsh mobile） | [App Store](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830) · [suntxy/dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios) | 原生 iOS App：扫码配对、看实时时间线、审批、读文件和结果、发指令 |

网关当前版本 `0.4.21`。网关兼容 DSH `>=0.3.0-rc.3 <0.4.0`，需要 Node.js 20+；iOS App 要求 iOS 17+，在 App Store 下载 **dsh mobile terminal**。

## 快速开始

### 1. 准备

- **Mac**：已安装并登录 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 桌面端，Node.js 20+。
- **iPhone / iPad**：在 App Store 下载 **[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)**（iOS 17+）；若所在区未上架，可按 [dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios#readme) 从源码构建（需要 Xcode 16+）。
- **同一 Wi‑Fi**：手机和 Mac 在同一局域网即可使用局域网直连。
- **异地使用（可选）**：Mac 和 iPhone 都安装 Tailscale、登录同一 tailnet，并在 Mac 上已有由 `tailscale serve` 开放的 HTTPS 端口；插件会复用它。

### 2. 在 Mac 上安装本插件

```sh
# 直接从 GitHub 安装
dsh plugin --profile desktop add github:suntxy/dsh-mobile-gateway
```

也可以在桌面 App 的 **设置 → 插件 → 安装** 中填写：

```
https://github.com/suntxy/dsh-mobile-gateway
```

> 已经安装旧版时，先执行 `dsh plugin --profile desktop remove dsh-mobile-gateway`，再执行上面的安装命令。

### 3. 重启 DSH 并确认网关启动

重启 DeepSeek Harness 后，网关固定监听 `127.0.0.1:30800`：

```sh
lsof -nP -iTCP:30800 -sTCP:LISTEN
curl -s http://127.0.0.1:30800/mobile-api/v1/health
```

能看到监听端口和健康检查 JSON，就说明插件已经运行。

### 4. 用 dsh mobile terminal 配对

1. 在 Mac 的 DSH 打开 **设置 → 手机连接**，生成配对二维码（含一次性配对码和可用地址）。
2. 在 iPhone / iPad 打开 dsh mobile terminal 的配对页，扫描二维码，或点选「附近的 Mac」自动发现同一 Wi‑Fi 下的这台 Mac。
3. 配对成功后，App 将设备令牌保存到系统钥匙串，自动连接网关。
4. 手机与 Mac 在同一 Wi‑Fi 时优先走局域网；已启用 Tailscale 时，离开家也会自动切换到远程通道，**不需要重新配对**。

桌面「手机连接」和手机「连接通道」页面都会显示当前使用的是局域网还是 Tailscale、两条通道的检测状态与失败提示。

## 在 iOS App 中能做什么

- **会话与实时时间线**：打开最近会话、按工作区分组、新建会话、在运行中插话或排队发送、停止回合、切换模型 / 工作区，以及重命名、置顶、归档或导出会话。时间线通过 WebSocket 实时更新，支持紧凑中间过程、完整 Markdown（含表格与任务清单）、整轮历史分页、本轮文件改动与逐文件 diff；顶栏可查看运行环境、Jobs 与终端。宿主注入的上下文提醒不会显示成用户消息。
- **审批与权限**：审批以「允许一次 / 本次会话允许 / 拒绝」卡片直接处理；会话权限预设与选项目录实时取自 DSH，切到完全权限或实验性自动审查前会要求与桌面端一致的风险确认。切换预设不会自动批准已经挂起的审批。桌面端可逐设备控制发送、审批、文件读取和权限切换能力，也可一键开启只读模式。
- **交互式提问与 Plan 审查**：Agent 调用 `ask_user_question` 或提交 Plan 时，App 会出现可交互卡片，支持单选、多选、补充说明、显式跳过和 Plan Markdown 预览。只要仍有允许输入的已配对设备，手机暂时离线或切到后台时问题也会保留；重新连接后可从等待回答提示继续回答，桌面端可同时兜底（先答生效）。前台等待超时的问题以「已继续工作，仍可回答」保留，之后仍可补充回答。
- **文件、结果与附件**：浏览工作区文件树，查看代码 / 文本 / 图片 / PDF / HTML / 音视频，支持语法高亮、Range 流式媒体播放、下载上限与分享复制；会话的结果与产物页列出工具输出和全部产物。手机可以发送相册图片和 Files 文件，图片以原生 image 内容块发送，文件经宿主 `fileUploads` 转 receipt；语音输入使用 iOS 本地 Speech 识别。
- **定时任务与通知**：在手机上查看、新建、编辑、暂停、恢复、立即运行或删除定时任务，支持 daily / weekly / every / cron / at / after 六种规则，并可切换到「结果」查看历史投递、点进当时运行的会话。本地通知和锁屏审批动作需要 App 仍在后台保活 WebSocket；如需 App 被系统挂起后的离线推送，需要额外配置 APNs 中继。
- **插件与默认项**：在手机上查看已安装与官方可选插件、启停插件，以及通过预检后安装新的插件包。插件自身、核心或托管组件不可在手机端切换。还可设置新会话的默认权限、默认模型和繁忙时的发送行为（插话或排队），写入范围仅限 DSH 白名单接口，不暴露凭据或任意设置。
- **移动网页兜底**：插件还提供 `GET /m` 极简网页（`mobileWeb: true` 时开启），没有安装 App 时可用浏览器完成配对、查看会话、审批和发送指令。

## 连接通道与自动切换

网关本身只监听本机回环 `127.0.0.1:30800`；手机流量由插件自动准备的两条通道进入：

- **局域网直连（同一 Wi‑Fi 优先）**：额外监听 `lanBind`（默认 `0.0.0.0:30800`），通过 Bonjour / mDNS 在 `_dsh-mobile._tcp.local` 广播。手机配对页会自动发现「附近的 Mac」，配对后记住局域网与 Tailscale 候选地址。局域网为明文 HTTP，**只建议在可信的家庭 / 办公 Wi‑Fi 使用**；遇到公共 Wi‑Fi 的 AP 隔离时会回退 Tailscale。
- **Tailscale（异地远程）**：插件读取 `tailscale status` 和已有 `tailscale serve` 配置，把网关挂到已开放的 HTTPS 端口下的 `servePath`（默认 `/dsh-mobile`）。不会执行 `tailscale serve reset`，也不会新开端口；插件停止时只移除自己的挂载。手机端使用公信 HTTPS 证书，不需要为明文 HTTP 放开 ATS。
- **状态与自动切换**：网关会周期自检，手机在前台探测可用通道并上报结果。回到同一 Wi‑Fi 时自动热切回局域网，离开后自动切到 Tailscale，无需重新配对。桌面和手机都会展示 `ok`（已连接）/ `ready`（就绪待连接）/ `failed`（失败）/ `disabled`（已关闭）及可操作提示。
- **手动控制**：设置 `lanEnabled: false`（或环境变量 `DSH_MOBILE_LAN=0`）可关闭局域网，只保留 Tailscale。`autoTailscale: false` 时可使用 `publicUrl` / `publicHttpsPort` 手动指定远程地址。

## 桌面「手机连接」与设备权限

桌面 **设置 → 手机连接** 面板负责生成二维码、显示通道状态和设备列表。每一台已配对设备都可以单独设置：

| 开关 | 作用 |
|---|---|
| 允许发送指令 | 允许发送消息、插话、排队、停止与新建会话 |
| 允许审批 | 允许处理待审批的工具调用 |
| 允许查看文件与结果 | 允许读取工作区文件、会话结果、产物与 diff |
| 允许查看终端 / 任务 | 允许查看终端输出、后台 Jobs |
| 只读模式 | 总开关：只能查看，强制关闭发送、审批与权限切换，关闭后恢复原有授权 |
| 免确认跟随宿主 | 遵循 DSH 当前权限预设的审批策略；关闭后即使宿主为自动也向手机确认 |
| 允许手机切换免确认 | 允许手机切换会话权限预设 / 切换自动审查 |

配对码为 6 位数字、5 分钟内有效、一次性使用，只保存哈希；连续错误 8 次锁定 10 分钟。可在面板中重命名或随时吊销单台 / 全部设备。

## 任务完成通知（0.4.21）

- 每个 `turn/end (completed)` 会在网关生成一条小型完成通知 `{id: "<sessionId>:<seq>", sessionId, sessionTitle, detail, at, seq}`；`id` 在实时帧 / 重连快照 / 后台刷新间保持稳定，供 App 去重。
- **全局 `task_finished` 帧**：向所有在线手机广播，不要求订阅该会话；即使手机停留在主页、其他会话或其它 tab，也能为后台完成的会话发本地通知（App 在前台时同样显示横幅/声音）。
- **重连/后台补投**：最近 50 条完成记录保存在内存，并随 WebSocket `snapshot.completions` 与 `GET /mobile-api/v1/notifications/completions?since=<ms>` 返回（需设备令牌）；App 在重连、回到前台、`BGAppRefresh` 时补投未见过的完成。网关重启后内存列表清空，App 仍可从会话状态/重新完成获取。
- **边界**：网关本身不配置 APNs 中继；App 被 iOS 完全挂起/杀掉时，通知依赖 iOS 的后台刷新窗口（`BGAppRefresh`，时机由系统决定）或下次打开 App 时的补投。真正的远程唤醒需要 Apple APNs 密钥与服务端中继，当前未内置。

## 配置

配置写入 DSH profile 的插件条目（`cordis.patch.yml` 的 `config`，或宿主提供的插件配置入口）：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `port` / `bind` | `30800` / `127.0.0.1` | 本机回环网关端口与绑定地址 |
| `lanEnabled` | `true` | 局域网直连总开关；环境变量 `DSH_MOBILE_LAN=0` 也可关闭 |
| `lanBind` | `0.0.0.0` | 局域网直连监听地址 |
| `lanServiceName` | `dsh-mobile-<主机名>` | Bonjour 广播实例名 |
| `autoTailscale` | `true` | 自动复用 Tailscale 已开放的 HTTPS 端口并挂载网关 |
| `servePath` | `/dsh-mobile` | Tailscale 通道的 URL 路径 |
| `publicUrl` | 空 | 覆盖手机端 Tailscale 访问地址 |
| `publicHttpsPort` | `8443` | 仅 `autoTailscale: false` 且未设 `publicUrl` 时拼接使用的端口 |
| `mobileWeb` | `true` | 开启 `GET /m` 移动网页兜底 |
| `uiProxy` | `true` | 通过网关的 `/ui/*` 反代 DSH 官方 Web UI |
| `upstream` | `auto` | 自动发现 DSH 本机源站，或填写 `http://127.0.0.1:<port>` |
| `tokenTtlDays` | `0` | 设备令牌有效天数；`0` 表示永久有效直到吊销 |
| `approvalFollowHost` | `true` | 审批跟随宿主策略；设为 `false` 时所有审批都向手机询问 |
| `approvalDelegateOnDisconnect` | `true` | 没有手机连接时，把挂起审批交还桌面端 |
| `stateDir` | `~/.dsh/mobile` | 设备、通道报告和网关日志等状态目录 |

WebSocket 心跳、重放环大小、审批审计等高级项见 [`src/config.js`](src/config.js) 与 [`cordis.patch.yml`](cordis.patch.yml)。

## 开发与测试

```sh
git clone https://github.com/suntxy/dsh-mobile-gateway.git
cd dsh-mobile-gateway
npm ci
npm test                          # 98 项：网关契约 / 单元 / 通道 / mock 测试，无需真实宿主
npm run mock                      # 在 127.0.0.1:30800 启动完整 mock 网关
```

`npm run mock` 会打印配对码与配对链接，输入 `p` 可重新出码。其他常用参数：

```sh
PORT=31800 npm run mock           # 换监听端口
DSH_MOBILE_LAN=0 npm run mock     # 关闭局域网广播，只保留回环（UI 测试 / 离线联调）
```

iOS 模拟器联调（Mock）：在 mock 模式下连接 `http://127.0.0.1:30800`，使用终端打印的 6 位配对码。连接真实宿主时，真机在同一 Wi‑Fi 下可在「附近的 Mac」自动发现；模拟器使用桌面面板展示的局域网地址 `http://<Mac 的局域网 IP>:30800`。iOS App 的构建与 XCUITest 步骤见 [dsh-mobile-ios README](https://github.com/suntxy/dsh-mobile-ios#readme)。

从源码生成安装包：

```sh
npm test
npm pack                          # -> dsh-mobile-gateway-0.4.21.tgz
dsh plugin --profile desktop add ./dsh-mobile-gateway-0.4.21.tgz
```

移动端调试时也可以抓取 `mock/` 内的示例文件（代码、图片、PDF、音视频），覆盖预览与播放场景。

### 目录结构

```
dsh-mobile-gateway/
├── index.js               DSH 插件入口 / 同源设置页路由
├── client.js              桌面「设置 → 手机连接」面板
├── cordis.patch.yml       bundle patch 与默认配置
├── src/
│   ├── gateway.js         HTTP 路由、鉴权、会话视图与端点选择
│   ├── lan.js / tailscale.js / channels.js  局域网、Tailscale 与通道状态
│   ├── bridge/            DSH 宿主适配与会话事件归一化
│   ├── routes/            公开 / 管理 / 会话 / 文件 / 定时任务 / 插件路由
│   ├── stream.js / ws.js  WebSocket 流与重放
│   ├── approvals.js / questions.js   审批与提问协调
│   ├── store.js / files.js / results.js / export.js  设备存储与数据服务
│   └── assets/mobile.html /m 移动网页兜底
├── mock/                  离线 mock 宿主与示例文件
├── test/                  node:test 测试套件
└── locale/                中英文桌面面板文案
```

### API 入口（iOS 开发者）

- REST 前缀：`http://127.0.0.1:30800/mobile-api/v1`
- 公开：`GET /health`；回环限定：`POST /pair/begin`；手机配对：`POST /pair/complete`
- 设备令牌（`Authorization: Bearer <token>`）：`/me`、`/devices`、`/sessions`、`/schedules`、`/plugins`、`/files`、`/permission-presets`、`/settings/*` 等；返回当前会话、事件、审批、提问、结果、工作区文件与 diff
- WebSocket：`/mobile-api/v1/stream?token=<deviceToken>&since=<seq>`；接收 `snapshot`、`event`、`chunk`、`approval`、`question`、`scheduled_task` 等帧
- 管理与配对（仅回环或宿主同源面板）：`/admin/status`、`/admin/pair/begin`、`/admin/devices`、`/admin/channels/check` 等，来自局域网或 Tailscale 的请求一律拒绝
- 统一错误格式：`{ "error": { "code": "…", "message": "…", "details"?: { … } } }`；路由实现与完整字段以 [`src/routes/`](src/routes) 为准

## 安全边界

- 回环管理接口（`/admin/*`、`/pair/begin`）只接受直连回环且无转发头的请求，或经宿主同源桌面面板访问；来自局域网或 Tailscale 的请求返回 403。
- 局域网通道为明文 HTTP + Bonjour，与 Tailscale 一样要求设备令牌；不要在不可信公共 Wi‑Fi 上配对或传输敏感内容，必要时关闭 `lanEnabled`。
- 配对码只存哈希、一次性且 5 分钟过期，连续失败锁定；设备令牌为 32 字节随机值，磁盘只存哈希，吊销后 REST 立即 401、WebSocket 断开。
- 文件读取受路径围栏限制，仅开放会话工作区根目录与 DSH 产物 / 附件目录；拒绝路径穿越、符号链接逃逸以及 `~/.ssh`、`~/.dsh/profiles`、`~/.config` 等路径。
- 日志只记录设备、动作、工具名和命令摘要，不记录消息正文、配对码或令牌；对桌面设置只开放新会话默认权限与默认模型两个白名单写入口。

## 相关链接

- **iOS App（App Store）**：[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)
- **iOS 客户端源码与完整说明**：[suntxy/dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios)
- **iOS 端安装 / 配对说明**：[README → 连接配置](https://github.com/suntxy/dsh-mobile-ios#connection)
- **本网关文档**：[简体中文](README.md) · [English](README_EN.md)

## 许可

[MIT License](LICENSE) © Yuan Sun (suntxy)
