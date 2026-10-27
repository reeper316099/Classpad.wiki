# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/Classpad/blob/main/README.md)
- [SECURITY.md](https://github.com/reeper316099/Classpad/blob/main/SECURITY.md)
- [apps/desktop/src/main.ts](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/main.ts)
- [apps/desktop/src/preload.ts](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/preload.ts)
- [apps/web/src/lib/api.ts](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md)
- [packages/importers/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/importers/src/index.ts)
- [packages/server/src/exportService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts)
- [packages/server/src/importService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/index.ts)

</details>



## Purpose and Scope
Classpad is a local-first, offline student workspace designed for managing classes, assignments, exact-decimal grade calculations, Markdown notes, and academic planners [README.md:1-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L1-L5). The application operates entirely on the local machine with no network access, telemetry, accounts, or cloud synchronization [README.md:3-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L3-L5). 

This is a parent wiki page providing a high-level summary of the system architecture, monorepo layout, and architectural principles. Detailed documentation for specific subsystems is organized into child pages.

For information on workspace setup, npm scripts, and development workflows, see [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow). For details on package dependencies, Zod schemas, and shared types, see [Repository Structure & Shared Types](1.2-Repository-Structure-and-Shared-Types).

Sources: [README.md:1-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L1-L5)

---

## Monorepo Layout

The codebase is structured as an npm workspaces monorepo containing pure domain packages, a Fastify server, an Electron desktop wrapper, and a React frontend application [README.md:46-53](https://github.com/reeper316099/Classpad/blob/main/README.md#L46-L53).

### Diagram: System Architecture and Package Hierarchy

```mermaid
graph TD
  subgraph apps/desktop
    Main["apps/desktop/src/main.ts"]
    Preload["apps/desktop/src/preload.ts"]
  end
  subgraph apps/web
    Renderer["apps/web"]
  end
  subgraph packages/server
    FastifyServer["packages/server"]
  end
  subgraph packages/jsonstore
    JsonStore["packages/jsonstore"]
  end
  subgraph packages/grades
    GradesEngine["packages/grades"]
  end
  subgraph packages/importers
    Importers["packages/importers"]
  end
  subgraph packages/shared
    Shared["packages/shared"]
  end
  Renderer -->|"apiConfig()"| FastifyServer
  Main -->|"startServer()"| FastifyServer
  FastifyServer -->|"JsonStore"| JsonStore
  FastifyServer -->|"computeGrade()"| GradesEngine
  FastifyServer -->|"Importers"| Importers
  FastifyServer --> Shared
  GradesEngine --> Shared
```

Sources: [docs/ARCHITECTURE.md:6-32](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L6-L32), [README.md:46-53](https://github.com/reeper316099/Classpad/blob/main/README.md#L46-L53)

- `apps/desktop`: Electron main process configuration, window management, security lockdown, and native menu integration [docs/ARCHITECTURE.md:31](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L31).
- `apps/web`: React 18 frontend utilizing Vite, TanStack Query, and Zustand state stores [docs/ARCHITECTURE.md:30](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L30).
- `packages/server`: Local Fastify API server, repository management, search indexing, and synchronization services [docs/ARCHITECTURE.md:29](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L29).
- `packages/jsonstore`: Standalone atomic JSON and Markdown storage engine supporting file locking, chokidar watching, migrations, backups, and AES-256-GCM encryption [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L26).
- `packages/grades`: Pure decimal arithmetic engine for calculating course grades, categorical weights, drop-lowest policies, and credit-weighted GPA [docs/ARCHITECTURE.md:25](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L25).
- `packages/importers`: Pure parser functions converting Notion, CSV, ICS, and Markdown formats into structured `ImportPreview` drafts [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L28).
- `packages/shared`: Shared Zod validation schemas, TypeScript interfaces, enums, ULIDs, and SM-2 scheduling logic [docs/ARCHITECTURE.md:27](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L27).

Sources: [docs/ARCHITECTURE.md:21-32](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L21-L32), [README.md:46-53](https://github.com/reeper316099/Classpad/blob/main/README.md#L46-L53)

---

## Key Product Features

Classpad consolidates academic workflows into a single offline-capable interface:
- **Exact-Decimal Grade Engine**: Supports assignment weights, category weights, points modes, drop-lowest policies, late penalties, and step-by-step calculation transparency [README.md:16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16).
- **Live Markdown Note Editor**: A single live view supporting block commands via `/`, inline code, math equations via KaTeX, wiki links, backlinks, and PDF viewing [README.md:17](https://github.com/reeper316099/Classpad/blob/main/README.md#L17).
- **Planner & Timetable**: Integrated calendar, task lists, workload heatmaps, study timers, and productivity statistics [README.md:18](https://github.com/reeper316099/Classpad/blob/main/README.md#L18).
- **Data Interchange**: Importers for Notion exports, CSV gradebooks, ICS calendars, and JSON backups [README.md:19](https://github.com/reeper316099/Classpad/blob/main/README.md#L19).
- **Optional Modules**: Toggleable modules including journals, contacts, activities, internships, admissions, budgets, and SRS flashcards [README.md:20](https://github.com/reeper316099/Classpad/blob/main/README.md#L20).

Sources: [README.md:14-23](https://github.com/reeper316099/Classpad/blob/main/README.md#L14-L23)

---

## Architectural Principles

The codebase enforces strict design constraints to guarantee data ownership, local performance, and security:

### Diagram: Runtime Client-Server IPC and Local-First Boundary

```mermaid
graph LR
  subgraph Renderer Process
    WebUI["apps/web"]
    ApiModule["apps/web/src/lib/api.ts"]
  end
  subgraph Main Process
    ElectronMain["apps/desktop/src/main.ts"]
    PreloadBridge["apps/desktop/src/preload.ts"]
  end
  subgraph Local Server
    FastifyRouter["packages/server/src/app.ts"]
    ContextService["packages/server/src/context.ts"]
  end
  WebUI --> ApiModule
  ApiModule -->|"Bearer Token /api/v1"| FastifyRouter
  ElectronMain -->|"startServer()"| FastifyRouter
  PreloadBridge -->|"ipcRenderer"| ElectronMain
  FastifyRouter --> ContextService
```

Sources: [apps/desktop/src/main.ts:148-157](https://github.com/reeper316099/Classpad/blob/main/apps/desktop/src/main.ts#L148-L157), [apps/web/src/lib/api.ts:42-78](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/lib/api.ts#L42-L78), [docs/ARCHITECTURE.md:6-12](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L6-L12)

- **Local-First Persistence**: The disk serves as the primary database. Repositories maintain in-memory maps while writing directly to structured files through `packages/jsonstore` [docs/ARCHITECTURE.md:35-36](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L35-L36).
- **Security Isolation**: The local Fastify server binds exclusively to the loopback interface, protected by a cryptographically random per-launch bearer token and a strict Content Security Policy [SECURITY.md:17-20](https://github.com/reeper316099/Classpad/blob/main/SECURITY.md#L17-L20). The Electron renderer runs inside a sandboxed context without direct Node.js integration [SECURITY.md:21-22](https://github.com/reeper316099/Classpad/blob/main/SECURITY.md#L21-L22).
- **Explainable Computation**: Pure business logic modules (such as `packages/grades`) separate calculation engines from UI rendering, outputting step-by-step breakdown objects [docs/ARCHITECTURE.md:25,44](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md:25,44).

Sources: [docs/ARCHITECTURE.md:33-46](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L33-L46), [SECURITY.md:17-24](https://github.com/reeper316099/Classpad/blob/main/SECURITY.md#L17-L24)

---

## Child Pages

- [Getting Started & Development Workflow](1.1-Getting-Started-and-Development-Workflow)
- [Repository Structure & Shared Types](1.2-Repository-Structure-and-Shared-Types)
