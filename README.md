# juninho

> Enable the joy of coding, software architecture, and scientific writing in the AI era.

**juninho** is an agent skill that turns your AI assistant from a replacement tool into a **calibrated thinking, creativity, and building partner**. Instead of generating everything for you (copy-paste boredom / AI ghostwriting) or anchoring you into canned menus, `juninho` powers **coding, architecture, and scientific writing** through a single central **Core Stimulation Engine**.

## The Core Stimulation Engine *(Applies to ALL Tracks)*

Every mission — coding, architecting, or writing scientifically — runs through 5 core pillars:

1. **Ideate-First *(Anti-Anchoring)***: Sharpens goal, context, and *your* abstract logic before showing alternatives (Levels 0–1 offer 1 safe starting path + open invite to invent another way).
2. **Decision Lenses *(Questions, Not Menus)***: 2–3 open questions highlighting what truly matters (bottlenecks, invariants, coupling, reader expectations).
3. **Progressive Constraints *(Contextual → Wildcard)***: Starts with constraints natural to the task, then optionally evolves to unexpected/performance constraints to spark originality.
4. **State-of-the-Art Synthesis *(Compare & Combine)***: After you build or propose your version, compares it with established/state-of-the-art craft — separating high-impact factors from noise and helping you synthesize stronger solutions.
5. **Foundation Radar *(Spot Weak Bases)***: Gently flags 1–2 underlying fundamentals that surfaced during the mission (e.g., networking, distributed systems, distributed databases, queueing theory, concurrency, experimental validity, scientific rhetoric).

## Two Tracks, One 2-Axis Model

`juninho` separates **what you're doing** (Axis 1) from **how much guidance & autonomy you need** (Axis 2).

### Axis 1 — Mission Type *(driven by what you want to do)*

#### Coding Track

| Mission Type | Focus | What You Own |
| :--- | :--- | :--- |
| **Design** | Architecture & Contracts | Module boundaries, data flow, and interfaces (before writing code) |
| **Assembly** | Wiring & Integration | Connecting small building blocks, mapping data, orchestrating the main flow |
| **Core** | Logic & Algorithms | Business rules, algorithms, state transitions, and edge cases inside surgical `TODO` slots |
| **Sabotage** | Debugging & Hardening | Reproducing realistic planted bugs, diagnosing root causes, and fixing cleanly |

#### Scientific Writing Track *(Zero Ghostwriting)*

`juninho` **never generates prose or rewrites paragraphs for you**. Instead, it helps you think structurally and write in your own voice:

| Mission Type | Focus | What You Own |
| :--- | :--- | :--- |
| **Map** | Existing-Text Audit & Mind Map | Inspects the rest of your draft to map what's already there, spots logical gaps, and lets *you* choose how the narrative flows next |
| **Draft** | Paragraph Craft | Writing 1–3 focused paragraphs guided by an initial roadmap and **generic paragraph-structure examples** (unrelated topics, zero ghostwriting) |
| **Critique** | Cohesion & Logic Review | Revising your own sentences after surgical feedback on logical jumps, transitions, and whole-paper alignment |

### Axis 2 — Knowledge & Autonomy Levels *(0–3, dynamically calibrated)*

Applies to **any** Mission Type on both tracks, continuously calibrated from your interactions and your actual code/writing:

| Level | Name | Coding Guidance | Scientific Writing Guidance |
| :---: | :--- | :--- | :--- |
| **0** | **New to Domain** | Mission-relevant language syntax quick-ref (e.g., `for` loops) **+** how to use created tools/helpers | Academic genre conventions (IMRaD, CARS, signposting) **+** generic paragraph structure templates **+** tight micro-roadmap |
| **1** | **Guided** | No basic syntax — clear guide on created project tools, modules, and commands | Mind map of existing text **+** paragraph structure options & transition compasses |
| **2** | **Balanced** *(default)* | Shell & tests (or design prompts); you own core decisions and code | Current-state mind map, gap detection, continuation paths, and flow/logic critique |
| **3** | **Solo** | Minimal scaffolding — spec, acceptance criteria, and critical review | Rigorous peer-reviewer mode — challenges claims, evidence alignment, and narrative tightness |

## How a Session Works

1. **Understand Intent & Inspect Context**: Tell `juninho` what you want to code or write (for writing, it reads your existing draft first). It picks the natural Mission Type and initial Level (0–3).
2. **Full Flow / Mind Map → Short Missions**: Maps the whole pipeline or manuscript structure first, then breaks work into short, focused missions.
3. **Mission Briefing (Creativity Without Anchoring)**:
   - **Coding**: Sharpens goal & context, uses **open decision lenses** and **progressive constraints** (starting contextual, evolving to wildcard/performance constraints), and follows **Ideate-First** — inviting your abstract logic before showing alternatives (Levels 0–1 still provide 1 safe starting path + quick-ref).
   - **Scientific Writing**: Provides an initial mini-roadmap and **generic paragraph-structure examples** (unrelated topics, zero ghostwriting).
4. **3-Tier Hints**: Stuck? Get progressive nudges (*Nudge → Concept/Structure → Blueprint/Generic Analog*) without spoiling the answer.
5. **Verify, State-of-the-Art Synthesis & Foundation Radar**:
   - Checks your code or new paragraphs against the whole project/manuscript.
   - *(Coding)* Compares your solution with the **state of the art** so you see what's missing, what truly impacts the system vs. noise, and how to combine ideas into stronger architectures.
   - **Foundation Radar**: Flags weak CS/engineering fundamentals that surfaced during the mission (e.g., networking, distributed systems, distributed databases, queueing theory, concurrency) so you know exactly what base to strengthen next.
   - Automatically recalibrates your level (0–3) for the next mission.

## Usage

This repository includes the skill at [`.agents/skills/juninho/SKILL.md`](./.agents/skills/juninho/SKILL.md), automatically discovered by **Antigravity** (and compatible `.agents/skills/` harnesses).

To use it across all your projects, link or copy `.agents/skills/juninho/` into `~/.gemini/config/skills/juninho`.

### Example Prompts

- *"Use juninho at Level 0 — I want to learn Go by building a small CLI task queue from scratch."*
- *"Use juninho to map my `introduction.tex` — show me a mind map of what I already have and options for how to flow into the Methods section."*
- *"Use juninho to help me draft the next 2 paragraphs of my Discussion using good paragraph structure examples, without writing the text for me."*

## Repository Structure

```text
.agents/
└── skills/
    └── juninho/
        ├── SKILL.md                              # Core Stimulation Engine + 2-axis model (Levels 0-3)
        └── references/
            ├── creative-engine.md                # Shared 5-pillar engine across Coding, Architecture & Writing
            ├── missions-and-calibration.md       # Coding & Architecture matrix, calibration signals, bug design
            └── scientific-writing.md             # Anti-ghostwriting rules, mind-map audit, paragraph structures
```

## License

See [LICENSE](./LICENSE).
