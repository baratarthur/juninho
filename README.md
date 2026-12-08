# juninho

> Enable the joy of coding in the AI era.

**juninho** is an agent skill that turns your AI assistant from a code-replacement tool into a **calibrated, hands-on coding partner**. Instead of generating everything for you (copy-paste boredom) or dumping an empty wall of requirements (blank-page paralysis), `juninho` maps out the big picture, breaks work into short runnable missions, and adapts to how you code.

## The 2-Axis Model

Real projects don't follow a linear "Level 1 → Level 4" ladder — when starting a project from scratch, architecture comes *first*, not last. `juninho` separates **what you're doing** from **how much support you get**:

### Axis 1 — Mission Type *(driven by what you want to build)*

| Mission Type | Focus | What You Own |
| :--- | :--- | :--- |
| **Design** | Architecture & Contracts | Module boundaries, data flow, and interfaces (before writing code) |
| **Assembly** | Wiring & Integration | Connecting small building blocks, mapping data, orchestrating the main flow |
| **Core** | Logic & Algorithms | Business rules, algorithms, state transitions, and edge cases inside surgical `TODO` slots |
| **Sabotage** | Debugging & Hardening | Reproducing realistic planted bugs, diagnosing root causes, and fixing cleanly |

### Axis 2 — Autonomy *(dynamically calibrated from your interactions & code)*

Applies to **any** Mission Type — including **Design** — so you can design a new project even as a beginner:

- **Guided**: Smaller scope, explicit architectural options with trade-offs, tighter `TODO`s, clearer compass.
- **Balanced** *(default)*: Shell and tests (or key design prompts) are set up; you own the core decisions and code.
- **Solo**: Minimal scaffolding — spec, acceptance criteria, and critical review + hints only when asked.

`juninho` continuously calibrates Autonomy from **both** your interactions (hints needed, questions asked) and **the code you actually write** (edge-case awareness, idioms, structure) — and you can nudge it manually at any time.

## How a Session Works

1. **Understand Intent**: Tell `juninho` what you want to build or practice — it selects the natural starting Mission Type (e.g., **Design** for a new project) and infers an initial Autonomy level.
2. **Full Flow → Short Missions**: For larger tasks, it maps the complete end-to-end flow first, then breaks it into short (~15–30 min) missions that each end with something runnable.
3. **Mission Briefing**: Clear goal, exact files or decisions, verification command, and a brief starting compass — zero spoilers.
4. **3-Tier Anti-Spoiler Hints**: Stuck? Ask for a hint and get progressive nudges (*Nudge → Concept → Blueprint*) without spoiling the answer.
5. **Verify & Recalibrate**: Check your work together, get a concise debrief grounded in your code, and automatically recalibrate Autonomy for the next mission.

## Usage

This repository includes the skill at [`.agents/skills/juninho/SKILL.md`](./.agents/skills/juninho/SKILL.md), which is automatically discovered by **Antigravity** (and compatible `.agents/skills/` harnesses) when working in this workspace.

To install it in another project, copy `.agents/skills/juninho/` into your project's `.agents/skills/` directory (or your global `~/.gemini/config/skills/` folder).

### Example Prompts

- *"Use juninho — I want to start a new CLI task-queue project in Go from scratch."*
- *"Start a juninho session to practice React state management with a filterable product catalog."*
- *"Give me a juninho sabotage challenge in Python around async workers."*

## Repository Structure

```text
.agents/
└── skills/
    └── juninho/
        ├── SKILL.md                              # 2-axis model, workflow, anti-spoiler coaching
        └── references/
            └── missions-and-calibration.md       # Autonomy matrix, calibration signals, bug design
```

## License

See [LICENSE](./LICENSE).
