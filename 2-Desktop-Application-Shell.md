# Desktop Application Shell

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Classpad/blob/main/README.md)
- [apps/desktop/src/main.ts](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/main.ts)
- [apps/desktop/src/preload.ts](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/preload.ts)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts)

</details>



This page provides an overview of the Electron-based desktop application shell for Classpad, which encapsulates the local Fastify backend and React frontend inside a secure native window wrapper.

For detailed technical breakdowns, see the child pages:
- [Main Process & Preload Bridge](2.1-Main-Process-and-Preload-Bridge)
- [Build & Packaging](2.2-Build-and-Packaging)

---

## Architecture & Lifecycle Overview

The Classpad desktop application architecture combines a native Electron main process with an embedded Node.js Fastify server and a sandboxed Chromium renderer. When the application boots, `apps/desktop/src/main.ts` initializes single-instance locking [apps/desktop/src/main.ts:32-40] and starts an embedded instance of the local Fastify server (`@classpad/server`) [apps/desktop/src/main.ts:148-165]. 

Communication between the sandboxed renderer and the main process is strictly mediated through a secure IPC preload bridge (`apps/desktop/src/preload.ts`), exposing a controlled `window.classpad` API [apps/web/src/lib/api.ts:6-21, apps/desktop/src/preload.ts:12-30]. A per-launch cryptographically secure token authorizes API requests from the frontend to the local server [apps/desktop/src/main.ts:149].

```mermaid
graph TD
    subgraph "Electron Main Process"
        Main[apps/desktop/src/main.ts] -->|Spawns| Server[packages/server startServer]
        Main -->|Creates| Win[BrowserWindow]
        Main -->|Enforces| Security[apps/desktop/src/security.ts lockdown]
    end

    subgraph "Sandboxed Renderer"
        Preload[apps/desktop/src/preload.ts] -->|Exposes| API[window.classpad API]
        API -->|Requests via Bearer Token| Server
        Renderer[apps/web React UI] -->|Uses| API
    end

    Win -->|Loads URL| Server
    Win -->|Injected via Sandbox| Preload
```
*Sources: [apps/desktop/src/main.ts:1-205](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/main.ts#L1-L205), [apps/desktop/src/preload.ts:1-30](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/preload.ts#L1-L30), [apps/web/src/lib/api.ts:1-123](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L1-L123)*

---

## 2.1 Main Process & Preload Bridge

The desktop application's main process (`apps/desktop/src/main.ts`) manages the application lifecycle, window state persistence, native application menus (`menu.ts`), and OS integration hooks like PDF report generation and folder selection dialogs [apps/desktop/src/main.ts:46-205]. To ensure security, IPC communication validates message senders via `trusted()` checks [apps/desktop/src/main.ts:42-44], and the preload script (`apps/desktop/src/preload.ts`) exposes only explicitly permitted operations to the renderer through `contextBridge` [apps/desktop/src/preload.ts:12-30].

For comprehensive details on boot sequence, window creation, Fastify server integration, PDF export flows, security lockdown, and the `window.classpad` API contract, see [Main Process & Preload Bridge](2.1-Main-Process-and-Preload-Bridge).

*Sources: [apps/desktop/src/main.ts:1-205](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/main.ts#L1-L205), [apps/desktop/src/preload.ts:1-30](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/preload.ts#L1-L30)*, [apps/web/src/lib/api.ts:1-21](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L1-L21)

---

## 2.2 Build & Packaging

Classpad packages its desktop distribution using esbuild bundling scripts and `electron-builder`. The build pipeline bundles the Electron main process, preload script, and Fastify backend into standalone artifacts across multiple desktop platforms. Installers and targets configured via `electron-builder.yml` include macOS (`.dmg`), Windows (`.nsiS`), and Linux (`.AppImage`, `.deb`, `.rpm`), bundling assets inside an `asar` archive.

For details on the esbuild bundle script, platform packaging targets, unsigned installer workflows, and release instructions, see [Build & Packaging](2.2-Build-and-Packaging).

*Sources: [README.md:44](https://github.com/reeper316099/Classpad/blob/main/README.md#L44)*
