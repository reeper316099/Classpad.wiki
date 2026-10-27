# Grades Engine (packages/grades)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/grades/src/index.ts](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts)

</details>



## Purpose and Scope

The `packages/grades` module provides an exact-decimal computation engine for academic grading, GPA calculations, what-if scenario forecasting, and grade solvers within Classpad [packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10). Avoidance of floating-point arithmetic errors is achieved through precise decimal handling, ensuring robust aggregation across assignment weights, category weights, total points schemes, drop-lowest rules, late penalties, curves, and credit-weighted cumulative GPAs.

For detailed information, refer to the child pages:
- [Grade Computation & Schemes](5.1-Grade-Computation-and-Schemes)
- [What-If, Solver & GPA](5.2-What-If-Solver-and-GPA)
- [Grades Testing & Property Suites](5.3-Grades-Testing-and-Property-Suites)

---

## Architecture Overview

The grades engine exposes core primitives through `packages/grades/src/index.ts`. The subsystem is organized into distinct functional units responsible for arithmetic representation, pipeline transformations, interactive features like solver and what-if scenarios, and cumulative metrics.

```mermaid
graph TD
    A["index.ts"] --> B["decimal.ts"]
    A --> C["types.ts"]
    A --> D["letters.ts"]
    A --> E["rounding.ts"]
    A --> F["grade.ts"]
    A --> G["whatif.ts"]
    A --> H["solver.ts"]
    A --> I["gpa.ts"]
    A --> J["presets.ts"]

    style A fill:none,stroke:#000,stroke-width:2px
    style F fill:none,stroke:#000,stroke-width:1px
    style G fill:none,stroke:#000,stroke-width:1px
    style H fill:none,stroke:#000,stroke-width:1px
    style I fill:none,stroke:#000,stroke-width:1px
```

*Sources: [packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10)*

---

## Core Components & Child Pages

### 1. Grade Computation & Schemes
Handles exact decimal arithmetic representations, preparation steps (`prepare.ts`), and the main grading pipeline (`grade.ts`). Supports multiple grading schemes including assignment-level weights, category-level weights, and total points, alongside auxiliary rules like drop-lowest policies, late penalties, curves, letter grading, and rounding presets.
- For details, see [Grade Computation & Schemes](5.1-Grade-Computation-and-Schemes).

### 2. What-If, Solver & GPA
Enables grade projections via override states (`whatif.ts`), automated score discovery for target outcomes (`solver.ts`), score sensitivity analysis, and credit-weighted GPA accumulation and long-term planning (`gpa.ts`).
- For details, see [What-If, Solver & GPA](5.2-What-If-Solver-and-GPA).

### 3. Grades Testing & Property Suites
Validates computation precision through comprehensive test files (`examples.test.ts`, `edge.test.ts`, `properties.test.ts`) backed by formal specification guarantees detailed in `docs/GRADING.md`.
- For details, see [Grades Testing & Property Suites](5.3-Grades-Testing-and-Property-Suites).

---

## Component Relationship Diagram

The following diagram illustrates how the public entrypoints interact with data preparation, algorithmic solvers, and GPA computations.

```mermaid
graph LR
    Input["Raw Assignments & Categories"] --> Prep["prepare.ts Pipeline"]
    Prep --> Engine["grade.ts Core Engine"]
    Engine --> Dec["decimal.ts Exact Math"]
    Engine --> Let["letters.ts & rounding.ts"]
    Engine --> Out["Final Grade & Breakdown"]
    
    WhatIf["whatif.ts Overrides"] --> Engine
    Solver["solver.ts Needed Score"] --> Engine
    GPA["gpa.ts Credit Weighting"] --> Out

    style Input fill:none,stroke:#000,stroke-width:1px
    style Prep fill:none,stroke:#000,stroke-width:1px
    style Engine fill:none,stroke:#000,stroke-width:2px
    style WhatIf fill:none,stroke:#000,stroke-width:1px
    style Solver fill:none,stroke:#000,stroke-width:1px
    style GPA fill:none,stroke:#000,stroke-width:1px
```

*Sources: [packages/grades/src/index.ts:1-10](https://github.com/reeper316099/Classpad/blob/main/packages/grades/src/index.ts#L1-L10)*
