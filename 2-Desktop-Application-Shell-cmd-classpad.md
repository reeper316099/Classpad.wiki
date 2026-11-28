# Desktop Application Shell (cmd/classpad)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/release.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/release.yml)
- [.gitignore](https://github.com/reeper316099/Classpad/blob/main/.gitignore)
- [CHANGELOG.md](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md)
- [apps/web/src/App.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts)
- [cmd/classpad/bridge.js](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/bridge.js)
- [cmd/classpad/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go)
- [cmd/classpad/shell.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go)
- [cmd/classpad/web/README.txt](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/web/README.txt)
- [cmd/classpad/windowstate.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/windowstate.go)
- [docs/PACKAGING.md](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md)
- [packaging/linux/nfpm.yaml](https://github.com/reeper316099/Classpad/blob/main/packaging/linux/nfpm.yaml)
- [scripts/package-desktop.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs)

</details>



This page provides an overview of the desktop application shell for Classpad ([cmd/classpad](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad)), which utilizes Wails 3 to host the React frontend in a native system webview while running the local Go HTTP API ([internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server)) entirely in-process [CHANGELOG.md:7-9](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L7-L9), [docs/PACKAGING.md:5-9](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L5-L9).

For detailed technical breakdowns, see the child pages:
- [Shell, Bridge & Window Lifecycle](2.1-Shell-Bridge-and-Window-Lifecycle)
- [Build & Packaging](2.2-Build-and-Packaging)

---

## Architecture & Lifecycle Overview

Classpad's desktop architecture abandons the legacy Electron/Fastify/Node.js stack in favor of a single-process Go binary using [Wails 3](https://v3.wails.io) [CHANGELOG.md:5-9](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L5-L9), [docs/PACKAGING.md:5-9](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L5-L9). The native application boot sequence begins in [cmd/classpad/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go), which initializes the application instance, creates a secure per-launch random bearer token, embeds the compiled web assets (`apps/web/dist`), and starts the local server ([internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server)) in-process [cmd/classpad/main.go:39-75](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go#L39-L75).

Because the HTTP API runs in the same OS process, requests from the webview bypass network ports completely and route directly through the `Shell.ServeHTTP` handler [docs/PACKAGING.md:7-9](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L7-L9), [cmd/classpad/shell.go:88-111](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go#L88-L111). Every request is authenticated using the per-launch token, and strict Content Security Policies (CSP) prevent external network connections [docs/PACKAGING.md:9](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L9), [docs/PACKAGING.md:19-23](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L19-L23).

```mermaid
graph TD
    subgraph "Go Native Process (cmd/classpad)"
        Main[cmd/classpad/main.go] -->|Initializes| App[application.New Wails App]
        Main -->|Spawns In-Process| Server[internal/server NewApp]
        Main -->|Registers Service| ShellService[cmd/classpad/shell.go Shell]
        ShellService -->|Serves Assets & API| WebView[System Webview Host]
    end

    subgraph "Frontend & Bridge"
        Bridge[cmd/classpad/bridge.js] -->|Injects| WindowAPI[window.classpad API]
        WebView -->|Loads HTML/JS| ReactApp[apps/web React Renderer]
        ReactApp -->|Bearer Token Auth| Server
    end
```
*Sources: [cmd/classpad/main.go:39-99](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go#L39-L99), [cmd/classpad/shell.go:33-111](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go#L33-L111), [docs/PACKAGING.md:5-18](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L5-L18)*

---

## 2.1 Shell, Bridge & Window Lifecycle

The desktop shell ([cmd/classpad/shell.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go)) coordinates window creation across platforms (WebKit on macOS, WebView2 on Windows, WebKitGTK on Linux), manages native application menus, and exposes system capabilities (such as folder dialogs, clipboard text access, and PDF report printing) directly to the webview [CHANGELOG.md:7](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L7), [CHANGELOG.md:11-12](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L11-L12), [docs/PACKAGING.md:5-14](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L5-L14), [cmd/classpad/shell.go:33-215](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go#L33-L215). Window bounds and maximization state are tracked and persisted across launches via `windowState` in [cmd/classpad/windowstate.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/windowstate.go) [cmd/classpad/windowstate.go:22-93](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/windowstate.go#L22-L93).

Injected prior to application scripts via [cmd/classpad/shell.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go), the preload bridge script [cmd/classpad/bridge.js](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/bridge.js) establishes the `window.classpad` JavaScript API contract [docs/PACKAGING.md:12-14](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L12-L14), [cmd/classpad/shell.go:27-80](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go#L27-L80), [apps/web/src/lib/api.ts:6-24](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L6-L24). This bridge handles live update event propagation (`window.classpad.onEvent`), native save dialog prompts, and report generation [CHANGELOG.md:25](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L25), [docs/PACKAGING.md:12-14](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L12-L14), [apps/web/src/App.tsx:49-73](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/App.tsx#L49-L73), [apps/web/src/lib/api.ts:6-24](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L6-L24). Furthermore, setting `CLASSPAD_SELFTEST=1` launches the application in a headless/hidden self-test mode to validate bridge integrity, API communication, and core features during CI runs [docs/PACKAGING.md:15-17](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L15-L17).

For comprehensive details on boot sequences, menu construction, window state persistence, in-process routing, CSP lockdown, and self-test verification, see [Shell, Bridge & Window Lifecycle](2.1-Shell-Bridge-and-Window-Lifecycle).

```mermaid
sequenceDiagram
    participant Main as cmd/classpad/main.go
    participant Shell as cmd/classpad/shell.go
    participant Bridge as cmd/classpad/bridge.js
    participant Server as internal/server
    participant Web as apps/web

    Main->>Server: server.NewApp(InProcess: true)
    Main->>Shell: New Shell & prepare(webFS)
    Shell->>Bridge: Inject bridge script with token
    Main->>Shell: openMain() (load windowState.go)
    Shell->>Web: Serve index.html + window.classpad API
    Web->>Server: API Request with Bearer Token
    Server-->>Web: JSON Response / SSE / Events
```
*Sources: [cmd/classpad/main.go:39-99](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go#L39-L99), [cmd/classpad/shell.go:33-111](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go#L33-L111), [cmd/classpad/windowstate.go:22-93](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/windowstate.go#L22-L93), [apps/web/src/lib/api.ts:6-24](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L6-L24)*

*Sources for section:* [cmd/classpad/main.go:1-99](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go#L1-L99), [cmd/classpad/shell.go:1-216](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/shell.go#L1-L216), [cmd/classpad/windowstate.go:1-93](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/windowstate.go#L1-L93), [docs/PACKAGING.md:1-35](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L1-L35)

---

## 2.2 Build & Packaging

Distribution packages for Classpad are compiled and bundled using automation scripts located in [scripts/build-desktop.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/build-desktop.mjs) and [scripts/package-desktop.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs) [docs/PACKAGING.md:10-16](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L10-L16), [scripts/package-desktop.mjs:1-199](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs#L1-L199). The build script embeds compiled web assets (`apps/web/dist`) into the Go binary using Go `embed` directives and sets version ldflags [docs/PACKAGING.md:10-11](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L10-L11), [cmd/classpad/main.go:25-29](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad/main.go#L25-L29).

The packaging pipeline produces native installers and archives across major operating systems:
- **macOS:** Universal `.dmg` containing an arm64 + x64 universal `Classpad.app` bundle signed with an ad-hoc signature [docs/PACKAGING.md:48](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L48), [scripts/package-desktop.mjs:88-118](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs#L88-L118).
- **Windows:** Per-user installer (`-setup.exe`) integrating the WebView2 bootstrapper via NSIS, along with a standalone portable `.exe` [docs/PACKAGING.md:49-50](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L49-L50), [scripts/package-desktop.mjs:119-155](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs#L119-L155).
- **Linux:** Native `.deb` and `.rpm` packages (constructed via `nfpm`) and a `.tar.gz` archive, incorporating dynamic glibc symbol version verification (`glibcNeeded`) to ensure compatibility [docs/PACKAGING.md:51-54](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L51-L54), [packaging/linux/nfpm.yaml:1-34](https://github.com/reeper316099/Classpad/blob/main/packaging/linux/nfpm.yaml#L1-L34), [scripts/package-desktop.mjs:53-62](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs#L53-L62), [scripts/package-desktop.mjs:156-199](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs#L156-L199).

Packaging configuration assets reside in the `packaging/` directory (including `Info.plist`, Windows manifests, Linux `.desktop` files, and icons generated via [scripts/make-icon.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/make-icon.mjs)) [docs/PACKAGING.md:56-58](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L56-L58). Automated release workflows are defined in [.github/workflows/release.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/release.yml) :.github/workflows/release.yml:1-116.

For details on bundling steps, platform-specific target configurations, installer options, unsigned release workflows, and packaging commands, see [Build & Packaging](2.2-Build-and-Packaging).

*Sources: [scripts/package-desktop.mjs:1-198](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs#L1-L198), [docs/PACKAGING.md:1-75](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L1-L75), [.github/workflows/release.yml:1-115](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/release.yml#L1-L115), [packaging/linux/nfpm.yaml:1-33](https://github.com/reeper316099/Classpad/blob/main/packaging/linux/nfpm.yaml#L1-L33)*

---
