# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/release.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/release.yml)
- [CHANGELOG.md](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/Classpad/blob/main/README.md)
- [cmd/classpad-server/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md)
- [docs/PACKAGING.md](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md)
- [docs/go-port/README.md](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md)
- [internal/server/testdata/api-golden.json.gz](https://github.com/reeper316099/Classpad/blob/main/internal/server/testdata/api-golden.json.gz)
- [packages/grades/FROZEN.md](https://github.com/reeper316099/Classpad/blob/main/packages/grades/FROZEN.md)
- [packaging/linux/nfpm.yaml](https://github.com/reeper316099/Classpad/blob/main/packaging/linux/nfpm.yaml)
- [scripts/package-desktop.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/package-desktop.mjs)

</details>



## Purpose and Scope

Classpad is a calm, fast, open-source student workspace that runs entirely on the local machine: classes, assignments, an exact-decimal grade calculator, Markdown notes, and academic planners [README.md:1-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L1-L5). The application is designed to be local-first and offline, with no accounts, no telemetry, and no network calls [README.md:3-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L3-L5).

This is a parent wiki page providing a high-level summary of the system architecture, monorepo layout, and architectural principles. Detailed documentation for specific subsystems is organized into child pages.

For workspace setup, prerequisites, and development scripts, see [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow). For details on monorepo organization, shared schemas, and Go schema mirrors, see [Repository Structure & Shared Types](1.2-Repository-Structure-and-Shared-Types). For background on the migration from Electron and TypeScript to Go, see [The Go Port: Migration from Electron/TypeScript](1.3-The-Go-Port-Migration-from-Electron-TypeScript).

Sources: [README.md:1-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L1-L5)

---

## Single-Process Go + Wails Architecture

Classpad is built as a single Go program, completely replacing the former Electron and Fastify stack [CHANGELOG.md:5-9](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L5-L9), [docs/go-port/README.md:3-6](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L3-L6). The desktop shell uses [Wails 3](https://v3.wails.io) to host the web interface within the operating system's native web view (WebKit on macOS, WebView2 on Windows, and WebKitGTK on Linux) [docs/ARCHITECTURE.md:3-5](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L5), [docs/go-port/README.md:3-5](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L3-L5). 

The local HTTP API ([internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server)) runs directly in the same process, so requests from the web view route to the handler in-process without listening on an external network port [docs/ARCHITECTURE.md:3-13](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L13), [docs/PACKAGING.md:5-9](https://github.com/reeper316099/Classpad/blob/main/docs/PACKAGING.md#L5-L9).

### Diagram: Single-Process Go + Wails Architecture

```mermaid
graph TD
  subgraph DesktopShell["cmd/classpad (Wails)"]
    Window["Native Window & Menu"]
    Bridge["bridge.js (window.classpad)"]
  end
  subgraph WebFrontend["System Web View"]
    ReactUI["React UI (apps/web)"]
  end
  subgraph GoBackend["In-Process Go Backend"]
    HttpServer["internal/server (net/http)"]
    JsonStore["internal/jsonstore"]
    Grades["internal/grades"]
    Importers["internal/importers"]
    EditorWasm["internal/editor (WASM)"]
  end
  Window -->|"Hosts"| ReactUI
  ReactUI -->|"fetch() /api/v1"| HttpServer
  Bridge -->|"Native Bridge API"| DesktopShell
  HttpServer -->|"Data I/O"| JsonStore
  HttpServer -->|"Decimal Math"| Grades
  HttpServer -->|"Parsing"| Importers
  ReactUI -->|"WASM Core"| EditorWasm
```

Sources: [docs/ARCHITECTURE.md:3-19](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L19), [docs/go-port/README.md:3-15](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L3-L15)

Sources: [docs/ARCHITECTURE.md:3-19](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L19), [docs/go-port/README.md:3-15](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L3-L15)

---

## Repository Layout

The codebase is organized as a monorepo containing Go backend packages, a React frontend application, and frozen TypeScript reference packages [README.md:50-57](https://github.com/reeper316099/Classpad/blob/main/README.md#L50-L57), [docs/ARCHITECTURE.md:21-36](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L21-L36).

- [cmd/classpad](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad): The desktop application shell built with Wails 3, managing windows, menus, dialogs, and the API bridge [docs/ARCHITECTURE.md:31](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L31).
- [cmd/classpad-server](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server): Standalone entrypoint for running the local HTTP API server [cmd/classpad-server/main.go:1-10](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L1-L10).
- [internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server): The local Go HTTP API implementing all routes, domain services, bearer authentication, and security guards [docs/ARCHITECTURE.md:36](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L36).
- [internal/jsonstore](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore): Local-first atomic JSON and Markdown storage engine supporting file locking, encryption at rest (scrypt + AES-256-GCM), backups, and file watching [docs/ARCHITECTURE.md:34](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L34).
- [internal/grades](https://github.com/reeper316099/Classpad/blob/main/internal/grades): Exact-decimal grade and GPA engine ported from TypeScript, guaranteeing parity on decimal arithmetic and step breakdowns [docs/ARCHITECTURE.md:33](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L33).
- [internal/importers](https://github.com/reeper316099/Classpad/blob/main/internal/importers): Parsers for Notion exports, CSV gradebooks, ICS calendars, Markdown folders, and JSON backups [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L35).
- [internal/editor](https://github.com/reeper316099/Classpad/blob/main/internal/editor): Block-based note editor core written in Go and compiled to WebAssembly [docs/ARCHITECTURE.md:32](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L32).
- [apps/web](https://github.com/reeper316099/Classpad/blob/main/apps/web): React 18 + Vite renderer application providing the user interface [docs/ARCHITECTURE.md:30](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L30).
- `packages/*`: Frozen TypeScript reference implementations ([packages/grades](https://github.com/reeper316099/Classpad/blob/main/packages/grades), [packages/jsonstore](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore), [packages/importers](https://github.com/reeper316099/Classpad/blob/main/packages/importers), [packages/server](https://github.com/reeper316099/Classpad/blob/main/packages/server)) retained for verification and golden harness tests [docs/ARCHITECTURE.md:23-29](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L23-L29), [docs/go-port/README.md:63-64](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L63-L64).

Sources: [docs/ARCHITECTURE.md:21-37](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L21-L37), [README.md:50-57](https://github.com/reeper316099/Classpad/blob/main/README.md#L50-L57)

---

## Key Product Features and Principles

Classpad unifies student productivity workflows under strict local-first and security guarantees:
- **Grades You Can Trust**: Exact-decimal engine with multiple grading schemes, drop-lowest policies, late penalties, what-if override modeling, needed-score solvers, and step-by-step calculation breakdowns [README.md:16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16).
- **Live Markdown Note Editor**: Block-based editor modelled after AppFlowy, featuring `/` command menus, Markdown shortcuts, wiki links, backlinks, and equation rendering [CHANGELOG.md:31-36](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L31-L36), [README.md:17](https://github.com/reeper316099/Classpad/blob/main/README.md#L17).
- **Planner & Timetable**: Integrated calendar, class scheduling, task management, workload heatmaps, study timers, and flashcards with spaced repetition [README.md:18-20](https://github.com/reeper316099/Classpad/blob/main/README.md#L18-L20).
- **Data Interchange & Importers**: Seamless import tools for Notion, CSV, ICS, and backups with preview and undo capabilities [README.md:19](https://github.com/reeper316099/Classpad/blob/main/README.md#L19).
- **Architectural Principles**: The disk serves as the database with real-time file watching [docs/ARCHITECTURE.md:40-41](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L40-L41); API requests are local-only and protected by per-launch bearer tokens [docs/ARCHITECTURE.md:42-44](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L42-L44); numbers are explainable via structured steps [docs/ARCHITECTURE.md:48-49](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L48-L49); and strict Content Security Policies prevent any unapproved network requests [docs/ARCHITECTURE.md:50-51](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L50-L51).

Sources: [README.md:14-23](https://github.com/reeper316099/Classpad/blob/main/README.md#L14-L23), [docs/ARCHITECTURE.md:38-51](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L38-L51)

---

## Child Pages

- [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow) — Prerequisites, workspace scripts, and dev tooling configs.
- [Repository Structure & Shared Types](1.2-Repository-Structure-and-Shared-Types) — Monorepo layout, Go and TS packages, and shared schemas.
- [The Go Port: Migration from Electron/TypeScript](1.3-The-Go-Port-Migration-from-Electron-TypeScript) — Architectural transition from Electron+Fastify to a single Go binary.

---
