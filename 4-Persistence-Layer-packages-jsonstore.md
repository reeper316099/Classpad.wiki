# Persistence Layer (packages/jsonstore)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [package-lock.json](https://github.com/reeper316099/Classpad/blob/main/package-lock.json)
- [packages/jsonstore/src/errors.ts](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/errors.ts)
- [packages/jsonstore/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/index.ts)
- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts)

</details>



## Purpose and Scope

The `packages/jsonstore` package serves as the foundational local-first storage engine for Classpad. It provides an atomic, file-system-backed document and markdown store designed to handle structured JSON records, text notes, cryptographic envelopes, schema migrations, concurrency control, and automated backups without requiring a traditional database server. 

This page provides a high-level architectural overview of the persistence layer. For lower-level implementation details, refer to the following child pages:
- [JsonStore Internals](4.1-JsonStore-Internals) — Atomic writes, path resolution guards, process `.lock`, crypto envelopes, `watch()` via chokidar, events, batch transactions.
- [Concurrency, Migrations & Stable Serialization](4.2-Concurrency-Migrations-and-Stable-Serialization) — `KeyedMutex`, `migrate()`, `stableStringify`, `StoreError` codes.
- [Backups, Quarantine & Recovery](4.3-Backups-Quarantine-and-Recovery) — `backup.ts`, pruning, pre-migration backups, corruption quarantine and restore flow, data format on disk (`docs/DATA_FORMAT.md`).

```mermaid
graph TD
    A["Client Requests"] --> B["JsonStore Class"]
    B --> C["KeyedMutex Concurrency"]
    B --> D["Atomic File IO"]
    B --> E["Crypto Envelopes"]
    D --> F["File System Root"]
    
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: `packages/jsonstore/src/store.ts:43-66`, `packages/jsonstore/src/index.ts:1-17`

---

## 4.1. JsonStore Internals

The core engine is encapsulated by the `JsonStore` class defined in `packages/jsonstore/src/store.ts` [packages/jsonstore/src/store.ts:43](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L43). It manages data directory lifecycles, ensures process exclusivity via a `.lock` PID file, resolves relative paths safely to prevent directory traversal attacks, and intercepts file modifications using `chokidar` watchers. Write operations utilize a two-phase temporary file write followed by an atomic `fs.rename` to prevent partial corruption.

For comprehensive details on atomic writing strategies, path resolution safeguards, crypto envelopes, external change detection events, and batch transactions, see [JsonStore Internals](4.1-JsonStore-Internals).

Sources: `packages/jsonstore/src/store.ts:43-194`

---

## 4.2. Concurrency, Migrations & Stable Serialization

To prevent race conditions during concurrent read/write cycles across asynchronous operations, `JsonStore` coordinates access using a `KeyedMutex` utility [packages/jsonstore/src/store.ts:45](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L45). Data structures evolve safely across software versions through the `migrate()` utility, which sequentially applies versioned transformation steps. Serialization is normalized using `stableStringify` to produce deterministic hashes and clean diffs. Exceptional conditions are captured uniformly via `StoreError` [packages/jsonstore/src/errors.ts:1](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/errors.ts#L1).

For detailed information on mutex locking mechanics, schema migration schemas, deterministic serialization rules, and error code classifications (`INVALID`, `CORRUPT`, `LOCKED`, `IO`, `PATH`, `ENCRYPTED`, `DECRYPT`), see [Concurrency, Migrations & Stable Serialization](4.2-Concurrency-Migrations-and-Stable-Serialization).

```mermaid
graph TD
    U["User Update"] --> M["KeyedMutex acquire"]
    M --> S["stableStringify Data"]
    S --> V["Schema Validation & migrate"]
    V --> E["StoreError Handling"]
    
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: `packages/jsonstore/src/store.ts:43-46`, `packages/jsonstore/src/errors.ts:1-11`, `packages/jsonstore/src/stable.ts:1-15`, `packages/jsonstore/src/migrate.ts:1-20`

---

## 4.3. Backups, Quarantine & Recovery

Data safety and disaster recovery are handled through automated snapshot utilities in `backup.ts`. The store provides automated backup routines prior to destructive operations (such as bulk re-encryption or schema migrations), trims historical archives according to retention policies, and quarantines corrupted or unparseable files to preserve system stability.

For deep-dives into backup creation, pruning logic, pre-migration snapshots, quarantine mechanics, and the physical disk layout described in `docs/DATA_FORMAT.md`, see [Backups, Quarantine & Recovery](4.3-Backups-Quarantine-and-Recovery).

Sources: `packages/jsonstore/src/store.ts:10-15`, `packages/jsonstore/src/store.ts:125-153`
