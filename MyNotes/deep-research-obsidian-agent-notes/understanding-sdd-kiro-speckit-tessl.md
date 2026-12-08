---
title: "Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl (Birgitta Böckeler)"
created: 2026-12-08
updated: 2026-12-08
tags:
  - research/ai-engineering
  - research/software-methodology
aliases:
  - "sdd-3-tools"
  - "Böckeler SDD Taxonomy"
status: complete
sources_count: 11
---

> [!abstract] Executive Summary
> Published on October 15, 2025 on [[Martin Fowler]]'s website as part of the *Exploring Gen AI* series, **[[Birgitta Böckeler]]**'s article *"Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl"* untangles the emerging buzzword of **Spec-Driven Development (SDD)** through hands-on evaluation of three flagship tools [1][2]. Böckeler introduces an influential three-tier taxonomy—**Spec-first**, **Spec-anchored**, and **Spec-as-source**—showing how **[[AWS Kiro]]**, **[[GitHub Spec Kit|spec-kit]]**, and **[[Tessl]]** occupy distinct points along that spectrum [1][8][9]. While praising SDD's ambition to replace chaotic "vibe coding" with durable intent, she warns of heavyweight Markdown **review fatigue**, workflow rigidity (*"using a sledgehammer to crack a nut"* on small fixes), and the unresolved challenge of **non-determinism** compared to classic Model-Driven Development (MDD) [1][4].

---

## Table of Contents

- [[#1. Foundations & First Principles]]
- [[#2. Historical Evolution & Key Milestones]]
- [[#3. Architecture & Internal Mechanics]]
- [[#4. Ecosystem, Key Players & Implementations]]
- [[#5. Comparative Analysis & Trade-offs]]
- [[#6. Practical Applications, Patterns & Case Studies]]
- [[#7. Limitations, Risks & Future Trajectory]]
- [[#References]]

---

## 1. Foundations & First Principles

In *"Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl,"* Thoughtworks Distinguished Engineer [[Birgitta Böckeler]] examines a fundamental shift in AI-assisted coding: moving from ad-hoc conversational prompting ("vibe coding") to a **documentation-first** workflow where a structured specification acts as the shared source of truth for both humans and AI coding agents [1].

Because different vendors use "Spec-Driven Development" to mean very different things, Böckeler's primary contribution is a **three-level maturity taxonomy** defining how long a specification lives and what role it plays relative to source code [1][2]:

> [!info] Key Concept: Böckeler's Three Implementation Levels of SDD
> 1. **Spec-First:** A well-thought-out specification is written or generated *before* coding for a specific task and used to guide the AI workflow, but its long-term maintenance after the task ships is left open [1][2].
> 2. **Spec-Anchored:** The specification is retained in the repository after implementation and continuously updated as a living reference for ongoing feature evolution and maintenance [1][2].
> 3. **Spec-As-Source:** The specification becomes the sole primary artifact over time; human engineers edit *only* the spec, while AI agents generate and regenerate all downstream code as a disposable build output [1][2].

This taxonomy clarifies a crucial first-principles question: **where does the ultimate source of truth reside?** In *Spec-first* and *Spec-anchored* workflows, executable source code remains the primary maintained artifact; in *Spec-as-source*, the spec itself replaces code as the human-edited layer [1][9].

---

## 2. Historical Evolution & Key Milestones

Böckeler situates the late-2025 surge of SDD tools within a much longer arc of software engineering history—specifically drawing parallels to **Model-Driven Development (MDD)**, **Waterfall**, and **Test-Driven / Behavior-Driven Development (TDD/BDD)** [1][4].

```mermaid
flowchart LR
    A["1990s-2000s: Waterfall and Model-Driven Development (MDD)"] --> B["2010s: TDD, BDD, and Evolutionary Design"]
    B --> C["Jul 2025: AWS Launches Kiro IDE"]
    C --> D["Sep 2025: GitHub Open-Sources spec-kit"]
    D --> E["Oct 15, 2025: Böckeler Publishes sdd-3-tools on martinfowler.com"]
    E --> F["2026: Thoughtworks Radar Assess and Harness Engineering"]
```

- **The MDD Precedent:** Classic Model-Driven Development attempted to make visual UML models or formal DSLs the primary source of truth, compiling them deterministically into code [4]. MDD largely stalled in enterprise adoption due to modeling overhead and brittle code generators when confronting real-world edge cases [4].
- **2025 SDD Tool Wave:** Following AWS's July 2025 preview of **Kiro** [6], GitHub's September 2025 release of **spec-kit** [7], and **Tessl**'s push toward spec-as-source compilation [5], Böckeler published her comparative analysis on **October 15, 2025** [1][2].
- **2026 Follow-Up Trajectory:** Her taxonomy directly informed the **Thoughtworks Technology Radar** (placing SDD in **Assess** and highlighting the split between the "radical" spec-as-source camp and "pragmatic" spec-anchored camp) [10], as well as Böckeler's April 2026 follow-up on **Harness Engineering** (*Guides and Sensors*) [11].

> [!info] Key Milestone: The Determinism Break Between MDD and SDD
> Unlike MDD's deterministic compilers—where feeding the same model twice always produced identical output—modern SDD relies on **non-deterministic LLMs** to interpret natural-language Markdown specs [4]. Running the same spec twice through an AI agent can yield different implementations, making automated tests and constraints essential [4].

---

## 3. Architecture & Internal Mechanics

Böckeler's article dissects the concrete file structures, commands, and execution loops of the three evaluated tools [1][8]:

```mermaid
flowchart TD
    SDD["Spec-Driven Development Tools"] --> Kiro["AWS Kiro (Spec-First / Anchored)"]
    SDD --> SpecKit["GitHub spec-kit (Spec-Anchored CLI)"]
    SDD --> Tessl["Tessl (Spec-As-Source)"]
    Kiro --> KFiles[".kiro/specs/: requirements.md (EARS), design.md, tasks.md"]
    SpecKit --> SFiles[".specify/constitution.md + specs/: spec.md, plan.md, tasks.md"]
    Tessl --> TFiles["1:1 .spec.md with @generate and @test tags -> Generated Code"]
```

### 1. AWS Kiro (IDE-Integrated Gated Workflow)
Built as a Code OSS (VS Code) fork, **Kiro** embeds SDD directly into the editor [6][8]. Given a prompt, Kiro generates three sequential files under `.kiro/specs/` [6][8]:
- `requirements.md` using **EARS** (*Easy Approach to Requirements Syntax*) triggers (`WHEN ... THE SYSTEM SHALL ...`) [6][8].
- `design.md` capturing technical architecture and data models [6].
- `tasks.md` listing granular, checkable implementation steps executed sequentially after human approval [6].

### 2. GitHub `spec-kit` (Agent-Agnostic CLI Pipeline)
Open-sourced by GitHub, **`spec-kit`** is a portable CLI (`specify`) and Markdown template framework compatible with Copilot, Claude Code, and other agents [7][8]. It enforces a multi-stage command pipeline (`specify` → `clarify` → `plan` → `tasks` → `implement`) anchored by a project-wide **Constitution** file enforcing global engineering rules [7][8].

### 3. Tessl (Spec-As-Source Compilation)
Founded by **Guy Podjarny** (previously founder of Snyk), **Tessl** pushes SDD to the *Spec-as-source* extreme [1][5]. In the model Böckeler examined, **`.spec.md`** files often maintain a **1:1 mapping** with generated code/test files [1][3]:
- Specs use explicit directives such as **`@generate(./path/to/file.ts)`** to target output files and **`@test`** tags to bind behaviors to automated test suites [3].
- Generated source files carry a strict header warning—`// GENERATED FROM SPEC - DO NOT EDIT`—signaling that humans must modify the `.spec.md` and let the agent regenerate code rather than hand-patching implementation files [1][3].

> [!tip] Design Insight: Tessl's Spec Registry vs. Prompt Context
> Beyond `.spec.md` compilation, Tessl pairs its framework with a **Spec Registry** containing thousands of pre-built specs for open-source libraries and APIs—reducing API hallucination and version mix-ups by giving agents exact library contracts [5].

---

## 4. Ecosystem, Key Players & Implementations

Böckeler's three-tool study maps the primary camps competing to define AI-native software delivery [1][8][10]:

| Tool / Platform | Creator / Maintainer | Form Factor | Böckeler SDD Tier | Key Differentiator |
|---|---|---|---|---|
| **AWS Kiro** | Amazon Web Services [6] | Dedicated IDE (VS Code fork) + CLI [6][8] | **Spec-First / Anchored** [8][9] | Native editor gates, EARS syntax, steering & hooks [6][8] |
| **GitHub `spec-kit`** | GitHub (MIT Open Source) [7] | Agent-agnostic CLI & templates [7][8] | **Spec-Anchored** [8][9] | `Constitution → Specify → Plan → Tasks`; works with Copilot/Claude/Cursor [7][8] |
| **Tessl** | Tessl (Guy Podjarny) [5] | Framework + Spec Registry [5] | **Spec-As-Source** [1][9] | `.spec.md` 1:1 mapping, `@generate` / `@test`, code treated as disposable [1][3] |

> [!info] Ecosystem Note: Thoughtworks Radar & Industry Split
> Following Böckeler's article, the **Thoughtworks Technology Radar** noted that SDD divided engineering teams into two camps: a **radical camp** treating code as a disposable intermediate artifact (aligned with Tessl), and a **pragmatic camp** treating specs as structured upstream drivers while keeping executable code as the maintained source of truth (aligned with Kiro and spec-kit) [10].

---

## 5. Comparative Analysis & Trade-offs

Through her hands-on testing, Böckeler surfaces sharp trade-offs across workflow flexibility, prose overhead, and long-term maintainability [1][2][9].

| Evaluation Dimension | AWS Kiro | GitHub `spec-kit` | Tessl |
|---|---|---|---|
| **Flexibility Across Task Sizes** | Low for tiny tasks; forces multi-story ceremony on small bugs [1] | Moderate; generates heavy Markdown paper trails per feature [8] | High-ceremony upfront; requires maintaining `.spec.md` contracts [3][5] |
| **Human Review Burden** | High (reviewing `requirements.md`, `design.md`, `tasks.md`) [1][6] | High (reviewing constitution, spec, plan, tasks) [2][8] | Shifts from code review to `.spec.md` + `@test` review [3] |
| **Spec-Code Drift Risk** | Moderate (code can diverge from `.kiro/specs/` on manual edits) [1] | Moderate (specs can go stale without discipline) [1] | Low *by design* (`DO NOT EDIT` generated code), if enforced [3] |
| **Vendor / Editor Lock-in** | High (AWS Kiro IDE & Bedrock ecosystem) [6][8] | Low (portable Markdown + CLI across agents) [7][8] | Medium (Tessl framework & spec conventions) [5] |

> [!warning] Decision Caveat: False Sense of Determinism
> A central warning in Böckeler's analysis is that writing elaborate Markdown specifications creates a **false sense of determinism** [1][4]. Because LLMs are probabilistic, agents can still misinterpret, selectively skip, or drift from written spec instructions—meaning prose specs cannot replace deterministic automated tests [1][4].

---

## 6. Practical Applications, Patterns & Case Studies

Böckeler grounded her analysis by running concrete coding tasks through the tools rather than evaluating them from marketing documentation alone [1][2].

> [!example] Hands-On Observation: Testing Kiro on a Small Bug Fix
> When Böckeler tested **AWS Kiro** on a minor bug fix, Kiro's structured pipeline still generated multiple user stories and verbose acceptance criteria across `requirements.md`, `design.md`, and `tasks.md` [1]. She famously summarized this mismatch of ceremony to task size as **"using a sledgehammer to crack a nut,"** demonstrating that SDD tools lack adaptive scaling for trivial changes [1].

> [!example] Hands-On Observation: Reviewing `spec-kit` & Tessl's `1:1` Model
> In testing **GitHub `spec-kit`**, Böckeler observed that its multi-stage slash commands produce an extensive trail of Markdown documents (`spec.md`, `plan.md`, `tasks.md`, checklists) that force developers into heavy prose auditing [2][8]. By contrast, **Tessl**'s 1:1 `.spec.md` model with `@generate` and `@test` bindings showed how a spec-as-source workflow attempts to eliminate drift by banning manual edits to generated files—though raising open questions about debugging and refactoring complex systems solely through specs [1][3].

### Practical Takeaways for Teams
- **Match Ceremony to Problem Size:** Avoid forcing one-line bug fixes through full multi-phase spec generation; reserve SDD for complex, multi-file, or architecturally sensitive features [1].
- **Keep Specs Concise & Test-Backed:** Combine concise specifications with automated unit/integration tests and linters rather than relying on exhaustive Markdown prose reviews [1][11].

> [!tip] Best Practice: Anchor Specs Without Abandoning Code Literacy
> For most production teams, Böckeler's **Spec-Anchored** middle ground—keeping concise specs alongside the codebase to guide evolution while retaining human ownership and test verification over source code—offers the best balance of speed and control [1][2].

---

## 7. Limitations, Risks & Future Trajectory

Böckeler's `sdd-3-tools.html` remains one of the most cited critiques of unchecked SDD hype because it grounds 2025–2026 AI tooling in decades of hard-won software engineering lessons [1][4].

> [!warning] Critical Limitation: Review Fatigue & Planned vs. Evolutionary Design
> Böckeler identifies three structural risks in current SDD workflows [1][2][4]:
> 1. **Markdown Review Fatigue:** Shifting developers from reading code diffs to auditing mountains of AI-generated Markdown specs, plans, and task lists can be more exhausting and error-prone than iterative coding [1][2].
> 2. **Illusion of Upfront Completeness:** Echoing [[Martin Fowler]]'s classic *Is Design Dead?* (Planned vs. Evolutionary Design), implementation inevitably reveals constraints and edge cases that upfront specs cannot foresee [4].
> 3. **Spec Drift & Context Pollution:** Whenever rapid fixes bypass spec updates, repositories accumulate stale, contradictory Markdown ("a big ball of documentation mud") that actively degrades future agent runs [1][10].

> [!question] Open Research Question: Can Spec-As-Source Succeed Where MDD Failed?
> Will LLM-based spec compilation (such as Tessl's `.spec.md` → `@generate` paradigm) overcome the historical failure modes of Model-Driven Development, or will non-determinism and debugging complexity keep source code as the indispensable abstraction layer?

### Future Trajectory
Looking forward from Böckeler's 2025 analysis into 2026 and beyond:
- **Convergence with Harness Engineering:** As Böckeler herself documented in April 2026, teams are pairing lightweight **spec-anchored** guides with deterministic **sensors** (tests, linters, architectural fitness functions) inside robust agent harnesses [11].
- **Adaptive SDD Workflows:** Next-generation tools are moving away from one-size-fits-all ceremonies toward adaptive pipelines—using lightweight prompts for trivial tasks, spec deltas for brownfield edits, and full specs only for complex features [1][10].

---

## References

[1] Birgitta Böckeler. "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl." *martinfowler.com (Exploring Gen AI)*, 2025-10-15. https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html

[2] Birgitta Böckeler. "Exploring Gen AI & Spec-Driven Development Notes." *birgitta.info*, 2025–2026. https://birgitta.info/

[3] Cognix Studio. "Tessl and Spec-As-Source: `.spec.md`, `@generate`, and `@test`." *cognix-studio.com*, 2025–2026. https://cognix-studio.com/

[4] GitConnected. "Spec-Driven Development vs. Model-Driven Development (MDD) and Determinism." *Level Up Coding / GitConnected*, 2026. https://levelup.gitconnected.com/

[5] Tessl (Guy Podjarny). "Spec-Driven Development Framework and Spec Registry." *tessl.io*, 2025–2026. https://tessl.io/

[6] AWS Kiro. "Specs — Features — Kiro Documentation." *kiro.dev*, 2025–2026. https://kiro.dev/docs/features/specs

[7] GitHub (`github/spec-kit`). "Spec Kit: Open-Source Toolkit for Spec-Driven Development." *GitHub*, 2025–2026. https://github.com/github/spec-kit

[8] Re-cinq. "Comparing Kiro, GitHub Spec Kit, and Tessl." *re-cinq.com*, 2025–2026. https://re-cinq.com/

[9] EnactApp. "Three Levels of Spec-Driven Development in Practice." *enactapp.io*, 2025–2026. https://enactapp.io/

[10] Thoughtworks. "Technology Radar: Spec-Driven Development (Assess)." *Thoughtworks*, 2025–2026. https://www.thoughtworks.com/radar

[11] Birgitta Böckeler & Martin Fowler. "Harness Engineering." *martinfowler.com (Exploring Gen AI)*, 2026-04-02. https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html
