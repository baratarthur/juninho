# Juninho — Coding & Architecture Missions, Levels (0–3) & Calibration

This reference covers **Coding & Architecture** specifics: how Axis 1 (Mission Type) and Axis 2 (Levels 0–3) combine, calibration signals, and **Sabotage** bug design.
For the universal 5-pillar creativity, synthesis, and Foundation Radar engine, see [creative-engine.md](./creative-engine.md).

---

## How Axis 2 (Levels 0–3) Shapes Each Mission Type

### 1. Design *(Architecture & Contracts)*

| Level | How the Agent Runs a Design Mission |
| :--- | :--- |
| **Level 0** *(New to Domain)* | Sharpens goal & context, explains language/ecosystem conventions, offers 1 safe starting sketch + open invite to propose another way, then compares with state-of-the-art patterns. |
| **Level 1** *(Guided / Tools)* | Sharpens goal & context, shows how existing repo tools fit, offers 1 safe path + open invite to invent alternatives, then compares with state of the art. |
| **Level 2** *(Balanced)* | **Ideate-First**: shares goal, contextual constraints, and 2–3 decision lenses. User proposes their abstract logic & module boundaries first; agent then compares with state of the art and helps synthesize. |
| **Level 3** *(Solo)* | Minimal spec + contextual/wildcard constraints. User drafts full architecture; agent acts as critical reviewer, benchmarks against state of the art, and runs the Foundation Radar. |

### 2. Assembly *(Wiring & Integration)*

| Level | How the Agent Runs an Assembly Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | Small building blocks, **Language Quick-Ref** (imports, loops, error checks), **Tools Quick-Ref**, initial roadmap, and granular integration tests. |
| **Level 1** *(Guided / Tools)* | Building blocks, **Tools Quick-Ref** (no basic syntax), initial roadmap with 1 safe path + open invite, and granular integration tests. |
| **Level 2** *(Balanced)* | Clean building blocks + failing integration test(s) + decision lenses + contextual constraints; user invents the orchestration & error-handling flow first. |
| **Level 3** *(Solo)* | Module contracts/interfaces + end-to-end acceptance test + optional wildcard constraint; user owns composition and failure paths. |

### 3. Core *(Logic & Algorithms)*

| Level | How the Agent Runs a Core Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | Full shell, types, 1 tight `TODO` slot, unit tests, initial roadmap + 1 safe path (with open invite), **plus** generic language syntax examples and helper usage. |
| **Level 1** *(Guided / Tools)* | Full shell, types, 1–2 `TODO` slots, unit tests, initial roadmap + 1 safe path (with open invite), and created-helper guide (no basic syntax). |
| **Level 2** *(Balanced)* | **Ideate-First**: full shell + contract/unit tests around 1–3 surgical `TODO` slots + decision lenses + contextual constraints; user proposes/codes their own logic before comparing with state of the art. |
| **Level 3** *(Solo)* | Minimal spec + high-level contract tests + contextual/wildcard constraints; user writes implementation and edge-case tests, followed by state-of-the-art synthesis. |

### 4. Sabotage *(Debugging & Hardening)*

| Level | How the Agent Runs a Sabotage Mission |
| :--- | :--- |
| **Level 0** *(New to Language)* | 1 clear, realistic bug with reproduction command, affected subsystem pointer, and how to run the language's test/debug tools. |
| **Level 1** *(Guided / Tools)* | 1 clear, realistic bug with reproduction command, repo diagnostic tools guide, and subsystem pointer. |
| **Level 2** *(Balanced)* | 1–2 realistic bugs + observable symptoms; user reproduces via failing test, diagnoses root cause, and fixes. |
| **Level 3** *(Solo)* | 2–3 interacting/subtle bugs (e.g., concurrency + boundary) with high-level incident symptoms; user investigates full codebase. |

---

## Calibrating Axis 2 (Levels 0–3) from Interactions & Code

- **Step UP *(0 → 1 → 2 → 3)***:
  - *0 → 1*: Writes basic syntax (`for`, types, functions, imports) cleanly without asking syntax questions.
  - *1 → 2*: Reads module interfaces directly and proposes own abstract logic without needing a starter path.
  - *2 → 3*: Handles edge cases proactively, questions trade-offs, writes/extends tests, and wants sharper state-of-the-art & wildcard challenges.
- **Step DOWN *(3 → 2 → 1 → 0)*** — or Narrow Scope:
  - *Drop to 0*: Asks basic syntax questions (*"how do I write a for loop?"*) or hits repeated compiler/syntax errors.
  - *Drop to 1*: Syntax is solid, but unsure how to call created helpers or run project tooling.
  - *Drop to 2*: Needs Tier 2–3 hints consecutively or stalls on where to start.

---

## Designing Good Sabotage Bugs

| Good Sabotage Bugs | Bad Sabotage Bugs (Avoid) |
| :--- | :--- |
| Off-by-one boundary (`<` vs `<=` on pagination or time window) | Obvious syntax errors or typos in variable names |
| Missing null/empty/zero guard on an edge case | Deliberately obfuscated or unreadable code |
| Stale state, race condition, or missing `await` | Undocumented trick requirements not implied by the spec |
| N+1 query or unnecessary O(n²) loop on large input | Bugs that depend on obscure library internals |
| Mutating shared input/state unexpectedly | Comments or names that give away the bug location |
