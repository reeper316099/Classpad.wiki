# Grades Engine (internal/grades)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/grades/bench_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/bench_test.go)
- [internal/grades/decimal.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/decimal.go)
- [internal/grades/gpa.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/gpa.go)
- [internal/grades/grade.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grade.go)
- [internal/grades/grades_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grades_test.go)
- [packages/grades/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts)

</details>



## Purpose and Scope

The [internal/grades](https://github.com/reeper316099/Classpad/blob/main/internal/grades) package (with its frozen TypeScript reference preserved in [packages/grades](https://github.com/reeper316099/Classpad/blob/main/packages/grades)) provides an exact-decimal computation engine for academic grading, GPA calculations, what-if scenario forecasting, and grade solvers within Classpad [packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10). Avoidance of floating-point arithmetic errors is achieved through precise decimal handling in Go, ensuring robust aggregation across assignment weights, category weights, total points schemes, drop-lowest rules, late penalties, curves, and credit-weighted cumulative GPAs.

For detailed information, refer to the child pages:
- [Grade Computation & Schemes](5.1-Grade-Computation-and-Schemes)
- [What-If, Solver & GPA](5.2-What-If-Solver-and-GPA)
- [Grades Testing, Benchmarks & Parity](5.3-Grades-Testing-Benchmarks-and-Parity)

---

## Architecture Overview

The grades engine exposes core primitives through its Go module structure, mirroring the architecture of the original TypeScript reference implementations while providing high-performance execution for the Go backend and desktop shell.

```mermaid
graph TD
    A["GradesEnginePackage"] --> B["decimal.go"]
    A --> C["grade.go"]
    A --> D["gpa.go"]
    A --> E["grades_test.go"]
    A --> F["bench_test.go"]

    style A fill:none,stroke:#000,stroke-width:2px
    style B fill:none,stroke:#000,stroke-width:1px
    style C fill:none,stroke:#000,stroke-width:1px
    style D fill:none,stroke:#000,stroke-width:1px
    style E fill:none,stroke:#000,stroke-width:1px
    style F fill:none,stroke:#000,stroke-width:1px
```

*Sources: [packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10), [internal/grades/decimal.go:1-13](https://github.com/reeper316099/Classpad/blob/main/internal/grades/decimal.go#L1-L13), [internal/grades/grade.go:27-39](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grade.go#L27-L39), [internal/grades/gpa.go:80-81](https://github.com/reeper316099/Classpad/blob/main/internal/grades/gpa.go#L80-L81), [internal/grades/grades_test.go:1-8](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grades_test.go#L1-L8), [internal/grades/bench_test.go:1-11](https://github.com/reeper316099/Classpad/blob/main/internal/grades/bench_test.go#L1-L11)*

---

## Core Components & Child Pages

### 1. Grade Computation & Schemes
Handles exact decimal arithmetic representations ([internal/grades/decimal.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/decimal.go)), data preparation steps, and the main grading pipeline ([internal/grades/grade.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grade.go)). Supports multiple grading schemes including assignment-level weights, category-level weights, and total points, alongside auxiliary rules like drop-lowest policies, late penalties, curves, letter grading, and rounding presets.
- For details, see [Grade Computation & Schemes](5.1-Grade-Computation-and-Schemes).

### 2. What-If, Solver & GPA
Enables grade projections via override states, automated score discovery for target outcomes, score sensitivity analysis, and credit-weighted GPA accumulation and long-term planning ([internal/grades/gpa.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/gpa.go)).
- For details, see [What-If, Solver & GPA](5.2-What-If-Solver-and-GPA).

### 3. Grades Testing, Benchmarks & Parity
Validates computation precision through comprehensive test files ([internal/grades/grades_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grades_test.go)) and benchmark suites ([internal/grades/bench_test.go](https://github.com/reeper316099/Classpad/blob/main/internal/grades/bench_test.go)) backed by golden fixtures and formal specification guarantees detailed in [docs/GRADING.md](https://github.com/reeper316099/Classpad/blob/main/docs/GRADING.md).
- For details, see [Grades Testing, Benchmarks & Parity](5.3-Grades-Testing-Benchmarks-and-Parity).

---

## Component Relationship Diagram

The following diagram bridges the natural language space to code entity space, illustrating how public entrypoints interact with exact decimal arithmetic, algorithmic pipelines, and GPA computations in the Go codebase.

```mermaid
graph LR
    Input["Raw Assignments & Categories"] --> Prep["Preparation Pipeline"]
    Prep --> Engine["internal/grades/grade.go:ComputeGrade"]
    Engine --> Dec["internal/grades/decimal.go:Dec"]
    Engine --> Out["Final Grade & Breakdown"]
    
    WhatIf["What-If Overrides"] --> Engine
    Solver["Needed-Score Solver"] --> Engine
    GPA["internal/grades/gpa.go:ComputeGpa"] --> Out

    style Input fill:none,stroke:#000,stroke-width:1px
    style Prep fill:none,stroke:#000,stroke-width:1px
    style Engine fill:none,stroke:#000,stroke-width:2px
    style WhatIf fill:none,stroke:#000,stroke-width:1px
    style Solver fill:none,stroke:#000,stroke-width:1px
    style GPA fill:none,stroke:#000,stroke-width:1px
    style Dec fill:none,stroke:#000,stroke-width:1px
    style Out fill:none,stroke:#000,stroke-width:1px
```

*Sources: [internal/grades/decimal.go:1-29](https://github.com/reeper316099/Classpad/blob/main/internal/grades/decimal.go#L1-L29), [internal/grades/grade.go:27-45](https://github.com/reeper316099/Classpad/blob/main/internal/grades/grade.go#L27-L45), [internal/grades/gpa.go:80-81](https://github.com/reeper316099/Classpad/blob/main/internal/grades/gpa.go#L80-L81) *

---
