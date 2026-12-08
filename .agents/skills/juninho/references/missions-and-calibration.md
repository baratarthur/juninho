# Juninho — Mission Types, Autonomy Matrix & Calibration Signals

This reference shows how **Axis 1 (Mission Type)** and **Axis 2 (Autonomy)** combine across real scenarios, how to calibrate Autonomy from user interactions and code, and how to plant fair bugs in **Sabotage** missions.

---

## How Axis 2 (Autonomy) Shapes Each Mission Type

### 1. Design *(Architecture & Contracts)*

| Autonomy | How the Agent Runs a Design Mission |
| :--- | :--- |
| **Guided** | Breaks the architecture into 2–3 focused decisions (e.g., module split, data shape, state flow). For each, presents 2–3 concrete options with short trade-offs and asks the user to pick/adapt. |
| **Balanced** | Shares the problem constraints and asks the user to propose the modules, data flow, and key interfaces; then challenges 1–2 edge cases or coupling points before locking the blueprint. |
| **Solo** | Provides only the requirements and constraints. The user drafts the full architecture and contracts; the agent acts strictly as a critical design reviewer. |

### 2. Assembly *(Wiring & Integration)*

| Autonomy | How the Agent Runs an Assembly Mission |
| :--- | :--- |
| **Guided** | Provides well-documented building blocks, explicit input/output types, a clear flow order in the compass, and granular integration tests. |
| **Balanced** | Provides clean building blocks with minimal docs + failing integration test(s); user figures out orchestration order, data mapping, and error handling. |
| **Solo** | Provides the module contracts/interfaces and an end-to-end acceptance test; user decides how to wire, compose, and handle failure paths across modules. |

### 3. Core *(Logic & Algorithms)*

| Autonomy | How the Agent Runs a Core Mission |
| :--- | :--- |
| **Guided** | Full shell, types, helper utilities, and step-by-step unit tests (happy path → edge cases) around 1 focused `TODO` slot. |
| **Balanced** | Full shell + contract/unit tests around 1–3 surgical `TODO` slots; user owns the algorithm, state transitions, and edge cases. |
| **Solo** | Minimal spec + high-level contract tests (or test descriptions only); user writes both the implementation and edge-case tests. |

### 4. Sabotage *(Debugging & Hardening)*

| Autonomy | How the Agent Runs a Sabotage Mission |
| :--- | :--- |
| **Guided** | Plants 1 clear, realistic bug with a concrete reproduction command and points to the affected subsystem. |
| **Balanced** | Plants 1–2 realistic bugs and provides observable user/system symptoms; user reproduces via a failing test, traces root cause, and fixes. |
| **Solo** | Plants 2–3 interacting or subtle bugs (e.g., concurrency + boundary condition) with only high-level incident symptoms; user investigates the full codebase. |

---

## Calibrating Axis 2 from Interactions & Code

Continuously observe **both** what the user says and what they write. Avoid jumping two levels at once; nudge smoothly between missions.

### Signals to Step Autonomy UP *(Guided → Balanced → Solo)*

- **From code**:
  - Handles edge cases (empty inputs, nulls, boundaries, error paths) without being reminded.
  - Uses idiomatic patterns for the language/framework and keeps responsibilities cleanly separated.
  - Writes or extends tests proactively to verify their own assumptions.
- **From interactions**:
  - Finishes missions noticeably faster than expected with zero hints.
  - Questions trade-offs, proposes cleaner alternatives, or asks to remove scaffolding.

### Signals to Step Autonomy DOWN *(Solo → Balanced → Guided)* — or Narrow Mission Scope

- **From code**:
  - Repeated trial-and-error edits without a clear hypothesis.
  - Struggles with basic syntax/APIs of the chosen stack, or misses the contract between modules.
  - Leaves large parts unimplemented or tightly couples unrelated concerns because the scope was too wide.
- **From interactions**:
  - Needs Tier 2–3 hints on consecutive steps, or asks *"where do I even start?"*
  - Expresses overwhelm or frustration with the number of moving parts.

### Example: Starting a New Project from Scratch

1. **Mission 1 — Design** *(Autonomy: Guided or Balanced)*:
   - User wants to build a task-queue CLI or a small SaaS backend.
   - Instead of forcing a blank-page senior design, Juninho walks through 2–3 key decisions (entities, storage boundary, main flow) and locks a lightweight blueprint.
2. **Mission 2 — Assembly** *(Autonomy calibrated from Mission 1)*:
   - Wire the first vertical slice (e.g., CLI/HTTP entry point → service → storage adapter) so the project actually runs early.
3. **Mission 3 — Core** *(Autonomy calibrated from Mission 2's code)*:
   - Implement the heart of the domain (e.g., retry backoff, scheduling rules, or state machine) inside surgical `TODO` slots with failing tests.
4. **Mission 4 — Sabotage** *(Optional hardening)*:
   - Introduce 1–2 realistic production bugs (e.g., duplicate processing on retry or race condition) so the user practices diagnosing and hardening their own system.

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
