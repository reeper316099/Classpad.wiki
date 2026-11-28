# Backend Server (internal/server)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [cmd/classpad-server/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go)
- [docs/go-port/README.md](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md)
- [internal/server/files.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/files.go)
- [internal/server/http.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go)
- [internal/server/routes.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/routes.go)
- [internal/server/testdata/api-golden.json.gz](https://github.com/reeper316099/Classpad/blob/main/internal/server/testdata/api-golden.json.gz)
- [packages/grades/FROZEN.md](https://github.com/reeper316099/Classpad/blob/main/packages/grades/FROZEN.md)

</details>



The backend server ([internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server)) and standalone command ([cmd/classpad-server](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server)) provide a local Go HTTP API that powers Classpad [cmd/classpad-server/main.go:1-10](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L1-L10), [docs/go-port/README.md:42-44](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L42-L44). Running entirely on `127.0.0.1`, it coordinates client requests, manages data validation via JSON/schema packages ([internal/jsv](https://github.com/reeper316099/Classpad/blob/main/internal/jsv), [internal/schema](https://github.com/reeper316099/Classpad/blob/main/internal/schema)), executes domain-specific business logic, and interfaces directly with the persistence layer ([internal/jsonstore](https://github.com/reeper316099/Classpad/blob/main/internal/jsonstore)). It can run embedded in-process within the Wails desktop shell or as a standalone server process [docs/go-port/README.md:54-55](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L54-L55).

For details on individual child topics, see the sections below:
- [App Startup, Routing & Security](3.1-App-Startup-Routing-and-Security)
- [Domain Services](3.2-Domain-Services)
- [App Lock & Encryption](3.3-App-Lock-and-Encryption)
- [Search & Frontmatter Indexing](3.4-Search-and-Frontmatter-Indexing)

---

## 3.1 App Startup, Routing & Security

The server bootstrap sequence centers around [cmd/classpad-server/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go) and `server.NewApp` / `server.Start` in [internal/server/http.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go) [cmd/classpad-server/main.go:25-51](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L25-L51), [internal/server/http.go:100-127](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L100-L127). Flags and environment variables like `CLASSPAD_TOKEN` and `CLASSPAD_TEST_CLOCK` configure token authentication and deterministic time handling [cmd/classpad-server/main.go:8-48](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L8-L48). Routes are mapped under the `/api/v1` prefix in `routes.go`, utilizing custom routing and JSON parsing [internal/server/http.go:26-27](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L26-L27), [internal/server/routes.go:1-50](https://github.com/reeper316099/Classpad/blob/main/internal/server/routes.go#L1-L50).

Security measures include bearer token verification, Host/DNS-rebinding guards, and `openWhenLocked` exclusions for status and unlock routes [internal/server/http.go:33](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L33), [internal/server/http.go:47-49](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L47-L49). The server also provides SSE events streams, static file serving, and attachment/template management [internal/server/http.go:41-43](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L41-L43), [internal/server/http.go:118-120](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L118-L120), [internal/server/http.go:319-350](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L319-L350).

```mermaid
graph TD
  Client["Client Request"] --> App["server.App [internal/server/http.go:77]"]
  App --> Guard{"Host / DNS-Rebinding Guard [internal/server/http.go:47-49]"}
  Guard -->|Invalid| Err403["Throw HTTP 403"]
  Guard -->|Valid| Auth{"Bearer Token Check"}
  Auth -->|Unauthorized| Err401["Throw HTTP 401"]
  Auth -->|Authorized| Router["match() Route Table [internal/server/http.go:146]"]
  Router --> Endpoint["handlerFunc [internal/server/http.go:67]"]
```
*Sources: [cmd/classpad-server/main.go](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go), [cmd/classpad-server/main.go:25-51](https://github.com/reeper316099/Classpad/blob/main/cmd/classpad-server/main.go#L25-L51), [internal/server/http.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go), [internal/server/http.go:33-146](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L33-L146)*

For details, see [App Startup, Routing & Security](3.1-App-Startup-Routing-and-Security).

---

## 3.2 Domain Services

Classpad's server architecture delegates business workflows to dedicated domain service modules in Go. Repositories and cascades (`context.go`, `repo.go`) manage entity loading, while notes and wikilinks (`notes.go`, `wikilinks.go`) handle markdown parsing and backlinks. 

Additional domain services include scheduling and planner subsystems (`planner.go`), Spaced Repetition Systems (`srs.go`), grade computation integrations ([internal/grades](https://github.com/reeper316099/Classpad/blob/main/internal/grades)), file attachments and note templates (`files.go`), importers/exporters (`import.go`, `export.go`), folder synchronization (`sync.go`), and demo seed data (`demo.go`) [internal/server/files.go:26-191](https://github.com/reeper316099/Classpad/blob/main/internal/server/files.go#L26-L191), [docs/go-port/README.md:33-41](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L33-L41).

```mermaid
graph TD
  Context["NewContext [internal/server/http.go:113]"] --> Repo["Repo [internal/server/files.go:155]"]
  Repo --> Templates["Templates [internal/server/files.go:39]"]
  Repo --> Attachments["Attachments [internal/server/files.go:153]"]
  Repo --> Planner["planner.go"]
  Repo --> SRS["srs.go"]
```
*Sources: [internal/server/http.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go), [internal/server/http.go:113-125](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L113-L125), [internal/server/files.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/files.go), [internal/server/files.go:39-191](https://github.com/reeper316099/Classpad/blob/main/internal/server/files.go#L39-L191)*

For details, see [Domain Services](3.2-Domain-Services).

---

## 3.3 App Lock & Encryption

To protect sensitive student data, [internal/server](https://github.com/reeper316099/Classpad/blob/main/internal/server) incorporates an application lock and encryption layer managed by `LockService` in `lock.go` [internal/server/http.go:80](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L80), [internal/server/http.go:117](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L117). Data at rest within encrypted collections is secured using AES-256-GCM combined with `scrypt` key derivation (`jsonstore/crypto.go`) [docs/go-port/README.md:27](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L27).

During a locked state, collection reads return `423 LOCKED` HTTP responses, while routes defined in `openWhenLocked` (such as `/api/v1/health`, `/api/v1/lock/status`, and `/api/v1/lock/unlock`) remain accessible to allow passphrase verification [internal/server/http.go:33](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L33).

```mermaid
graph TD
  Req["Incoming Request [internal/server/http.go:54]"] --> Check{"Path in openWhenLocked? [internal/server/http.go:33]"}
  Check -->|Yes| Allow["Process Request"]
  Check -->|No| LockCheck{"Is App Locked? [internal/server/http.go:80]"}
  LockCheck -->|Yes| Block["Return 423 LOCKED"]
  LockCheck -->|No| Decrypt["Decrypt via AES-256-GCM & scrypt"]
```
*Sources: [internal/server/http.go](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go), [internal/server/http.go:33](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L33), [internal/server/http.go:80](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L80), [internal/server/http.go:117](https://github.com/reeper316099/Classpad/blob/main/internal/server/http.go#L117), [docs/go-port/README.md](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md), [docs/go-port/README.md:27](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L27)*

For details, see [App Lock & Encryption](3.3-App-Lock-and-Encryption).

---

## 3.4 Search & Frontmatter Indexing

Search and document parsing are handled by [internal/search](https://github.com/reeper316099/Classpad/blob/main/internal/search) (minisearch scoring and indexing) and [internal/frontmatter](https://github.com/reeper316099/Classpad/blob/main/internal/frontmatter) [docs/go-port/README.md:36](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L36). Parity tests and parity scripts ([scripts/search-parity.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/search-parity.mjs), `frontmatter-parity.mjs`) verify exact compatibility with reference implementations [docs/go-port/README.md:31-37](https://github.com/reeper316099/Classpad/blob/main/docs/go-port/README.md#L31-L37). The `/api/v1/search` endpoint coordinates full-text and frontmatter queries across notes and collections.

For details, see [Search & Frontmatter Indexing](3.4-Search-and-Frontmatter-Indexing).

---
