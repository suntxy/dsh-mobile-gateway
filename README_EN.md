# dsh-mobile-gateway

[简体中文](README.md) · **English**

<p>
  <img src="https://img.shields.io/badge/version-0.4.21-4D6BFE" alt="version 0.4.21">
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white" alt="Node.js 20+">
  <img src="https://img.shields.io/badge/DSH-%3E%3D0.3.0--rc.3%20%3C0.4.0-5B4BF5" alt="DSH >=0.3.0-rc.3 <0.4.0">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
</p>

> **Companion app (required):** download **[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)** from the App Store (iPhone / iPad, iOS 17+).
> This repository is a DSH desktop plugin and **must be used together with that app**. The app source, full documentation and connection/pairing guide live at **[suntxy/dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios)** ([connection setup](https://github.com/suntxy/dsh-mobile-ios#connection)).

**DeepSeek Harness desktop plugin for the [dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830) ([dsh mobile](https://github.com/suntxy/dsh-mobile-ios)) iOS app.**

The plugin runs inside DeepSeek Harness on your Mac and exposes sessions, approvals, questions, files, results, and scheduled tasks to iPhone / iPad through a device-token-protected HTTP / WebSocket gateway. It is not a standalone app and does not replace DSH desktop: **install this plugin on the Mac, install and open dsh mobile on the phone, then pair the two to view and control your DSH sessions on the Mac from your phone.**

## Usage in 3 steps

1. **Install this plugin in DSH on your Mac** → restart DeepSeek Harness; **Settings → Phone access** appearing means the install succeeded (details in Quick Start steps 2–3 below).
2. **Get the app on iPhone / iPad**: search for and download **[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)** from the App Store. If it is not available in your App Store region, install from source via the [dsh-mobile-ios repository](https://github.com/suntxy/dsh-mobile-ios).
3. **Pair by scanning in the app**: DSH **Settings → Phone access → Generate pairing code** → open the app, tap **Scan to pair** (or pick this Mac under **Nearby Macs** on the same Wi‑Fi) → **Connect & Pair**. Pair once: the app uses LAN on the same Wi‑Fi and auto-switches to Tailscale when away.

## Components

| Component | Where it lives | Role |
|---|---|---|
| DSH desktop | Installed DeepSeek Harness on your Mac | Runs agents, sessions, workspaces, tools, and host services |
| **dsh-mobile-gateway** | This repository, installed in DSH | Runs the Mac-side gateway and the desktop **Settings → Phone access** panel, and prepares the LAN and Tailscale paths |
| **dsh mobile terminal** (dsh mobile) | [App Store](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830) · [suntxy/dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios) | Native iOS app: pair by QR code, follow the live timeline, approve tool calls, read files and results, and send messages |

The gateway is currently `0.4.21`. It supports DSH `>=0.3.0-rc.3 <0.4.0` and requires Node.js 20+. The iOS app requires iOS 17+ and is available on the App Store as **dsh mobile terminal**.

## Quick Start

### 1. Prepare

- **Mac**: [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) desktop app installed and signed in, with Node.js 20+.
- **iPhone / iPad**: download **[dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)** from the App Store (iOS 17+). If it is not listed in your region, build from source via [dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios#readme) (Xcode 16+ required).
- **Same Wi‑Fi** for direct LAN access: the phone and Mac should be on the same local network.
- **Remote access (optional)**: install Tailscale on the Mac and iPhone and sign both into the same tailnet. The Mac should already expose an HTTPS port through `tailscale serve`; the plugin reuses it.

### 2. Install the plugin on the Mac

```sh
# Install directly from GitHub
dsh plugin --profile desktop add github:suntxy/dsh-mobile-gateway
```

You can also open **Settings → Plugins → Install** in the desktop app and enter:

```
https://github.com/suntxy/dsh-mobile-gateway
```

> If an older version is installed, remove it first with `dsh plugin --profile desktop remove dsh-mobile-gateway`, then run the install command above.

### 3. Restart DSH and confirm the gateway is running

After restarting DeepSeek Harness, the gateway listens on `127.0.0.1:30800`:

```sh
lsof -nP -iTCP:30800 -sTCP:LISTEN
curl -s http://127.0.0.1:30800/mobile-api/v1/health
```

A listening port and a health-check JSON response confirm that the plugin is running.

### 4. Pair from dsh mobile terminal

1. On the Mac, open **Settings → Phone access** in DSH and generate the pairing QR code. It contains a one-time pairing code and the available addresses.
2. On iPhone / iPad, open the pairing page in dsh mobile terminal and scan the QR code, or pick your Mac from **Nearby Macs** on the same Wi‑Fi.
3. After pairing, the app stores its device token in the system Keychain and connects to the gateway automatically.
4. On the same Wi‑Fi the app prefers the LAN path. With Tailscale enabled it automatically switches to the remote path when you leave home, **without re-pairing**.

Both the desktop **Phone access** panel and the app's **Connection channels** page show the active path, the status of both LAN and Tailscale, and actionable errors.

## What the iOS App Can Do

- **Sessions and the live timeline**: open recent sessions, group them by workspace, start new sessions, steer a running turn or queue a message, stop a turn, switch model / workspace, and rename, pin, archive, or export sessions. The WebSocket timeline supports the compact process view, full Markdown including tables and task lists, complete-turn history paging, per-turn changes, and per-file diffs. The top bar exposes runtime details, background jobs, and terminals. Host-injected context reminders never appear as user messages.
- **Approvals and permissions**: handle approvals inline with **Allow once / Allow for this session / Deny**. Permission presets and their catalog come live from DSH; choosing Full access or experimental Auto review asks for the same risk confirmation as the desktop app. Switching a preset never approves an already waiting request. Each paired device can be restricted on the desktop for sending, approvals, file access, and preset switching, or switched to read-only.
- **Interactive questions and plan review**: when the agent calls `ask_user_question` or submits a plan, the app shows interactive cards with single-select, multi-select, free-text notes, an explicit skip action, and a Markdown plan preview. While any paired device has input permission, a question stays pending even if the phone is offline or backgrounded; after reconnecting, the waiting-answer notice lets you continue. The desktop can answer as a fallback (whichever answer arrives first wins). Questions that outlive their foreground wait stay answerable as “Work continued — you can still answer”, and late answers are still accepted.
- **Files, results, and attachments**: browse the workspace file tree and view code, text, images, PDF, HTML, audio, and video with syntax highlighting, Range streaming for media, download progress and limits, sharing, and copying. The session results page lists tool output and all artifacts. The phone can send photos from the photo library and files from Files; photos travel as native image content blocks and files are converted to host `fileUploads` receipts. Voice input uses on-device iOS Speech recognition.
- **Schedules and notifications**: view, create, edit, pause, resume, run now, or delete scheduled tasks with daily / weekly / every / cron / at / after rules, and switch to **Results** to inspect past deliveries and open the session in which each run executed. Local notifications and lock-screen approval actions require the app to keep its WebSocket alive in the background. Delivering notifications after iOS suspends the app requires an additional APNs relay.
- **Plugins and defaults**: view installed and optional official plugins on the phone, toggle them, and inspect then install plugin packages. The gateway itself, core bundles, and managed components cannot be toggled from the phone. The app can also set the default permission and default model for new sessions, plus whether a message sent while busy should steer or queue. Writes are limited to DSH's allow-listed endpoints; credentials and arbitrary settings are never exposed.
- **Browser fallback**: the plugin serves a minimal `GET /m` page when `mobileWeb: true`, so a browser can pair, read sessions, approve requests, and send commands without the app.

## Connection Paths and Switching

The gateway itself listens only on loopback at `127.0.0.1:30800`. Phone traffic reaches it through one of the paths the plugin prepares automatically:

- **LAN direct (preferred on the same Wi‑Fi)**: the gateway also listens on `lanBind` (default `0.0.0.0:30800`) and advertises itself over Bonjour / mDNS as `_dsh-mobile._tcp.local`. The app discovers the Mac under **Nearby Macs** and remembers both LAN and Tailscale candidates after pairing. LAN is plaintext HTTP and **should only be used on trusted home or office Wi‑Fi**. Captive portals or AP isolation fall back to Tailscale.
- **Tailscale (remote access)**: the plugin inspects `tailscale status` and the existing `tailscale serve` configuration, then mounts the gateway under the already exposed HTTPS port at `servePath` (default `/dsh-mobile`). It never runs `tailscale serve reset` and opens no extra ports; stopping the plugin removes only its own mount. The phone gets a publicly trusted HTTPS certificate, so no ATS exception is needed for the remote path.
- **Status and automatic switching**: the gateway periodically self-checks both paths, while the app probes the available paths in the foreground and reports the results. Returning to the same Wi‑Fi hot-switches back to LAN; leaving switches to Tailscale, with no re-pairing. Both the desktop panel and the app display `ok` (connected), `ready` (ready, waiting for the phone), `failed`, or `disabled`, plus actionable hints.
- **Manual controls**: set `lanEnabled: false` (or `DSH_MOBILE_LAN=0`) to disable LAN and keep only Tailscale. With `autoTailscale: false`, set `publicUrl` / `publicHttpsPort` to select the remote address manually.

## Desktop “Phone Access” Panel and Device Permissions

The desktop **Settings → Phone access** panel generates the QR code, shows channel status, and lists paired devices. Each device has its own switches:

| Switch | Effect |
|---|---|
| Send commands | Allows sending messages, steering, queueing, stopping turns, and creating sessions |
| Approve tool calls | Allows handling pending tool-call approvals |
| View files & results | Allows reading workspace files, session results, artifacts, and diffs |
| View terminals & jobs | Allows viewing terminal output and background jobs |
| Read-only | Master switch: view only; sending, approvals, and permission switching are forced off until it is turned off |
| Follow host auto mode | Follows the approval policy of DSH's current permission preset; when off, even a host auto-mode session asks the phone |
| Allow phone to toggle auto | Allows switching the session permission preset, including auto review, from the phone |

Pairing codes are six digits, valid for five minutes, single-use, and stored only as hashes; eight consecutive failures lock pairing for ten minutes. You can rename or revoke one or all devices from the panel at any time.

## Task completion notifications (0.4.21)

- Every completed `turn/end` produces a small gateway completion notice `{id: "<sessionId>:<seq>", sessionId, sessionTitle, detail, at, seq}`. The stable `id` allows the iOS app to dedupe across live frames, reconnect snapshots and background refresh.
- **Global `task_finished` frame**: broadcast to every connected phone regardless of subscription, so a task finishing in another session/tab (or while the app is in the foreground) can still produce a banner/sound.
- **Catch-up**: the latest 50 notices are kept in memory and exposed via `snapshot.completions` and `GET /mobile-api/v1/notifications/completions?since=<ms>` (device auth). The app drains them on reconnect, foreground return and `BGAppRefresh`.
- **Boundary**: the gateway does not bundle an APNs relay. If iOS fully suspends/kills the app, delivery relies on the opportunistic `BGAppRefresh` window or the next app open; true remote wake-up needs an Apple APNs key and relay (not configured here).

## Configuration

Configuration goes in the plugin's DSH profile entry (the `config` block of `cordis.patch.yml`, or the host's plugin-configuration surface):

| Option | Default | Description |
|---|---|---|
| `port` / `bind` | `30800` / `127.0.0.1` | Loopback gateway port and bind address |
| `lanEnabled` | `true` | Master LAN switch; `DSH_MOBILE_LAN=0` also disables it |
| `lanBind` | `0.0.0.0` | LAN listen address |
| `lanServiceName` | `dsh-mobile-<hostname>` | Bonjour advertisement name |
| `autoTailscale` | `true` | Reuse Tailscale's existing HTTPS port and mount the gateway there |
| `servePath` | `/dsh-mobile` | URL path of the Tailscale channel |
| `publicUrl` | empty | Overrides the Tailscale URL used by the phone |
| `publicHttpsPort` | `8443` | Port used to build the URL only when `autoTailscale: false` and `publicUrl` is empty |
| `mobileWeb` | `true` | Enables the `GET /m` browser fallback |
| `uiProxy` | `true` | Reverse-proxies the DSH Web UI under `/ui/*` |
| `upstream` | `auto` | Auto-detects the local DSH origin, or set `http://127.0.0.1:<port>` |
| `tokenTtlDays` | `0` | Device-token lifetime in days; `0` keeps it valid until revoked |
| `approvalFollowHost` | `true` | Follows the host's approval policy; `false` asks the phone for every approval |
| `approvalDelegateOnDisconnect` | `true` | Hands pending approvals back to the desktop when no phone is connected |
| `stateDir` | `~/.dsh/mobile` | State directory for devices, channel reports, and gateway logs |

WebSocket heartbeat, replay buffer, approval auditing, and other advanced keys are documented in [`src/config.js`](src/config.js) and [`cordis.patch.yml`](cordis.patch.yml).

## Development and Testing

```sh
git clone https://github.com/suntxy/dsh-mobile-gateway.git
cd dsh-mobile-gateway
npm ci
npm test                          # 98 gateway contract / unit / channel / mock tests; no real host needed
npm run mock                      # complete mock gateway on 127.0.0.1:30800
```

`npm run mock` prints a pairing code and link; enter `p` to generate another code. Other useful options:

```sh
PORT=31800 npm run mock           # use another port
DSH_MOBILE_LAN=0 npm run mock     # disable LAN advertisement; loopback only for UI tests / offline work
```

iOS Simulator work (mock): in mock mode connect the app to `http://127.0.0.1:30800` and enter the six-digit code printed by the mock. Against a real host, a physical iPhone can find the Mac under **Nearby Macs** on the same Wi‑Fi; a simulator can use the LAN address shown in the desktop panel, `http://<Mac LAN IP>:30800`. See the [dsh-mobile-ios README](https://github.com/suntxy/dsh-mobile-ios#readme) for app builds and XCUITests.

Build and install from source:

```sh
npm test
npm pack                          # -> dsh-mobile-gateway-0.4.21.tgz
dsh plugin --profile desktop add ./dsh-mobile-gateway-0.4.21.tgz
```

The `mock/` directory also includes sample code, images, PDFs, audio, and video for exercising previews and playback during mobile development.

### Project Layout

```
dsh-mobile-gateway/
├── index.js               DSH plugin entry / same-origin settings page route
├── client.js              Desktop "Settings → Phone access" panel
├── cordis.patch.yml       Bundle patch and default configuration
├── src/
│   ├── gateway.js         HTTP routing, auth, session views, endpoint selection
│   ├── lan.js / tailscale.js / channels.js  LAN, Tailscale, and channel status
│   ├── bridge/            DSH host adapter and session event normalization
│   ├── routes/            Public / admin / session / file / schedule / plugin routes
│   ├── stream.js / ws.js  WebSocket stream and replay
│   ├── approvals.js / questions.js   Approval and question coordination
│   ├── store.js / files.js / results.js / export.js  Device storage and data services
│   └── assets/mobile.html /m browser fallback
├── mock/                  Offline mock host and sample files
├── test/                  node:test test suite
└── locale/                Chinese and English desktop panel strings
```

### API Entry Points (iOS Developers)

- REST base: `http://127.0.0.1:30800/mobile-api/v1`
- Public: `GET /health`; loopback-only: `POST /pair/begin`; phone pairing: `POST /pair/complete`
- Device token (`Authorization: Bearer <token>`): `/me`, `/devices`, `/sessions`, `/schedules`, `/plugins`, `/files`, `/permission-presets`, `/settings/*`, and related endpoints for sessions, events, approvals, questions, results, workspace files, and diffs
- WebSocket: `/mobile-api/v1/stream?token=<deviceToken>&since=<seq>`; receives `snapshot`, `event`, `chunk`, `approval`, `question`, `scheduled_task`, and related frames
- Admin and pairing (loopback or same-origin host panel only): `/admin/status`, `/admin/pair/begin`, `/admin/devices`, `/admin/channels/check`, etc.; requests from LAN or Tailscale are always rejected
- Error shape: `{ "error": { "code": "…", "message": "…", "details"?: { … } } }`. See [`src/routes/`](src/routes) for route implementations and complete fields

## Security Boundaries

- Loopback admin endpoints (`/admin/*`, `/pair/begin`) accept only direct loopback requests without forwarding headers, or requests from the host's same-origin desktop panel. Requests from LAN or Tailscale receive 403.
- The LAN path is plaintext HTTP + Bonjour and, like Tailscale, requires a device token. Do not pair or send sensitive content on untrusted public Wi‑Fi; disable `lanEnabled` when it is not needed.
- Pairing codes are stored only as hashes, are single-use, and expire after five minutes; repeated failures lock pairing. Device tokens are 32 random bytes, stored only as hashes, and revocation immediately returns 401 on REST and closes WebSockets.
- File access is fenced to session workspace roots and DSH artifact / attachment directories. Path traversal, symlink escapes, and paths such as `~/.ssh`, `~/.dsh/profiles`, and `~/.config` are rejected.
- Logs record only devices, actions, tool names, and command summaries — never message bodies, pairing codes, or tokens. The only host settings writable through the gateway are the allow-listed default permission and default model for new sessions.

## Related links

- **iOS app (App Store)**: [dsh mobile terminal](https://apps.apple.com/us/app/dsh-mobile-terminal/id6849469830)
- **iOS client source & full documentation**: [suntxy/dsh-mobile-ios](https://github.com/suntxy/dsh-mobile-ios)
- **iOS install / pairing guide**: [README → Connect & pair](https://github.com/suntxy/dsh-mobile-ios#connection)
- **Gateway docs**: [简体中文](README.md) · [English](README_EN.md)

## License

[MIT License](LICENSE) © Yuan Sun (suntxy)
