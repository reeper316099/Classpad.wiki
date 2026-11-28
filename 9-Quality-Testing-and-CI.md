# Quality, Testing & CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml)
- [CONTRIBUTING.md](https://github.com/reeper316099/Classpad/blob/main/CONTRIBUTING.md)
- [package.json](https://github.com/reeper316099/Classpad/blob/main/package.json)
- [scripts/build-desktop.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/build-desktop.mjs)
- [tsconfig.json](https://github.com/reeper316099/Classpad/blob/main/tsconfig.json)
- [vitest.config.ts](https://github.com/reeper316099/Classpad/blob/main/vitest.config.ts)

</details>



## Purpose and Scope
This page provides a high-level overview of the dual-stack testing strategy, parity validation harnesses, end-to-end automation, and continuous integration pipelines for Classpad. Classpad combines a robust Go backend (handling persistence, the grading engine, importers, note editor core, and server APIs) with a TypeScript/React frontend and node-based scripts. Quality assurance spans Go test suites, Vitest frontend suites, automated API parity harnesses against frozen reference recordings, Playwright end-to-end simulations, and cross-platform GitHub Actions runners.

For deep technical details, consult the child pages:
- [Go & TypeScript Unit Tests](9.1-Go-and-TypeScript-Unit-Tests)
- [Parity Harnesses (API, Schema, Search, JSONStore)](9.2-Parity-Harnesses-API-Schema-Search-JSONStore)
- [End-to-End Tests (Playwright)](9.3-End-to-End-Tests-Playwright)
- [Performance, CI Pipelines & Scripts](9.4-Performance-CI-Pipelines-and-Scripts)

---

## Dual-Stack Testing Architecture
Classpad's test strategy bridges Go and Node ecosystems. Core services, persistence, grading math, and importers are implemented in Go and verified via native `go test` suites [.github/workflows/ci.yml:34-36](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L34-L36). The web interface, shared schema definitions, and validation scripts run on Node.js using Vitest [vitest.config.ts:10-14](https://github.com/reeper316099/Classpad/blob/main/vitest.config.ts#L10-L14). Because the Go port replaces earlier TypeScript backend packages (`grades`, `jsonstore`, `importers`, `server`), those legacy packages are marked as `FROZEN` in the test runner configuration [vitest.config.ts:3-6](https://github.com/reeper316099/Classpad/blob/main/vitest.config.ts#L3-L6), serving as reference implementations checked via parity harnesses.

```mermaid
graph TD
    subgraph "Dual-Stack Testing Space"
        A["Go Core<br/>internal/* & cmd/*"] -->|"go test ./cmd/... ./internal/..."| B["Go Test Runners<br/>.github/workflows/ci.yml:34-36"]
        C["Node/TS Workspace<br/>apps/web & packages/*"] -->|"vitest"| D["Vitest Runner<br/>vitest.config.ts:10-21"]
        B --> E["Parity & E2E Suites<br/>api-parity.mjs & Playwright"]
        D --> E
    end
```
*Diagram: Dual-stack testing architecture dividing Go and Node test domains before convergence in parity and E2E suites.*

**Sources:**
- [.github/workflows/ci.yml:31-36](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L31-L36)
- [vitest.config.ts:1-22](https://github.com/reeper316099/Classpad/blob/main/vitest.config.ts#L1-L22)

---

## Go & TypeScript Unit Tests
Unit testing validates foundational components across both runtime stacks. Go packages are tested natively (`go test ./cmd/... ./internal/...`), covering storage invariants, parsing logic, and the grades engine [CONTRIBUTING.md:8](https://github.com/reeper316099/Classpad/blob/main/CONTRIBUTING.md#L8). Concurrently, Vitest runs unit and component tests for the frontend workspace while explicitly excluding frozen TypeScript backend packages (`grades`, `jsonstore`, `importers`, `server`) [vitest.config.ts:3-15](https://github.com/reeper316099/Classpad/blob/main/vitest.config.ts#L3-L15).

For detailed configuration of Go test suites, test flags, and Vitest workspace exclusions, see [Go & TypeScript Unit Tests](9.1-Go-and-TypeScript-Unit-Tests).

**Sources:**
- [package.json:18-19](https://github.com/reeper316099/Classpad/blob/main/package.json#L18-L19)
- [vitest.config.ts:3-15](https://github.com/reeper316099/Classpad/blob/main/vitest.config.ts#L3-L15)
- [.github/workflows/ci.yml:34-36](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L34-L36)

---

## Parity Harnesses (API, Schema, Search, JSONStore)
To ensure the Go port matches the functional behavior of the original TypeScript reference architecture, Classpad uses automated parity harnesses [CONTRIBUTING.md:11-14](https://github.com/reeper316099/Classpad/blob/main/CONTRIBUTING.md#L11-L14). Scripts like [scripts/api-parity.mjs](https://github.com/reeper316099/Classpad/blob/main/scripts/api-parity.mjs) test the built Go server against recorded golden JSON responses [CONTRIBUTING.md:11-14](https://github.com/reeper316099/Classpad/blob/main/CONTRIBUTING.md#L11-L14), [.github/workflows/ci.yml:44-48](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L44-L48). Determinism across runs is enforced using clock mocking variables such as `CLASSPAD_TEST_CLOCK` [CONTRIBUTING.md:11-14](https://github.com/reeper316099/Classpad/blob/main/CONTRIBUTING.md#L11-L14).

For details on golden recording normalization, schema parity, and updating golden fixtures, see [Parity Harnesses (API, Schema, Search, JSONStore)](9.2-Parity-Harnesses-API-Schema-Search-JSONStore).

**Sources:**
- [CONTRIBUTING.md:11-14](https://github.com/reeper316099/Classpad/blob/main/CONTRIBUTING.md#L11-L14)
- [.github/workflows/ci.yml:44-48](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L44-L48)

---

## End-to-End Tests (Playwright)
End-to-end testing verifies the integrated desktop application and web renderer using Playwright [package.json:28](https://github.com/reeper316099/Classpad/blob/main/package.json#L28), [.github/workflows/ci.yml:83-92](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L83-L92). Before running browser-based tests, the desktop application undergoes an automated self-test routine via an isolated data directory (`CLASSPAD_DATA_DIR`) and the `CLASSPAD_SELFTEST=1` environment flag [.github/workflows/ci.yml:74-80](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L74-L80). Playwright projects target Chromium (acting as WebView2 on Windows) and WebKit (on macOS/Linux) [.github/workflows/ci.yml:81-92](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L81-L92).

For information on launcher harness configuration, accessibility checks (`axe-core`), and test specifications, see [End-to-End Tests (Playwright)](9.3-End-to-End-Tests-Playwright).

**Sources:**
- [package.json:28](https://github.com/reeper316099/Classpad/blob/main/package.json#L28)
- [.github/workflows/ci.yml:54-100](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L54-L100)

---

## Performance, CI Pipelines & Scripts
Automated workflows on GitHub Actions ([.github/workflows/ci.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml)) enforce code health across Linux, macOS, and Windows matrix runners [.github/workflows/ci.yml:11-17](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L11-L17). The CI pipeline executes repository guard checks (`npm run guard -- --all`), linter checks, type checking, Go formatting and vetting, Go tests, WebAssembly compilation checks, API parity checks, and Vitest test suites [.github/workflows/ci.yml:25-52](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L25-L52). Release pipelines similarly build cross-platform desktop installers upon version tag pushes [package.json:27](https://github.com/reeper316099/Classpad/blob/main/package.json#L27).

```mermaid
graph TD
    subgraph "CI Pipeline Workflow Space"
        CI1["ci.yml Trigger<br/>Push / Pull Request"] --> CI2["Matrix OS Runners<br/>ubuntu, macos, windows"]
        CI2 --> CI3["Guards & Linters<br/>npm run guard -- --all"]
        CI3 --> CI4["Go Vet & Go Test<br/>go test ./cmd/... ./internal/..."]
        CI4 --> CI5["API Parity & Vitest<br/>api-parity.mjs & npm test"]
        CI5 --> CI6["E2E & Desktop Self-Test<br/>CLASSPAD_SELFTEST=1"]
    end
```
*Diagram: CI pipeline stages executing validation checks across OS matrix runners.*

**Sources:**
- [.github/workflows/ci.yml:1-100](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L1-L100)
- [package.json:14-30](https://github.com/reeper316099/Classpad/blob/main/package.json#L14-L30)

For deep technical details on benchmark scripts, CI configuration matrix parameters, and synthetic fixture policies, see [Performance, CI Pipelines & Scripts](9.4-Performance-CI-Pipelines-and-Scripts).

**Sources:**
- [.github/workflows/ci.yml:1-100](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml#L1-L100)

---
