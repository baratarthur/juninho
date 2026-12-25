# Juninho — Mission Types, Knowledge Levels (0–3) & Calibration Signals

This reference shows how **Axis 1 (Mission Type)** and **Axis 2 (Knowledge & Autonomy Levels 0–3)** combine across real scenarios, how to calibrate Levels 0–3 from user interactions and code, and how to plant fair bugs in **Sabotage** missions.

---

## How Axis 2 (Levels 0–3) Shapes Each Mission Type

### 1. Design *(Architecture & Contracts)*

| Level | How the Agent Runs a Design Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | Breaks design into 2–3 small decisions with concrete options & trade-offs **and** briefly explains language/ecosystem conventions (e.g., standard folder layout, how packages/modules or interfaces work in this language). |
| **Level 1** *(Guided / Tools)* | Breaks design into 2–3 focused decisions with concrete options & trade-offs, and explains how existing project tools/templates fit into the architecture. |
| **Level 2** *(Balanced)* | Shares problem constraints and asks the user to propose modules, data flow, and key interfaces; then challenges 1–2 edge cases or coupling points before locking the blueprint. |
| **Level 3** *(Solo)* | Provides only requirements and constraints. The user drafts the full architecture and contracts; the agent acts strictly as a critical design reviewer. |

### 2. Assembly *(Wiring & Integration)*

| Level | How the Agent Runs an Assembly Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | Provides small building blocks, a **Language Quick-Ref** (e.g., imports, calling functions, loops, error checks), a **Tools Quick-Ref** (how to call each created helper & run tests), an initial step-by-step roadmap, and granular integration tests. |
| **Level 1** *(Guided / Tools)* | Provides building blocks, a **Tools Quick-Ref** (how to call/compose the created helpers & commands — no basic syntax), an initial roadmap, and granular integration tests. |
| **Level 2** *(Balanced)* | Provides clean building blocks with minimal docs + failing integration test(s) + high-level roadmap & options; user reads interfaces and figures out orchestration, mapping, and error handling. |
| **Level 3** *(Solo)* | Provides module contracts/interfaces and an end-to-end acceptance test; user decides how to wire, compose, and handle failure paths across modules. |

### 3. Core *(Logic & Algorithms)*

| Level | How the Agent Runs a Core Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | Full shell, types, helper utilities, 1 tight `TODO` slot, step-by-step unit tests, an initial roadmap with implementation options, **plus** generic language syntax examples (e.g., `for`, maps/slices, conditionals) and helper usage examples. |
| **Level 1** *(Guided / Tools)* | Full shell, types, helper utilities, 1–2 focused `TODO` slots, unit tests, initial roadmap + implementation options, and a concise guide on how to use the created helpers/tools (no basic syntax). |
| **Level 2** *(Balanced)* | Full shell + contract/unit tests around 1–3 surgical `TODO` slots + initial roadmap & high-level implementation options; user owns the algorithm, state transitions, and edge cases. |
| **Level 3** *(Solo)* | Minimal spec + high-level contract tests (or test descriptions only); user writes both the implementation and edge-case tests. |

### 4. Sabotage *(Debugging & Hardening)*

| Level | How the Agent Runs a Sabotage Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | Plants 1 clear, realistic bug with a concrete reproduction command, points to the affected file/subsystem, and explains how to run the debugger/print/test tool in this language. |
| **Level 1** *(Guided / Tools)* | Plants 1 clear, realistic bug with a concrete reproduction command, explains the test/diagnostic tools available in the repo, and points to the affected subsystem. |
| **Level 2** *(Balanced)* | Plants 1–2 realistic bugs and provides observable user/system symptoms; user reproduces via a failing test, traces root cause, and fixes. |
| **Level 3** *(Solo)* | Plants 2–3 interacting or subtle bugs (e.g., concurrency + boundary condition) with only high-level incident symptoms; user investigates the full codebase. |

---

## Calibrating Axis 2 (Levels 0–3) from Interactions & Code

Continuously observe **both** what the user says and what they write. Avoid jumping two levels at once; nudge smoothly between missions.

### Signals to Step UP *(0 → 1 → 2 → 3)*

- **Level 0 → Level 1**:
  - Writes basic language constructs (`for`, conditionals, functions, imports, types) cleanly without asking syntax questions.
  - Still benefits from pointers on how the project's custom helpers/tools are meant to be used.
- **Level 1 → Level 2**:
  - Reads module signatures/types directly and calls project helpers without needing usage examples.
  - Handles standard control flow and basic error paths comfortably.
- **Level 2 → Level 3**:
  - Handles edge cases (empty inputs, nulls, boundaries, error paths) proactively.
  - Uses idiomatic patterns, writes/extends tests on their own, finishes quickly with zero hints, or asks for less scaffolding.

### Signals to Step DOWN *(3 → 2 → 1 → 0)* — or Narrow Scope

- **Drop to Level 0**:
  - Asks basic language syntax questions (e.g., *"how do I write a for loop?"*, *"how do I declare a map/list?"*, *"how do imports work here?"*).
  - Frequent compiler/syntax errors on fundamental language constructs.
- **Drop to Level 1**:
  - Syntax is fine, but the user isn't sure which created helper/module to call or how the project's test/CLI tooling works.
- **Drop to Level 2 (from 3)**:
  - Needs Tier 2–3 hints on consecutive steps, repeated trial-and-error edits, or asks *"where do I even start?"*

---

## Example: Level 0 vs. Level 1 Briefing Snippets

For a **Core** mission in Go (*"Filter active tasks by priority"*):

- **Initial Roadmap** *(included in missions)*:
  1. Loop through the incoming `tasks` slice.
  2. Check each task's status and priority using the helper/fields.
  3. Collect matching tasks into a result slice and return it.
- **Implementation Options** *(when applicable)*:
  - *Option A — Direct loop*: Allocate an empty slice and `append` matching items (simple, idiomatic Go).
  - *Option B — Pre-allocated capacity*: Use `make([]Task, 0, len(tasks))` to avoid reallocations on large slices (slightly faster, same clarity).
- **Quick-Ref at Level 0** *(language syntax + created tools)*:
  - *Go `for` loop (generic)*: `for _, item := range items { ... }`
  - *Appending to a slice (generic)*: `out = append(out, item)`
  - *Created helper*: `task.IsActive()` (in `internal/task/model.go`) returns `bool`; run tests with `go test ./...`.
- **Quick-Ref at Level 1** *(created tools only — no basic Go syntax)*:
  - *Created helper*: `task.IsActive()` (in `internal/task/model.go`) checks non-archived/non-completed state.
  - *Verify*: `go test ./internal/task/...`

---

## Designing Good Sabotage Bugs

Plant **realistic bugs developers actually hit in production**, never gotchas:

| Good Sabotage Bugs | Bad Sabotage Bugs (Avoid) |
| :--- | :--- |
| Off-by-one boundary (`<` vs `<=` on pagination or time window) | Obvious syntax errors or typos in variable names |
| Missing null/empty/zero guard on an edge case | Deliberately obfuscated or unreadable code |
| Stale state, race condition, or missing `await` | Undocumented trick requirements not implied by the spec |
| N+1 query or unnecessary O(n²) loop on large input | Bugs that depend on obscure library internals |
| Mutating shared input/state unexpectedly | Comments or names that give away the bug location |
