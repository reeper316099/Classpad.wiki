# Import, Export & Sync

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/importers/archive.go](https://github.com/reeper316099/Classpad/blob/main/internal/importers/archive.go)
- [internal/importers/bench_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/importers/bench_test.go)
- [internal/importers/csv.go](https://github.com/reeper316099/Classpad/blob/main/internal/importers/csv.go)
- [packages/importers/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/importers/src/index.ts)
- [packages/server/src/exportService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts)
- [packages/server/src/importService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/index.ts)

</details>



## Purpose and Scope

This page provides a high-level overview of data interchange within Classpad, covering imports (Notion archives, CSV spreadsheets, LMS gradebooks, calendar files, and JSON backups), export formats (CSV, ICS, Markdown vaults, JSON), folder synchronization, and declarative plugins. 

Data interchange architecture separates pure parsing and archive handling logic ([internal/importers/archive.go](https://github.com/reeper316099/Classpad/blob/main/internal/importers/archive.go), [internal/importers/csv.go](https://github.com/reeper316099/Classpad/blob/main/internal/importers/csv.go)) from server-side state coordination ([packages/server/src/importService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts), [packages/server/src/exportService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts)) and frontend interactions ([apps/web/src/pages/ImportExport.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/ImportExport.tsx)) [internal/importers/archive.go:22-26](https://github.com/reeper316099/Classpad/blob/main/internal/importers/archive.go#L22-L26), [internal/importers/csv.go:44-81](https://github.com/reeper316099/Classpad/blob/main/internal/importers/csv.go#L44-L81), [packages/server/src/importService.ts:102-155](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts#L102-L155).

```mermaid
---
title: Import Preview and Commit Pipeline
---
graph TD
    subgraph "Natural Language Space"
        A["User Uploads Archive or File"] --> B["Generate Import Preview Draft"]
        B --> C["Review Summary & Warnings"]
        C --> D["Commit Changes or Undo Import"]
    end
    subgraph "Code Entity Space"
        E["ImportExportPage apps/web/src/pages/ImportExport.tsx:95"] --> F["ImportService.preview packages/server/src/importService.ts:114"]
        F --> G["ImportService.commit packages/server/src/importService.ts:115"]
        G --> H["ImportService.undo packages/server/src/importService.ts:120"]
    end
```

Sources: [apps/web/src/pages/ImportExport.tsx:95-126](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/ImportExport.tsx#L95-L126), [packages/server/src/importService.ts:114-155](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts#L114-L155), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L28)

---

## Child Pages

- **8.1 Importers Package** — For details, see [Importers Package (internal/importers)](8.1-Importers-Package-internal-importers). Covers [internal/importers](https://github.com/reeper316099/Classpad/blob/main/internal/importers): archive zip handling (`archive.go`), CSV parsing (`csv.go`), calendar parsing, mapping configurations, backups, and fallback resolution rules [internal/importers/archive.go:22-26](https://github.com/reeper316099/Classpad/blob/main/internal/importers/archive.go#L22-L26), [internal/importers/csv.go:44-81](https://github.com/reeper316099/Classpad/blob/main/internal/importers/csv.go#L44-L81).
- **8.2 Server Import/Export & Sync Services** — For details, see [Server Import/Export & Sync Services](8.2-Server-Import-Export-and-Sync-Services). Covers `ImportService` preview/commit/undo workflows, `exportService` formats (`exportCsv`, `exportIcs`, `exportJson`, `exportMarkdownVault`), folder sync, and attachment bundling [packages/server/src/exportService.ts:27-213](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts#L27-L213), [packages/server/src/importService.ts:102-155](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts#L102-L155).
- **8.3 Declarative Plugins** — For details, see [Declarative Mapping Plugins](8.3-Declarative-Mapping-Plugins). Covers JSON plugin specs in `plugins/`, schemas in [packages/shared/src/plugins.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/plugins.ts), server-side loader routines, example specs, and the `SyncFolderCard` UI [packages/shared/src/index.ts:9](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/index.ts#L9).

---

## Core Interchange Modules & Routing

Classpad handles data movement through distinct subsystems that bridge frontend file pickers with backend validation pipelines and storage engines.

```mermaid
---
title: Server Export and File Generation Routing
---
graph TD
    subgraph "Natural Language Space"
        NL1["User Requests CSV, ICS, or Markdown Vault Export"] --> NL2["Server Generates Serialized Archive or Payload"]
        NL2 --> NL3["Browser Downloads Export Artifact"]
    end
    subgraph "Code Entity Space"
        CE1["exportCsv packages/server/src/exportService.ts:27"] --> CE2["exportIcs packages/server/src/exportService.ts:131"]
        CE2 --> CE3["exportJson packages/server/src/exportService.ts:165"]
        CE3 --> CE4["exportMarkdownVault packages/server/src/exportService.ts:190"]
    end
```

Sources: [packages/server/src/exportService.ts:27-190](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts#L27-L190), [packages/server/src/importService.ts:114-155](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts#L114-L155)

---
