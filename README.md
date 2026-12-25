# juninho

> Enable the joy of coding in the AI era.

**juninho** is an agent skill that turns your AI assistant from a code-replacement tool into a **calibrated, hands-on coding partner**. Instead of generating everything for you (copy-paste boredom) or leaving you stuck on basic syntax in a new language (blank-page paralysis), `juninho` maps out the big picture, breaks work into short runnable missions, and adapts to how you code.

## The 2-Axis Model

Real projects don't follow a linear ladder — when starting a project from scratch, architecture comes *first*, not last. `juninho` separates **what you're doing** from **how much language/tool guidance & autonomy you need**:

### Axis 1 — Mission Type *(driven by what you want to build)*

| Mission Type | Focus | What You Own |
| :--- | :--- | :--- |
| **Design** | Architecture & Contracts | Module boundaries, data flow, and interfaces (before writing code) |
| **Assembly** | Wiring & Integration | Connecting small building blocks, mapping data, orchestrating the main flow |
| **Core** | Logic & Algorithms | Business rules, algorithms, state transitions, and edge cases inside surgical `TODO` slots |
| **Sabotage** | Debugging & Hardening | Reproducing realistic planted bugs, diagnosing root causes, and fixing cleanly |

### Axis 2 — Knowledge & Autonomy Levels *(dynamically calibrated from your interactions & code)*

Applies to **any** Mission Type — including **Design** — and adapts from brand-new languages to solo work:

| Level | Name | Guidance Provided |
| :---: | :--- | :--- |
| **0** | **New to Language** | Mission-relevant language syntax quick-ref (e.g., `for` loops, types, error handling) **+** how to use created project tools/helpers |
| **1** | **Guided (Tools)** | No basic language syntax — clear guidance on how to use the created project tools, modules, and commands |
| **2** | **Balanced** *(default)* | Shell & tests (or key design prompts) are set up; you read interfaces and own the core decisions and code |
| **3** | **Solo** | Minimal scaffolding — spec, acceptance criteria, and critical review + hints only when asked |

`juninho` continuously calibrates your level from **both** your interactions (questions asked, hints needed) and **the code you actually write** — and you can set or nudge it manually at any time (e.g., *"Start at Level 0, I'm new to Go"*).

## How a Session Works

1. **Understand Intent**: Tell `juninho` what you want to build or practice — it selects the natural starting Mission Type (e.g., **Design** for a new project) and infers an initial Knowledge Level (0–3).
2. **Full Flow → Short Missions**: For larger tasks, it maps the complete end-to-end flow first, then breaks it into short (~15–30 min) missions that each end with something runnable.
3. **Mission Briefing**: Includes the goal, an **initial mini-roadmap**, **implementation options** (with trade-offs when applicable), exact files, verification command, and (at Levels 0–1) a concise language/tools quick-ref — zero spoilers.
4. **3-Tier Anti-Spoiler Hints**: Stuck? Ask for a hint and get progressive nudges (*Nudge → Concept → Blueprint*) without spoiling the answer.
5. **Verify & Recalibrate**: Check your work together, get a concise debrief grounded in your code, and automatically recalibrate your level for the next mission.

## Usage

This repository includes the skill at [`.agents/skills/juninho/SKILL.md`](./.agents/skills/juninho/SKILL.md), which is automatically discovered by **Antigravity** (and compatible `.agents/skills/` harnesses) when working in this workspace.

To install it in another project, copy `.agents/skills/juninho/` into your project's `.agents/skills/` directory (or link/copy it into your global `~/.gemini/config/skills/` folder).

### Example Prompts

- *"Use juninho at Level 0 — I want to learn Go by building a small CLI task queue from scratch."*
- *"Start a juninho session to practice React state management with a filterable product catalog."*
- *"Give me a juninho sabotage challenge in Python around async workers."*

## Repository Structure

```text
.agents/
└── skills/
    └── juninho/
        ├── SKILL.md                              # 2-axis model (Levels 0-3), workflow, anti-spoiler coaching
        └── references/
            └── missions-and-calibration.md       # Level 0-3 matrix, calibration signals, briefing examples, bug design
```

## License

See [LICENSE](./LICENSE).
