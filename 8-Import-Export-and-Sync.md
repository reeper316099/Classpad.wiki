# Import, Export & Sync

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SECURITY.md](https://github.com/reeper316099/Classpad/blob/main/SECURITY.md)
- [apps/web/src/components/GradesWorkspace.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/GradesWorkspace.tsx)
- [apps/web/src/components/GradingSetup.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/components/GradingSetup.tsx)
- [apps/web/src/pages/Gpa.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/Gpa.tsx)
- [apps/web/src/pages/ImportExport.tsx](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/ImportExport.tsx)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md)
- [e2e/m9.spec.ts](https://github.com/reeper316099/Classpad/blob/main/e2e/m9.spec.ts)
- [packages/importers/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/importers/src/index.ts)
- [packages/server/src/exportService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts)
- [packages/server/src/importService.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts)
- [packages/shared/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/index.ts)

</details>



## Purpose and Scope

This page provides a high-level overview of data interchange within Classpad, covering imports (Notion archives, CSV spreadsheets, LMS gradebooks, calendar files, and JSON backups), export formats (CSV, ICS, Markdown vaults, JSON), folder synchronization, and declarative plugins. 

Data interchange architecture separates pure parsing logic (`packages/importers`) from server-side state coordination (`packages/server/src/importService.ts`, `packages/server/src/exportService.ts`) and frontend interactions (`apps/web/src/pages/ImportExport.tsx`) [docs/ARCHITECTURE.md:28].

```mermaid
title: "Import Preview and Commit Pipeline"
graph TD
    subgraph "Natural Language Space"
        A["User Uploads Archive or File"] --> B["Generate Import Preview Draft"]
        B --> C["Review Summary & Warnings"]
        C --> D["Commit Changes or Undo Import"]
    end
    subgraph "Code Entity Space"
        E["ImportExportPage apps/web/src/pages/ImportExport.tsx:95"] --> F["ImportService.preview packages/server/src/importService.ts:114"]
        F --> G["ImportService.commit apps/web/src/pages/ImportExport.tsx:115"]
        G --> H["ImportService.undo apps/web/src/pages/ImportExport.tsx:120"]
    end
```

Sources: [apps/web/src/pages/ImportExport.tsx:95-126](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/ImportExport.tsx#L95-L126), [packages/server/src/importService.ts:114-155](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts#L114-L155), [docs/ARCHITECTURE.md:28](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L28)

---

## Child Pages

- **8.1 Importers Package** — For details, see [Importers Package](8.1-Importers-Package). Covers `packages/importers`: parsing logic for Notion exports (`notion.ts`, `notionBody.ts`), general parser (`parse.ts`), CSV imports (`csvImport.ts`), mapping configurations (`mapping.ts`, `builtinMappings.ts`), backups (`backup.ts`), types, and fallback resolution rules [packages/importers/src/index.ts:1-13].
- **8.2 Server Import/Export & Sync Services** — For details, see [Server Import/Export & Sync Services](8.2-Server-Import-Export-and-Sync-Services). Covers `ImportService` preview/commit/undo workflows, `exportService` formats (`exportCsv`, `exportIcs`, `exportJson`, `exportMarkdownVault`), folder sync, and attachment bundling [packages/server/src/exportService.ts:27-213, packages/server/src/importService.ts:102-155].
- **8.3 Declarative Plugins** — For details, see [Declarative Plugins](8.3-Declarative-Plugins). Covers JSON plugin specs in `plugins/`, schemas in `packages/shared/src/plugins.ts`, server-side loader routines in `packages/server/src/plugins.ts`, example specs like `marks-sheet.json`, and the `SyncFolderCard` UI [packages/shared/src/index.ts:9, e2e/m9.spec.ts:50-97].

---

## Core Interchange Modules & Routing

Classpad handles data movement through distinct subsystems that bridge frontend file pickers with backend validation pipelines and storage engines.

```mermaid
title: "Server Export and File Generation Routing"
graph TD
    subgraph "API Layer"
        R1["/api/v1/import/preview apps/web/src/pages/ImportExport.tsx:99"] --> S1["ImportService.preview packages/server/src/importService.ts:114"]
        R2["/api/v1/import/commit apps/web/src/pages/ImportExport.tsx:115"] --> S2["ImportService commit pipeline packages/server/src/importService.ts:1-630"]
        R3["Export Endpoints apps/web/src/pages/ImportExport.tsx:178"] --> S3["exportCsv / exportJson / exportMarkdownVault packages/server/src/exportService.ts:27-190"]
    end
```

Sources: [apps/web/src/pages/ImportExport.tsx:99-178](https://github.com/reeper316099/Classpad/blob/main/apps/web/src/pages/ImportExport.tsx#L99-L178), [packages/server/src/importService.ts:114-155](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/importService.ts#L114-L155), [packages/server/src/exportService.ts:27-190](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/exportService.ts#L27-L190)
