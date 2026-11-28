# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Classpad/blob/main/README.md)
- [cmd/classpad-server/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md)
- [docs/go-port/README.md](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md)
- [internal/server/core.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/core.go)
- [internal/server/server_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/server_test.go)
- [internal/server/testdata/api-golden.json.gz](https://github.com/reeper316099/Classpad/blob/main/internal/server/testdata/api-golden.json.gz)
- [packages/grades/FROZEN.md](https://github.com/reeper316099/Classpad/blob/main/packages/grades/FROZEN.md)
- [packages/shared/src/ids.ts](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/ids.ts)
- [scripts/api-parity.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/api-parity.mjs)

</details>



This wiki page provides technical definitions for Classpad-specific architectural terms, data structures, subsystem states, and runtime configuration flags. Each entry points directly to the underlying code implementations within the monorepo.

---

## 1. Architecture & Persistence Terms

### local-first
An architectural pattern where user data resides exclusively on the local machine within a designated data directory (`CLASSPAD_DATA_DIR`), operating entirely offline without relying on remote servers, external user accounts, or cloud synchronization.
- Sources: [README.md:3-5](https://github.com/reeper316099/Classpad/blob/main/README.md#L3-L5), [docs/ARCHITECTURE.md:3-4](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L4)

### Wails 3
The desktop application shell framework used to wrap the Go backend and React frontend into a single native binary using the operating system's native web view.
- Sources: [docs/go-port/README.md:3-5](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L3-L5), [docs/ARCHITECTURE.md:3-7](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L7)

### WebView2 / WebKitGTK
The native system web view runtimes utilized by Wails across platforms (WebView2 on Windows, WebKit on macOS, WebKitGTK on Linux) to render the React UI without bundling a heavy Chromium instance.
- Sources: [docs/go-port/README.md:4-5](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L4-L5)

### in-process API
The execution model where the Go HTTP API (`net/http`) runs inside the same process as the Wails shell, bypassing network port bindings entirely and routing web view requests directly to internal handlers.
- Sources: [docs/go-port/README.md:10-10](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L10), [docs/go-port/README.md:54-56](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L54-L56)

### frozen package
A reference TypeScript implementation (such as [packages/jsonstore](https://github.com/reeper316099/Classpad/blob/main/packages/jsonstore), [packages/grades](https://github.com/reeper316099/Classpad/blob/main/packages/grades), [packages/importers](https://github.com/reeper316099/Classpad/blob/main/packages/importers), and [packages/server](https://github.com/reeper316099/Classpad/blob/main/packages/server)) that has been completely ported to Go, preserved strictly as a read-only behavioral specification checked via automated parity harnesses.
- Sources: [docs/go-port/README.md:63-64](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L63-L64), [packages/grades/FROZEN.md:1-8](https://github.com/reeper316099/Classpad/blob/main/packages/grades/FROZEN.md#L1-L8)

### JsonStore envelope
An encrypted data container format that encapsulates ciphertexts along with metadata required for AES-256-GCM decryption when the database is unlocked.
- Sources: [docs/go-port/README.md:27-29](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L27-L29)

### quarantine
An error-recovery state triggered by [internal/jsonstore](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore) when a file fails strict validation or schema parsing; corrupted or malformed files are moved into an isolated quarantine path to protect active state.
- Sources: [docs/ARCHITECTURE.md:26-26](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L26)

### KeyedMutex
A concurrency control mechanism that serializes asynchronous read and write operations on a per-file or per-key basis, preventing race conditions during concurrent updates.
- Sources: [docs/ARCHITECTURE.md:26-26](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L26)

---
### Diagram: Natural Language Space to Code Entity Space (Persistence & Architecture)

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Space"]
        LF["Local-First Storage"]
        WAILS["Wails 3 Shell"]
        JSE["JsonStore Envelope"]
        Q["Quarantine State"]
        KM["Keyed Mutex"]
    end

    subgraph CodeEntity["Code Entity Space"]
        CLI["cmd/classpad/main.go"]
        STORE["internal/jsonstore/store.go"]
        CRYPTO["internal/jsonstore/crypto.go"]
        API["internal/server/server.go"]
    end

    LF --> STORE
    WAILS --> CLI
    JSE --> CRYPTO
    Q --> STORE
    KM --> STORE
```
Sources: [docs/go-port/README.md:3-11](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L3-L11), [docs/ARCHITECTURE.md:3-18](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L3-L18)

---

## 2. Security & Runtime Subsystems

### per-launch token
A cryptographically secure random token generated dynamically each time the server boots up, required as a Bearer token for all `/api/v1` HTTP requests to prevent unauthorized cross-origin access.
- Sources: [cmd/classpad-server/main.go:48-48](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L48), [docs/go-port/README.md:55-56](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L55-L56)

### DNS-rebinding guard
An incoming request security middleware that inspects the HTTP `Host` header against allowed loopback addresses and port bindings, rejecting external or malicious domain resolutions with a `403 BAD_HOST` error.
- Sources: [internal/server/server_test.go:171-173](https://github.com/reeper316099/Classpad/blob/main/internal/server/server_test.go#L171-L173)

### app lock / 423 LOCKED
A security subsystem that enforces optional AES-256-GCM encryption at rest utilizing `scrypt` key derivation, returning an HTTP `423 LOCKED` status code for collection endpoints until a valid passphrase is provided.
- Sources: [internal/server/server_test.go:184-194](https://github.com/reeper316099/Classpad/blob/main/internal/server/server_test.go#L184-L194)

### CLASSPAD_SELFTEST
An environment flag that starts the real desktop application hidden in automated CI pipelines to perform end-to-end checks across the bridge, in-process API, and event bus.
- Sources: [docs/go-port/README.md:61-62](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L61-L62)

### CLASSPAD_TEST_CLOCK
An environment variable taking an RFC 3339 timestamp that pins the backend server's clock to a deterministic starting point for parity harness validations.
- Sources: [cmd/classpad-server/main.go:39-47](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L39-L47), [scripts/api-parity.mjs:38-38](https://github.com/reeper316099/Classpad/blob/main/scripts/api-parity.mjs#L38)

### API parity / golden
A testing methodology where scripted sessions are executed against the Go server and compared against a compressed golden response record (`api-golden.json.gz`) to guarantee response-for-response behavioral identity with the reference server.
- Sources: [scripts/api-parity.mjs:2-10](https://github.com/reeper316099/Classpad/blob/main/scripts/api-parity.mjs#L2-L10), [internal/server/testdata/api-golden.json.gz:1-1](https://github.com/reeper316099/Classpad/blob/main/internal/server/testdata/api-golden.json.gz#L1)

---
### Diagram: Natural Language Space to Code Entity Space (Security Subsystems)

```mermaid
graph TD
    subgraph NaturalLanguage["Natural Language Space"]
        PLT["Per-Launch Token"]
        DBG["DNS-Rebinding Guard"]
        AL["App Lock / 423"]
        TC["Test Clock"]
        GC["Golden Parity"]
    end

    subgraph CodeEntity["Code Entity Space"]
        MAIN["cmd/classpad-server/main.go"]
        SERVER["internal/server/server.go"]
        TEST["internal/server/server_test.go"]
        PARITY["scripts/api-parity.mjs"]
    end

    PLT --> MAIN
    DBG --> TEST
    AL --> TEST
    TC --> MAIN
    GC --> PARITY
```
Sources: [cmd/classpad-server/main.go:39-48](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L39-L48), [internal/server/server_test.go:171-194](https://github.com/reeper316099/Classpad/blob/main/internal/server/server_test.go#L171-L194), [scripts/api-parity.mjs:2-38](https://github.com/reeper316099/Classpad/blob/main/scripts/api-parity.mjs#L2-L38)

---

## 3. Academic & Grading Engine

### ULID
Universally Unique Lexicographically Sortable Identifier (`NewID()`), combining 48 bits of millisecond timestamp with 80 random bits encoded in Crockford base32 to maintain creation order in lists.
- Sources: [internal/server/core.go:33-68](https://github.com/reeper316099/Classpad/blob/main/internal/server/core.go#L33-L68), [packages/shared/src/ids.ts:1-6](https://github.com/reeper316099/Classpad/blob/main/packages/shared/src/ids.ts#L1-L6)

### Bus
An in-memory event publishing system (`Bus`) that broadcasts metadata activity events (never note contents) to listeners and maintains a circular ring buffer of recent events.
- Sources: [internal/server/core.go:121-175](https://github.com/reeper316099/Classpad/blob/main/internal/server/core.go#L121-L175)

### grading scheme modes
Configurable computational strategies supported by the exact-decimal engine ([internal/grades](https://github.com/reeper316099/Classpad/blob/main/internal/grades)), including `assignment_weights`, `category_weights`, and raw points formulas.
- Sources: [README.md:16-16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16), [docs/go-port/README.md:21-25](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L21-L25)

### what-if
A speculative grade simulation feature allowing users to input hypothetical scores for uncompleted assignments without persisting changes to underlying storage files.
- Sources: [README.md:16-16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16)

### needed-score solver
An algorithmic solver that computes the exact grade percentage or letter score required on remaining assignments to achieve a user-defined target grade.
- Sources: [README.md:16-16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16)

### sensitivity
An analytical breakdown metric measuring how heavily a specific assignment or category impacts the final course grade if its score shifts.
- Sources: [README.md:16-16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16)

### honors level
A modifier applied to course weighting schemes or GPA scale computations to account for advanced academic difficulty.
- Sources: [docs/ARCHITECTURE.md:58-60](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L58-L60)

- Sources: [README.md:16-16](https://github.com/reeper316099/Classpad/blob/main/README.md#L16), [internal/server/core.go:33-175](https://github.com/reeper316099/Classpad/blob/main/internal/server/core.go#L33-L175), [docs/go-port/README.md:21-25](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L21-L25)

---

## 4. Notes, Editor & Planner

### editor.wasm
The core document model and command transaction engine ported from AppFlowy Editor into Go, compiled to WebAssembly, and loaded by the React frontend block editor.
- Sources: [docs/go-port/README.md:14-20](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L14-L20), [docs/ARCHITECTURE.md:32-32](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L32)

### block model
A hierarchical document structure where notes consist of typed blocks (paragraphs, headers, toggles, tables) supporting commands, selections, and Markdown serialization.
- Sources: [docs/go-port/README.md:19-20](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L19-L20), [docs/ARCHITECTURE.md:32-32](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L32)

### slash menu
An interactive command palette triggered by typing `/` within the editor, presenting block creation options such as headings, lists, code blocks, and math equations.
- Sources: [README.md:17-17](https://github.com/reeper316099/Classpad/blob/main/README.md#L17)

### SRS / cloze
Spaced repetition system (SM-2 style algorithm) and cloze deletion parsing that dynamically generates flashcard review items from markdown notes.
- Sources: [README.md:18-20](https://github.com/reeper316099/Classpad/blob/main/README.md#L18-L20), [docs/ARCHITECTURE.md:27-27](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L27)

- Sources: [README.md:17-20](https://github.com/reeper316099/Classpad/blob/main/README.md#L17-L20), [docs/go-port/README.md:14-20](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L14-L20), [docs/ARCHITECTURE.md:27-32](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L27-L32)

---

## 5. Import, Sync & Quality Control

### cascade
The relational deletion behavior where removing a parent entity (such as a `Semester` or `Class`) automatically deletes or unlinks dependent child records after taking an automatic backup.
- Sources: [docs/ARCHITECTURE.md:40-41](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L40-L41)

### importRef
A manifest identifier associated with staged import preview items, enabling transaction rollbacks and complete undos of batch data imports.
- Sources: [docs/ARCHITECTURE.md:47-48](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L47-L48)

### synthetic fixtures
Generated fake data sets stored under [fixtures/synthetic](https://github.com/reeper316099/Classpad/blob/main/fixtures/synthetic) used by automated test suites and benchmark scripts to validate system behavior under realistic load without exposing private user data.
- Sources: [README.md:58-61](https://github.com/reeper316099/Classpad/blob/main/README.md#L58-L61)

- Sources: [README.md:58-61](https://github.com/reeper316099/Classpad/blob/main/README.md#L58-L61), [docs/ARCHITECTURE.md:40-48](https://github.com/reeper316099/Classpad/blob/main/docs/ARCHITECTURE.md#L40-L48)
