# Quality, Testing & CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/Classpad/blob/main/.gitattributes)
- [.github/workflows/ci.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/reeper316099/Classpad/blob/main/.github/workflows/release.yml)
- [packages/server/src/perf.perf.test.ts](https://github.com/reeper316099/Classpad/blob/main/packages/server/src/perf.perf.test.ts)

</details>



## Purpose and Scope
This page provides an overview of the testing strategy, performance validation frameworks, continuous integration pipelines, and release automation for the Classpad workspace. Classpad employs a multi-layered testing pyramid spanning unit tests, integration tests, end-to-end Electron simulations, performance regression guards, and cross-platform CI workflows. 

For deep technical details on individual test implementations, consult the child pages:
- [Unit & Integration Tests](9.1-Unit-and-Integration-Tests)
- [End-to-End Tests (Playwright + Electron)](9.2-End-to-End-Tests-Playwright-Electron)
- [Performance Budgets, CI Pipelines & Scripts](9.3-Performance-Budgets-CI-Pipelines-and-Scripts)

---

## Testing Strategy Overview
The quality assurance architecture is divided into distinct execution tiers, ensuring fast feedback during local development and robust validation across operating system targets in automated runners. 

```mermaid
graph TD
    subgraph "Testing & CI Architecture"
        A["Unit & Integration" \n "packages/server/src/*" \n "packages/jsonstore/*"] --> B["Performance Budgets" \n "perf.perf.test.ts"]
        B --> C["End-to-End Tests" \n "Playwright + Electron"]
        C --> D["CI Workflows" \n "ci.yml & release.yml"]
    end
```
*Diagram: High-level testing flow mapping logical tiers to verification modules.*

**Sources:**
- `packages/server/src/perf.perf.test.ts:1-110`
- `.github/workflows/ci.yml:1-60`

---

## Unit & Integration Tests
Unit and integration tests validate foundational primitives, Zod validation schemas [1.2], state stores, API request routes, and disk persistence invariants. Tests execute via `vitest` across all monorepo packages.

For detailed configurations, Fastify injection testing patterns, and store isolation strategies, see [Unit & Integration Tests (#9.1)](https://github.com/reeper316099/Classpad/blob/main/../9.1).

**Sources:**
- `packages/server/src/perf.perf.test.ts:4-23`

---

## End-to-End Tests (Playwright + Electron)
End-to-end verification uses Playwright coupled with an instrumented Electron launch harness. Tests operate against an isolated data directory (`CLASSPAD_DATA_DIR`) to verify security controls, window management, markdown note workflows, grade computation interfaces, and synthetic fixture states.

For information on launcher setup, synthetic fixtures, and test specifications, see [End-to-End Tests (Playwright + Electron) (#9.2)](https://github.com/reeper316099/Classpad/blob/main/../9.2).

**Sources:**
- `.github/workflows/ci.yml:33-60`

---

## Performance Budgets, CI Pipelines & Scripts
Classpad enforces strict performance budgets against realistic stress datasets (10,000 notes and 5,000 assignments) to prevent regression in startup time, full-text search speed, and grade re-computation latency [packages/server/src/perf.perf.test.ts:7-11].

### Performance Regression Suites
Performance thresholds are measured against stress conditions and adjusted via a `SLACK` environmental multiplier to account for runner variations in CI environments [packages/server/src/perf.perf.test.ts:8-10]:

```mermaid
graph TD
    subgraph "Performance Evaluation Space"
        P1["createApp" \n "packages/server/src/app.js"] --> P2["Startup Budget < 3000ms * SLACK" \n "perf.perf.test.ts:91-93"]
        P1 --> P3["Search Index < 50ms * SLACK" \n "perf.perf.test.ts:94-101"]
        P1 --> P4["Grade Recomputation < 250ms * SLACK" \n "perf.perf.test.ts:102-108"]
    end
```
*Diagram: Mapping performance criteria to validation functions in `perf.perf.test.ts`.*

**Sources:**
- `packages/server/src/perf.perf.test.ts:1-110`

### CI and Release Workflows
Automated validation runs on GitHub Actions across Linux (`ubuntu-latest`), macOS (`macos-latest`), and Windows (`windows-latest`) [`.github/workflows/ci.yml:16-18`]. The standard pull request pipeline performs dependency installation, guard checks, linting, typechecking, unit tests, and performance suites [`.github/workflows/ci.yml:23-28`]. 

Release pipelines build unsigned installers (`.dmg`, `.exe`, `.AppImage`, `.deb`, `.rpm`) upon tag pushes matching `v*` [`.github/workflows/release.yml:6-7`, `38-51`].

```mermaid
graph TD
    subgraph "CI & Release Pipelines"
        C1["ci.yml" \n "Matrix: ubuntu, macos, windows"] --> C2["npm run guard -- --all"]
        C2 --> C3["npm test & npm run test:perf"]
        C3 --> C4["e2e Job (Playwright)" \n "ci.yml:33-60"]
        R1["release.yml" \n "Trigger: tag v*"] --> R2["desktop:dist" \n "release.yml:39"]
        R2 --> R3["Upload Artifacts" \n "release.yml:42-51"]
    end
```
*Diagram: CI and Release workflow topology linking GitHub Action runners to build tasks.*

**Sources:**
- `.github/workflows/ci.yml:1-60`
- `.github/workflows/release.yml:1-77`

### Git Attributes & Line Endings
To ensure consistent linting and test execution behavior across diverse host operating systems, repository text normalization is enforced via `.gitattributes` [`.gitattributes:1-2`]:

```
* text=auto eol=lf
```
**Sources:**
- `.gitattributes:1-9`

For comprehensive details on performance scripts, build parameters, and release tooling, see [Performance Budgets, CI Pipelines & Scripts (#9.3)](https://github.com/reeper316099/Classpad/blob/main/../9.3).
