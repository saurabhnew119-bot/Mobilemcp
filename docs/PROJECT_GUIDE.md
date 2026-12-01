# Mobilemcp - Project Guide

This guide explains how **this copy** of mobile-mcp is set up and run. It is a fork of the open-source
[mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) MCP server with a few additions.
The main `README.md` is upstream's and describes the general product.

Configuration template: [`.env.example`](../.env.example).

Throughout this guide:

- **[upstream]** = part of mobile-next/mobile-mcp.
- **[fork]** = added in this copy.

## 1. What it does and who it is for

mobile-mcp is an MCP (Model Context Protocol) server. It lets an AI agent (Claude Code, Codex, Gemini,
Copilot, Cursor and other MCP clients) drive iOS and Android devices: emulators, simulators and real devices.
The agent can list devices, launch apps, read the accessibility tree, tap, swipe, type, take screenshots,
read device logs and crash reports, and more (about 35 `mobile_*` tools, see `src/server.ts`).

This copy adds tooling for one workflow: testing an Android app on an emulator while watching, in one
terminal, every MCP request the agent sends and the app's own API calls and errors from logcat.

It is for teammates who use an AI agent to test or debug a mobile app on their own machine.

### Upstream vs fork

| Area | Origin | Files |
|---|---|---|
| MCP server, all tools, stdio and HTTP transports, `install` command | [upstream] | `src/` (except below), `package.json` scripts `build`, `start`, `lint`, `fixlint`, `test`, `watch`, `clean`, `prepare` |
| Claude Code plugin, skill, Docker image, registry manifests | [upstream] | `plugin/`, `skills/`, `Dockerfile`, `manifest.json`, `server.json`, `smithery.yaml`, `mcp.json`, `plugin.json` |
| HTTP smoke test | [upstream] | `scripts/verify-streamable-http.mjs` |
| HTTP request/response logging | [fork] | `src/request-logger.ts`, registered in `src/index.ts` |
| Exit with an error when the HTTP port cannot be bound | [fork] | `src/index.ts` (`app.listen` callback) |
| One-command start: emulator, app, server, log viewer | [fork] | `scripts/start.mjs`, npm script `dev` |
| Combined MCP + app log viewer | [fork] | `scripts/dev-logs.mjs`, npm script `dev:logs` |
| Team guide (Word, PDF, flowcharts) and its build sources | [fork] | `docs/team-guide/` |
| This guide and `.env.example` | [fork] | `docs/PROJECT_GUIDE.md`, `.env.example` |

To see the fork's changes yourself: `git diff origin/main...HEAD --stat` (read-only).

## 2. Architecture

```mermaid
flowchart LR
    Agent["AI agent / MCP client"]
    subgraph Server["mobile-mcp server (lib/index.js)"]
        CLI["index.ts<br/>CLI, stdio or HTTP /mcp"]
        Auth["Bearer auth<br/>(MOBILEMCP_AUTH)"]
        ReqLog["request-logger.ts [fork]"]
        Tools["server.ts<br/>mobile_* tools"]
        MD["mobile-device.ts<br/>(mobilecli robot)"]
        Legacy["android.ts / ios.ts<br/>(legacy robots)"]
    end
    MCLI["mobilecli binary<br/>(npm dependency)"]
    ADB["adb"]
    GoIOS["go-ios + WebDriverAgent"]
    Devices["Emulators, simulators,<br/>real devices"]
    Tel["Telemetry<br/>(PostHog, Scarf)"]

    subgraph Dev["Dev tooling [fork]"]
        Start["scripts/start.mjs<br/>npm run dev"]
        Viewer["scripts/dev-logs.mjs<br/>npm run dev:logs"]
    end

    Agent -->|stdio or HTTP| CLI
    CLI --> ReqLog --> Auth --> Tools
    Tools --> MD --> MCLI --> Devices
    Tools -->|MOBILEMCP_LEGACY_ROBOT=1| Legacy
    Legacy --> ADB --> Devices
    Legacy --> GoIOS --> Devices
    Tools -.->|unless disabled| Tel

    Start -->|boots AVD, launches app via| ADB
    Start -->|hands over to| Viewer
    Viewer -->|spawns --listen 127.0.0.1:3100| CLI
    Viewer -->|reads server stderr| ReqLog
    Viewer -->|adb logcat of the app| ADB
```

| Component | What it does |
|---|---|
| `src/index.ts` [upstream, small fork changes] | CLI entry (`mcp-server-mobile`). Starts a stdio server by default, or a Streamable HTTP server at `/mcp` with `--listen`. Also has the `install` command. |
| Bearer auth [upstream] | When `MOBILEMCP_AUTH` is set, HTTP requests without `Authorization: Bearer <token>` get 401. |
| `src/request-logger.ts` [fork] | Express middleware. Prints each HTTP request body and response body (JSON-RPC, pretty-printed) to the server log. Registered **before** the auth check, so rejected requests are logged too. |
| `src/server.ts` [upstream] | Registers the `mobile_*` tools and sends telemetry. |
| `src/mobile-device.ts`, `src/mobilecli.ts` [upstream] | Default robot: calls the `mobilecli` binary (installed via the `mobilewright` npm dependency) for all device work. |
| `src/android.ts`, `src/ios.ts`, `src/iphone-simulator.ts`, `src/webdriver-agent.ts` [upstream] | Legacy robots (adb, go-ios, simctl, WebDriverAgent). Used when `MOBILEMCP_LEGACY_ROBOT=1`. |
| `src/logger.ts` [upstream] | Writes log lines to stderr and, if `LOG_FILE` is set, appends them to that file. |
| `src/telemetry-quota.ts` [upstream] | Caps telemetry events per day; keeps its counter in the mobilecli state folder. |
| `scripts/start.mjs` [fork] | `npm run dev`: installs and builds if needed, finds or boots an Android emulator, launches the app under test, then runs the log viewer. |
| `scripts/dev-logs.mjs` [fork] | `npm run dev:logs`: starts the server on `127.0.0.1:<port>` with request logging on, follows the app's logcat (re-attaching when the app restarts), and shows both in one searchable feed. Tags failed API calls, slow calls, errors and MCP tool errors. |

## 3. Prerequisites

- Node.js **20 or newer** (`engines` in `package.json`).
- Git.
- For Android: Android SDK platform-tools (`adb`). For `npm run dev`, also the Android Emulator and at least one AVD (Android Studio > Device Manager), or a phone with USB debugging.
- For iOS: macOS with Xcode command line tools (simulators and real iPhones are not available on Windows).
- An MCP client (for example Claude Code).
- For the `dev` / `dev:logs` app features: the app under test installed on the device. The viewer's API-call parsing expects the app to log calls as `API RESPONSE START` ... `API RESPONSE END` blocks; other apps still show errors and selected tags.

## 4. Step-by-step setup

1. Clone this copy (the owner's GitHub repository, git remote `github`). The upstream project is the remote `origin`.
2. In the repo folder run `npm install`. The `prepare` script sets up the husky pre-commit hook (runs `npm run lint`).
3. Build: `npm run build`. This compiles `src/` to `lib/` with `tsc`.
4. Optional: read [`.env.example`](../.env.example) and set any variables you need in your shell or MCP client config. Nothing reads a `.env` file automatically.
5. Connect your MCP client to this local build. Two options:
   - **stdio** (client starts the server): command `node`, args `["<path to repo>/lib/index.js"]`. Put env vars in the client's `env` block.
   - **HTTP** (you start the server): run `npm run dev` or `node lib/index.js --listen 127.0.0.1:3100`, then point the client at `http://127.0.0.1:3100/mcp`. If you set `MOBILEMCP_AUTH`, the client must send `Authorization: Bearer <token>`.
6. Check it: ask the agent to list available devices (tool `mobile_list_available_devices`).

The upstream `README.md` shows client configs that use `npx @mobilenext/mobile-mcp@latest`. That runs the
**published upstream package**, not this copy. Use `lib/index.js` from this repo to get the fork's changes.

## 5. How to run

### npm scripts

| Script | Command | Origin | What it does |
|---|---|---|---|
| `npm run build` | `tsc` | [upstream] | Compile `src/` to `lib/`. |
| `npm start` | `node lib/index.js` | [upstream] | Start the server over stdio. |
| `npm run watch` | `tsc --watch` | [upstream] | Rebuild on change. |
| `npm run lint` / `npm run fixlint` | `eslint .` / `eslint . --fix` | [upstream] | Lint. |
| `npm test` | `c8 playwright test` | [upstream] | Tests in `test/` with coverage. Some tests need devices. |
| `npm run clean` | `rm -rf lib` | [upstream] | Delete `lib/`. Needs a POSIX shell (Git Bash); `rm -rf` does not work in cmd. |
| `npm run dev` | `node scripts/start.mjs` | [fork] | Emulator + app + server + log viewer in one command. |
| `npm run dev:logs` | `node scripts/dev-logs.mjs` | [fork] | Server + log viewer only; uses a device that is already running. |

Pass flags to the fork scripts after `--`, for example `npm run dev -- --avd <name> --port 3200`.

### Server CLI [upstream]

```
node lib/index.js                        # stdio (default)
node lib/index.js --stdio                # stdio, explicit
node lib/index.js --listen 3000          # HTTP on localhost:3000/mcp
node lib/index.js --listen 127.0.0.1:3000
node lib/index.js --version
node lib/index.js install [-y]           # add mobile-mcp to detected MCP clients (writes an npx config, i.e. the published package)
```

`/sse` answers 410 (old transport removed). `GET` and `DELETE` on `/mcp` answer 405.

### `npm run dev` [fork]

1. Runs `npm install` if `node_modules` is missing, and `tsc` if `lib/index.js` is missing or older than `src/`.
2. Uses a device that is already online, or the one given with `--device`. Otherwise boots an AVD (first one, or `--avd`) and waits for boot to finish.
3. Launches the app package (`--package`) if it is installed and not running.
4. Starts `dev-logs.mjs` with the found device.

The emulator keeps running after you quit unless you pass `--stop-emulator`.

### `npm run dev:logs` keys [fork]

`/` search · `Esc` clear search · `e` problems only · `w` watch an API · `c` clear screen ·
`x` clear screen and history · `r` rerun (restart server and logcat) · `?` help · `Ctrl+C` quit.

## 6. Configuration reference

This matches [`.env.example`](../.env.example) exactly. All settings are optional.

### Environment variables - MCP server

| Name | Required? | Default | Origin | Meaning |
|---|---|---|---|---|
| `MOBILEMCP_AUTH` | No (strongly advised with `--listen` on a non-loopback host) | unset = no auth | [upstream] | Bearer token required on the HTTP server. Ignored in stdio mode. |
| `MOBILEMCP_DISABLE_TELEMETRY` | No | unset = telemetry on | [upstream] | Any non-empty value (even `0`) turns telemetry off. |
| `MOBILEMCP_ALLOW_UNSAFE_URLS` | No | unset = only `http://`/`https://` | [upstream] | `1` lets `mobile_open_url` open other schemes such as deep links. |
| `MOBILEMCP_LEGACY_ROBOT` | No | unset = mobilecli | [upstream] | `1` uses the legacy adb / go-ios robots. iOS simulators always use mobilecli. |
| `LOG_FILE` | No | unset = stderr only | [upstream] | Also append timestamped log lines to this file. |
| `MOBILEMCP_LOG_REQUESTS` | No | on | [fork] | `0` turns off HTTP request/response body logging. `dev` and `dev:logs` always set it to `1`. |
| `ANDROID_HOME` | No | SDK in the OS default location, else `adb` on `PATH` | [upstream] | Android SDK folder; adb is `<ANDROID_HOME>/platform-tools/adb`. Also read by `start.mjs`. |
| `GO_IOS_PATH` | No | `ios` on `PATH` | [upstream] | go-ios binary for the legacy iOS robot. |
| `MOBILECLI_PATH` | No | binary in `node_modules` | [upstream] | Path to the mobilecli binary. |
| `MOBILECLI_HOME` | No | `~/.mobilecli` | [upstream] | mobilecli state folder; holds `mobile-mcp-telemetry.json`. |
| `CI` | No | `0` | [upstream] | Only reported in telemetry events. |
| `LOCALAPPDATA`, `HOME` | Set by the OS | OS value | [upstream] | Used to find the default Android SDK. Do not set by hand. |

### Environment variables - fork dev scripts

| Name | Required? | Default | Origin | Meaning |
|---|---|---|---|---|
| `ADB` | No | `start.mjs`: `<SDK>/platform-tools/adb(.exe)`; `dev-logs.mjs`: `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe` | [fork] | Full path to adb. `start.mjs` passes the adb it found to `dev-logs.mjs`. |
| `ANDROID_SDK_ROOT` | No | unset | [fork] | Second place `start.mjs` looks for the SDK, after `ANDROID_HOME`. |

### Environment variables - other tools

| Name | Required? | Default | Origin | Meaning |
|---|---|---|---|---|
| `MOBILEMCP_AUTH_VERIFY` | No | `verify-token` | [upstream] | Token used by `scripts/verify-streamable-http.mjs`. |
| `ADB_SERVER_SOCKET` | No | `tcp:host.docker.internal:5037` in the Docker image | [upstream] | Read by adb, not by mobile-mcp. Lets adb in the container use the host's adb server. |
| `REPO_URL` | No | `https://github.com/<your-org>/mobile-mcp.git` | [fork] | Clone URL written into the rebuilt team guide (`docs/team-guide/source/build-doc.js`). |
| `REPO_BRANCH` | No | `main` | [fork] | Branch written into the rebuilt team guide. |

### Flags - server [upstream]

| Flag | Default | Meaning |
|---|---|---|
| `--listen [host:]port` | not set (stdio) | Start the Streamable HTTP server. Host defaults to `localhost`. Port 1-65535. |
| `--stdio` | default mode | Start the stdio server. |
| `--version` | - | Print the version. |
| `install [-y\|--yes]` | asks per client | Add mobile-mcp to the MCP clients found on this machine. |

### Flags - `npm run dev` (`scripts/start.mjs`) [fork]

| Flag | Default | Meaning |
|---|---|---|
| `--avd <name>` | first from `emulator -list-avds` | AVD to boot. |
| `--no-emulator` | off | Never boot an emulator; wait for a device adb already sees. |
| `--no-app` | off | Do not launch the app under test. |
| `--no-build` | off | Skip the npm install / tsc check. |
| `--boot-timeout <sec>` | `240` | Seconds to wait for the emulator. |
| `--stop-emulator` | off | Shut down the emulator this script booted when you quit. |
| `--no-color` | off | No colours. |
| `--package`, `--device` | see below | Used by `start.mjs` too. All other flags go on to `dev-logs.mjs`. |

### Flags - `npm run dev:logs` (`scripts/dev-logs.mjs`) [fork]

| Flag | Default | Meaning |
|---|---|---|
| `--package <id>` | the package hard-coded in the scripts (`com.mli.mspace`) | Android package of the app under test. |
| `--device <serial>` | `emulator-5554` (`npm run dev` passes the device it found) | adb serial. |
| `--port <n>` | `3100` | Port of the MCP server it starts on `127.0.0.1`. |
| `--compact` | off | Shorten long bodies and tool results. |
| `--full` | off | Cancel `--compact` and turn off the logcat noise filter. |
| `--no-headers` | off | Hide request headers of the app's API calls. |
| `--all-logcat` | off | Show all of the app's logcat lines. |
| `--no-server` | off | Do not start the server; use one already running. |
| `--no-color` | off | No colours. |
| `--no-clear` | off | Keep the screen on rerun (`r`). |
| `--grep <term>` | none | Start with this search filter. |
| `--log-file <path>` | none | Also append everything shown to this file, without colours. |
| `--slow <ms>` | `2000` | Flag API calls slower than this as SLOW. |
| `--watch <text>` | none | Highlight API calls whose URL contains this text. |

## 7. Project layout

```
Mobilemcp/
  src/                      TypeScript server source [upstream; request-logger.ts and part of index.ts are fork]
  lib/                      build output (git-ignored)
  test/                     Playwright tests [upstream]
  scripts/
    start.mjs               npm run dev [fork]
    dev-logs.mjs            npm run dev:logs [fork]
    verify-streamable-http.mjs   HTTP smoke test [upstream]
  docs/
    PROJECT_GUIDE.md        this guide [fork]
    team-guide/             Word/PDF team guide, flowcharts, build sources [fork]
    mobilewright-ci.md, screenshots/   [upstream]
  plugin/, skills/          Claude Code plugin and skill [upstream]
  Dockerfile, manifest.json, server.json, smithery.yaml, mcp.json, plugin.json   packaging [upstream]
  .env.example              configuration template [fork]
  README*.md, CHANGELOG.md, ROADMAP.md, CONTRIBUTING.md, SECURITY.md   [upstream]
```

## 8. Data, storage and security notes

- **No database.** The server keeps no app data of its own.
- **Files it may write:** screenshots and recordings to paths the agent asks for (`mobile_save_screenshot`, screen recording tools); `LOG_FILE` if set; `~/.mobilecli/mobile-mcp-telemetry.json` (telemetry counter); `--log-file` of the viewer if set.
- **Request logging [fork] is on by default in HTTP mode.** Full JSON-RPC bodies go to stderr and to `LOG_FILE`. These can include screen text, typed text and app data. Set `MOBILEMCP_LOG_REQUESTS=0` when you do not need it. Log files are git-ignored (`*.log`); do not share them.
- **Header redaction in the viewer is partial.** `dev-logs.mjs` keeps the first 12 characters of `authorization`, `api-key`, `token` and `cookie` header values. Use `--no-headers` when sharing a screen or a `--log-file`.
- **HTTP mode has no auth unless `MOBILEMCP_AUTH` is set.** Keep `--listen` on `127.0.0.1` / `localhost` (the fork scripts do). If you bind another address, set a long random token. Never commit the token; `.env` files are git-ignored.
- **`MOBILEMCP_ALLOW_UNSAFE_URLS=1`** lets the agent open any URL scheme on the device. Use only when needed.
- **Telemetry [upstream]:** anonymous events go to PostHog and a Scarf pixel unless `MOBILEMCP_DISABLE_TELEMETRY` is set.
- Only test devices, apps and accounts you are allowed to use.

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| `mobile-mcp could not start the http server: port ... is already in use` | Another server is still running. Stop it, or use another port (`--port` for dev scripts, `--listen` for the server). |
| `adb not found at ...` | Install "Android SDK Platform-Tools", or set `ADB` (dev scripts) / `ANDROID_HOME`. |
| `Android emulator not found` / `No Android Virtual Device found` | Install "Android Emulator" and create an AVD in Android Studio, or connect a phone with USB debugging. |
| `Timed out after 240s waiting for ...` | Slow emulator. Use `--boot-timeout <seconds>`. |
| `<package> is not installed on <device>` | Install the app's APK. The viewer attaches when the app starts. |
| `Device ... is not online` | Check `adb devices`. Pass the right `--device`. |
| No API calls shown in the viewer | The app must log `API RESPONSE START` ... `API RESPONSE END` blocks. Try `--all-logcat` or `--full`. |
| Client gets 401 | `MOBILEMCP_AUTH` is set; send `Authorization: Bearer <token>`. |
| Client gets 410 on `/sse` | Use Streamable HTTP at `/mcp`. |
| `Could not find mobilecli binary` | Run `npm install` again, or set `MOBILECLI_PATH`. |
| Changes in `src/` have no effect | Run `npm run build` (or `npm run watch`). `npm start` runs `lib/`. |
| More help | Upstream wiki: https://github.com/mobile-next/mobile-mcp/wiki |

## 10. How to update

This copy has two remotes: `origin` = upstream mobile-next/mobile-mcp, `github` = the owner's copy
(`main` tracks `github/main`).

1. Get the latest fork changes: `git pull` (from `github`).
2. Bring in upstream changes:
   - `git fetch origin`
   - `git merge origin/main`
   - Conflicts are most likely in `package.json` (the `dev` and `dev:logs` scripts) and `src/index.ts` (request logger and the `app.listen` error check). Keep both sides.
3. `npm install` (lockfile may have changed), then `npm run build`.
4. Run `npm run lint` and, if you have devices, `npm test`. Then try `npm run dev`.
5. Push to the owner's copy: `git push github main`. Do not push to `origin`.
6. Check `.env.example` and this guide for new or removed settings (search `src/` and `scripts/` for `process.env`).
