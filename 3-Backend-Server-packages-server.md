# Backend Server (packages/server)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [package.json](https://github.com/reeper316099/Classpad/blob/main/package.json)
- [packages/server/src/api.test.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/api.test.ts)
- [packages/server/src/app.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/app.ts)

</details>



The backend server (`packages/server`) is a local Fastify API service that powers Classpad. Operating entirely on localhost, it coordinates client requests, manages data validation via Zod schemas [packages/server/src/app.ts:26], executes domain-specific business logic (such as scheduling, grading integrations, and note processing), and interfaces directly with the persistence layer (`packages/jsonstore`). It can run embedded within the Electron main process or as a standalone development server.

For details on individual child topics, see the sections below:
- [App Factory, Routing & Security](3.1-App-Factory-Routing-and-Security)
- [Domain Services](3.2-Domain-Services)
- [App Lock & Encryption](3.3-App-Lock-and-Encryption)

---

## 3.1 App Factory, Routing & Security

The server bootstrap sequence centers around `createApp` inside `packages/server/src/app.ts`, which initializes the Fastify instance `FastifyInstance`, configures server options, and wires up global security and request hooks [packages/server/src/app.ts:128-152]. Routes are mapped under the `/api/v1` prefix [packages/server/src/app.ts:154] utilizing generic CRUD factory patterns for collections like semesters, classes, and assignments [packages/server/src/api.test.ts:64-137]. 

Security measures include a bearer token authentication check, a robust DNS-rebinding guard verifying incoming `Host` headers against loopback and allowed hostnames [packages/server/src/app.ts:159-171], and strict Content Security Policies (CSP) for static assets [packages/server/src/app.ts:44]. The server also exposes a Server-Sent Events (SSE) endpoint at `/events` for live updates and conditionally handles static file serving when a built web UI directory is provided [packages/server/src/app.ts:173-178]. Error handling normalizes exceptions across `ApiError`, `ZodError`, and `StoreError` into consistent HTTP error payloads.

```mermaid
graph TD
  Client["Client Request"] --> Hook["onRequest Hook [packages/server/src/app.ts:156]"]
  Hook --> Guard{"DNS Rebinding & Host Check [packages/server/src/app.ts:159-171]"}
  Guard -->|Invalid| Err403["Throw ApiError 403 [packages/server/src/app.ts:171]"]
  Guard -->|Valid| Auth{"Bearer Token Check [packages/server/src/api.test.ts:38-46]"}
  Auth -->|Unauthorized| Err401["Throw ApiError 401"]
  Auth -->|Authorized| Router["Fastify Router [/api/v1] [packages/server/src/app.ts:154]"]
  Router --> Endpoint["CRUD / Domain Handlers"]
```
*Sources: `packages/server/src/app.ts` [packages/server/src/app.ts:128-178], `packages/server/src/api.test.ts` [packages/server/src/api.test.ts:38-62]*

For details, see [App Factory, Routing & Security](3.1-App-Factory-Routing-and-Security).

---

## 3.2 Domain Services

Classpad's server architecture delegates heavy business workflows to dedicated domain service modules. The repository and collection abstractions (`context.ts`, `repo.ts`, `collection.ts`) manage entity loading, indexing, and cascade operations [packages/server/src/app.ts:49-52]. Notes and note tools (`notes.ts`, `noteTools.ts`) handle markdown parsing, wiki link resolution, and automatic backlink tracking [packages/server/src/app.ts:45]. 

Additional domain engines include search indexing, a planner subsystem (`planner.ts`) computing agendas, deadlines, and timetables [packages/server/src/app.ts:43], Spaced Repetition Systems (SRS) for flashcards, grade computation integrations, template rendering (`templates.ts`) [packages/server/src/app.ts:46], file attachment handlers (`attachments.ts`) [packages/server/src/app.ts:29], demo data providers (`demo.ts`) [packages/server/src/app.ts:39], and an internal event bus for pub/sub notifications across modules.

```mermaid
graph TD
  Context["createContext [packages/server/src/app.ts:50]"] --> Repo["Repo / Collection [packages/server/src/app.ts:49]"]
  Repo --> Planner["planner.ts [packages/server/src/app.ts:43]"]
  Repo --> Notes["noteTools.ts [packages/server/src/app.ts:45]"]
  Repo --> Templates["TemplateService [packages/server/src/app.ts:46]"]
  Repo --> Attachments["AttachmentService [packages/server/src/app.ts:29]"]
```
*Sources: `packages/server/src/app.ts` [packages/server/src/app.ts:29-52]*

For details, see [Domain Services](3.2-Domain-Services).

---

## 3.3 App Lock & Encryption

To protect sensitive student data, `packages/server` incorporates an application lock and encryption layer managed by `LockService` in `lock.ts` [packages/server/src/app.ts:42,136]. Data at rest within encrypted collections is secured using AES-256-GCM combined with `scrypt` key derivation. 

During a locked state, collection reads are deferred until the user provides the correct passphrase. A specific set of administrative and status endpoints—explicitly defined in `OPEN_WHEN_LOCKED` (such as `/api/v1/health`, `/api/v1/lock/status`, and `/api/v1/lock/unlock`)—remain accessible to allow authentication verification and unlocking procedures [packages/server/src/app.ts:76].

```mermaid
graph TD
  Req["Incoming Request [packages/server/src/app.ts:76]"] --> Check{"Is Path in OPEN_WHEN_LOCKED?"}
  Check -->|Yes| Allow["Process Request"]
  Check -->|No| LockCheck{"Is App Locked? [packages/server/src/app.ts:136]"}
  LockCheck -->|Yes| Block["Reject with Locked Error"]
  LockCheck -->|No| AllowDecrypted["Decrypt & Process via AES-256-GCM"]
```
*Sources: `packages/server/src/app.ts` [packages/server/src/app.ts:42,76,136]*

For details, see [App Lock & Encryption](3.3-App-Lock-and-Encryption).
