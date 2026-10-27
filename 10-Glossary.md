# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md)
- [package-lock.json](https://github.com/reeper316099/Classpad/blob/main/package-lock.json)
- [package.json](https://github.com/reeper316099/Classpad/blob/main/package.json)
- [packages/grades/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts)
- [packages/jsonstore/src/store.ts](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts)
- [packages/server/src/api.test.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/api.test.ts)
- [packages/server/src/app.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts)

</details>



This wiki page provides technical definitions for Classpad-specific architectural terms, data structures, subsystem states, and configuration flags. Each entry points directly to the underlying code implementations within the monorepo.

## Core Architecture & Persistence

### local-first
An architectural pattern where user data resides exclusively on the local machine within a designated data directory (`CLASSPAD_DATA_DIR`), operating entirely offline without relying on remote servers, external user accounts, or cloud synchronization.
- Sources: `[CHANGELOG.md:40-42](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L40-L42)`, `[package.json:31-31](https://github.com/reeper316099/Classpad/blob/main/package.json#L31-L31)`

### JsonStore
The foundational persistence abstraction located in `packages/jsonstore` that handles atomic file I/O, directory creation, read/write locking, path resolution, and event broadcasting for all JSON and Markdown data files.
- Sources: `[packages/jsonstore/src/store.ts:43-66](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L43-L66)`

### KeyedMutex
A concurrency control mechanism (`KeyedMutex`) implemented within `packages/jsonstore` that serializes asynchronous read and write operations on a per-file or per-key basis, preventing race conditions during concurrent updates.
- Sources: `[packages/jsonstore/src/store.ts:45-45](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L45-L45)`, `[packages/jsonstore/src/store.ts:104-123](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L104-L123)`

### quarantine
An error-recovery state triggered by `JsonStore` when a file fails strict validation or schema parsing; corrupted or malformed files are moved into an isolated quarantine path to protect the active database state.
- Sources: `[packages/jsonstore/src/store.ts:33-38](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L33-L38)`

### envelope
An encrypted data container format identified by `isEnvelope()`, storing encrypted ciphertext along with metadata required for AES-256-GCM decryption when the database is unlocked.
- Sources: `[packages/jsonstore/src/store.ts:116-122](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L116-L122), [packages/jsonstore/src/crypto.ts:1-20](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/crypto.ts#L1-L20)`

---
### Diagram: Natural Language Space to Code Entity Space (Persistence Layer)

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Space"]
        LF["Local-First Storage"]
        JS["JsonStore Engine"]
        KM["Keyed Mutex"]
        Q["Quarantine State"]
        E["Encryption Envelope"]
    end

    subgraph CodeEntity["Code Entity Space"]
        CLI["packages/jsonstore/src/store.ts:JsonStore"]
        MUT["packages/jsonstore/src/mutex.ts:KeyedMutex"]
        ENV["packages/jsonstore/src/crypto.ts:isEnvelope"]
        ERR["packages/jsonstore/src/errors.ts:StoreError"]
    end

    LF --> CLI
    JS --> CLI
    KM --> MUT
    Q --> ERR
    E --> ENV
```
- Sources: `[packages/jsonstore/src/store.ts:43-122](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/store.ts#L43-L122), [packages/jsonstore/src/crypto.ts:1-20](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore/src/crypto.ts#L1-L20)`

---

## Security & Network Subsystems

### per-launch token
A cryptographically secure random token (`randomBytes(24).toString('hex')`) generated dynamically each time the Fastify API server boots up, required as a Bearer token for all `/api/v1` HTTP requests to prevent unauthorized cross-origin access.
- Sources: `[packages/server/src/app.ts:128-130](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L128-L130)`

### DNS-rebinding guard
An incoming request security middleware in `createApp` that inspects the HTTP `Host` header against allowed loopback addresses and port bindings, rejecting external or malicious domain resolutions with a `403 BAD_HOST` error.
- Sources: `[packages/server/src/app.ts:159-172](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L159-L172)`

### app lock
A security subsystem implemented by `LockService` that enforces optional AES-256-GCM encryption at rest utilizing `scrypt` key derivation, locking access to data collections until a valid passphrase is provided.
- Sources: `[packages/server/src/app.ts:136-136](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L136-L136), [CHANGELOG.md:68-68](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L68-L68)`

### OPEN_WHEN_LOCKED
A route exclusion set (`OPEN_WHEN_LOCKED`) defining API endpoints (such as `/api/v1/health`, `/api/v1/lock/status`, and `/api/v1/lock/unlock`) that remain accessible even when the application store is locked.
- Sources: `[packages/server/src/app.ts:76-76](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L76-L76)`

---
### Diagram: Natural Language Space to Code Entity Space (Security Subsystems)

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Space"]
        PLT["Per-Launch Token"]
        DBG["DNS-Rebinding Guard"]
        AL["App Lock Service"]
        OWL["Open When Locked Routes"]
    end

    subgraph CodeEntity["Code Entity Space"]
        APP["packages/server/src/app.ts:createApp"]
        LOCK["packages/server/src/lock.ts:LockService"]
        SET["packages/server/src/app.ts:OPEN_WHEN_LOCKED"]
        ERR["packages/server/src/errors.ts:ApiError"]
    end

    PLT --> APP
    DBG --> APP
    DBG --> ERR
    AL --> LOCK
    OWL --> SET
```
- Sources: `[packages/server/src/app.ts:76-172](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L76-L172), [CHANGELOG.md:68-68](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L68-L68)`

---

## Grades & Academic Engine

### exact-decimal engine
The precision numeric computation library (`packages/grades`) built on arbitrary-precision arithmetic to calculate assignment weights, category scores, and GPA metrics without floating-point rounding errors.
- Sources: `[packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10), [CHANGELOG.md:46-47](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L46-L47)`

### what-if
A speculative grade simulation feature allowing users to input hypothetical scores for uncompleted assignments via `/grades/what-if` without persisting changes to the underlying storage files.
- Sources: `[packages/server/src/api.test.ts:159-164](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/api.test.ts#L159-L164)`

### needed-score solver
An algorithmic solver (`/grades/needed`) that computes the exact grade percentage or letter score required on remaining assignments to achieve a user-defined target grade.
- Sources: `[packages/server/src/api.test.ts:165-168](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/api.test.ts#L165-L168)`

### sensitivity
An analytical breakdown metric that measures how heavily a specific assignment or category impacts the final course grade if its score shifts.
- Sources: `[CHANGELOG.md:48-48](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L48-L48)`

### grading scheme modes
Configurable strategies for computing class grades, supporting assignment-weights, category-weights, and raw points formulas.
- Sources: `[CHANGELOG.md:46-47](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L46-L47)`

### honors level
A modifier applied to course weighting schemes or GPA scale computations to account for advanced academic difficulty.
- Sources: `[CHANGELOG.md:49-49](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L49-L49)`

- Sources: `[packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10), [CHANGELOG.md:46-49](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L46-L49), [packages/server/src/api.test.ts:159-168](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/api.test.ts#L159-L168)`

---

## Planner, Study & Editor Features

### cascade
The relational deletion behavior where removing a parent entity (such as a `Semester` or `Class`) automatically deletes or unlinks dependent child records (such as `Assignments`) after taking an automatic backup.
- Sources: `[packages/server/src/api.test.ts:129-136](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/api.test.ts#L129-L136)`

### SRS/cloze
Spaced repetition system (SM-2 style algorithm) and cloze deletion parsing (`extractClozeCards`) that dynamically generates flashcard review items from markdown notes.
- Sources: `[packages/server/src/app.ts:20-20](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L20-L20), [CHANGELOG.md:64-65](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L64-L65)`

### urgency
A computed planner metric evaluating deadlines, task priorities, and workload distribution to surface actionable items on the dashboard.
- Sources: `[CHANGELOG.md:54-55](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L54-L55)`

### slash menu
An interactive command palette triggered by typing `/` within the CodeMirror markdown editor, presenting block creation options (headings, lists, code blocks, math equations, tables).
- Sources: `[CHANGELOG.md:13-13](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L13-L13)`

### toggle blocks
Collapsible content blocks stored as portable HTML `<details>` elements within markdown files, supporting nested list items and headers.
- Sources: `[CHANGELOG.md:20-20](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L20-L20)`

- Sources: `[packages/server/src/app.ts:20-20](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L20-L20), [CHANGELOG.md:13-20](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L13-L20), [CHANGELOG.md:54-55](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L54-L55), [CHANGELOG.md:64-65](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L64-L65)`

---

## Import, Sync & Quality Control

### declarative plugin
A zero-code integration method defined via a JSON schema file placed in the `plugins/` directory, used to instruct the importer service on mapping external CSV structures.
- Sources: `[CHANGELOG.md:36-36](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L36-L36)`

### previewId/strategy
Parameters used by the `ImportService` pipeline to execute staged data imports with conflict resolution strategies and transaction previews before committing changes.
- Sources: `[packages/server/src/app.ts:47-47](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L47-L47), [CHANGELOG.md:58-58](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L58-L58)`

### SLACK
Performance budget threshold limits enforced during automated test suites to ensure responsiveness under high-load fixture sets (e.g., 10,000 notes and 5,000 assignments).
- Sources: `[CHANGELOG.md:74-74](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L74-L74)`

### guard script
A pre-commit validation script (`scripts/guard-private.mjs`) configured via `simple-git-hooks` to prevent unintended leakage of sensitive fixtures or private configurations.
- Sources: `[package.json:21-21](https://github.com/reeper316099/Classpad/blob/main/package.json#L21-L21), [package.json:34-36](https://github.com/reeper316099/Classpad/blob/main/package.json#L34-L36)`

- Sources: `[CHANGELOG.md:36-58](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L36-L58), [CHANGELOG.md:74-74](https://github.com/reeper316099/Classpad/blob/main/CHANGELOG.md#L74-L74), [package.json:21-36](https://github.com/reeper316099/Classpad/blob/main/package.json#L21-L36), [packages/server/src/app.ts:47-47](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts#L47-L47)`
