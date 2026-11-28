# Persistence Layer (internal/jsonstore)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/jsonstore/backup.go](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/backup.go)
- [internal/jsonstore/backup_windows_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/backup_windows_test.go)
- [internal/jsonstore/store_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/store_test.go)
- [package-lock.json](https://github.com/reeper316099/Classpad/blob/main/package-lock.json)
- [packages/jsonstore/package.json](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/package.json)
- [packages/jsonstore/src/backup.ts](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/backup.ts)
- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts)
- [packages/server/package.json](https://github.com/reeper316099/Classpad/blob/main/packages/server/package.json)
- [packages/server/src/app.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts)
- [packages/shared/package.json](https://github.com/reeper316099/Classpad/blob/main/packages/shared/package.json)
- [packages/shared/src/plugins.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/plugins.ts)
- [packages/shared/src/shared.test.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/shared.test.ts)

</details>



## Purpose and Scope

The [internal/jsonstore](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore) package serves as the foundational local-first storage engine for Classpad in Go (porting the frozen TypeScript reference in [packages/jsonstore](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore)). It provides an atomic, file-system-backed document and markdown store designed to handle structured JSON records, text notes, cryptographic envelopes, schema migrations, concurrency control, and automated backups without requiring a traditional database server.

This page provides a high-level architectural overview of the persistence layer. For lower-level implementation details, refer to the following child pages:
- [Store Internals](4.1-Store-Internals) — `store.go` atomic writes and path guards, per-file locking, `alive_unix`/`alive_windows` process lock liveness, `crypto.go` envelopes, `parse.go`, `stable.go` deterministic serialization, `errors.go` `StoreError` codes.
- [File Watching & External Edits](4.2-File-Watching-and-External-Edits) — `watch.go` `fsnotify`-based watcher, ignore rules, validation of hand edits, external-change vs invalid-edit events, SSE propagation to the UI.
- [Backups, Quarantine & Recovery](4.3-Backups-Quarantine-and-Recovery) — `backup.go` zipped backups and pruning, pre-migration/pre-import backups, corruption quarantine and restore flow, Windows-specific backup tests, on-disk data format.

```mermaid
graph TD
    ClientReq["Client Requests"] --> JsonStoreStruct["JsonStore"]
    JsonStoreStruct --> KeyedMutexLock["KeyedMutex Concurrency"]
    JsonStoreStruct --> RawWriteIO["rawWrite & Atomic FS"]
    JsonStoreStruct --> CryptoEnv["Crypto Envelopes"]
    RawWriteIO --> FileSys["File System Root"]
    
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: [internal/jsonstore/store.go:1-60](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/store.go#L1-L60), [packages/jsonstore/src/store.ts:43-66](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L43-L66)

---

## 4.1. Store Internals

The core storage engine is encapsulated by the `Store` struct defined in [internal/jsonstore/store.go](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/store.go). It manages data directory lifecycles, ensures process exclusivity via `.lock` PID files alongside platform-specific liveness checks (`alive_unix.go` and `alive_windows.go`), resolves relative paths safely to prevent directory traversal attacks, and coordinates concurrent file operations. Write operations utilize temporary files followed by an atomic rename to prevent partial corruption.

For comprehensive details on atomic writing strategies, path resolution safeguards, crypto envelopes, parse routines, and deterministic serialization (`stable.go`), see [Store Internals](4.1-Store-Internals).

```mermaid
graph TD
    OpenCall["Store.Open"] --> LockCheck["acquireLock"]
    LockCheck --> PIDCheck["alive_unix / alive_windows"]
    OpenCall --> SafeResolve["Resolve Path Guard"]
    OpenCall --> WriteOp["rawWrite & fs.Rename"]
    
    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
Sources: [internal/jsonstore/store.go:1-120](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/store.go#L1-L120), [packages/jsonstore/src/store.ts:43-194](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L43-L194)

---

## 4.2. File Watching & External Edits

Classpad monitors local data folders for external modifications (such as manual edits to markdown files or external sync actions) using an `fsnotify`-backed watcher in `watch.go`. The watcher applies specific ignore rules, validates hand-edited content against schemas or structural constraints, classifies changes as external updates versus invalid edits, and dispatches events up to the server layer for real-time propagation through Server-Sent Events (SSE) to the UI.

For deep dives into `fsnotify` event loops, debounce strategies, validation handlers, and UI sync notifications, see [File Watching & External Edits](4.2-File-Watching-and-External-Edits).

Sources: [packages/jsonstore/src/store.ts:1-51](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L1-L51), [packages/jsonstore/src/store.ts:33-38](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L33-L38)

---

## 4.3. Backups, Quarantine & Recovery

Data safety and disaster recovery are handled through automated snapshot utilities implemented in `backup.go`. The persistence layer creates compressed zipped backups prior to destructive operations (such as bulk re-encryption or schema migrations), prunes old archives based on retention policies, and quarantines corrupted or unparseable files to preserve overall system stability. Platform-specific edge cases, such as handling locked files on Windows via `backup_windows_test.go`, are fully integrated into the test suite.

For deep-dives into backup creation, pruning logic, pre-migration snapshots, quarantine mechanics, and the physical disk layout, see [Backups, Quarantine & Recovery](4.3-Backups-Quarantine-and-Recovery).

Sources: [internal/jsonstore/backup.go:1-184](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/backup.go#L1-L184), [internal/jsonstore/backup_windows_test.go:1-31](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore/backup_windows_test.go#L1-L31), [packages/jsonstore/src/backup.ts:1-70](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/backup.ts#L1-L70)

---
