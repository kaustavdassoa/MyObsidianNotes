---
title: "How Spec-Driven Development Works in AWS Kiro"
created: 2026-12-08
updated: 2026-12-08
tags:
  - research/ai-engineering
  - research/aws-kiro
aliases:
  - "AWS Kiro SDD"
  - "Kiro Spec-Driven Development"
status: complete
sources_count: 13
---

> [!abstract] Executive Summary
> **AWS Kiro** operationalizes **Spec-Driven Development (SDD)** as a first-class, editor-native workflow that transforms a natural-language prompt into three version-controlled Markdown artifacts inside `.kiro/specs/`—`requirements.md` (written in **EARS** syntax), `design.md`, and `tasks.md`—before any application code is written [1][3]. Unlike chat-first "vibe coding" editors, Kiro pairs these per-feature specs with persistent repository memory in `.kiro/steering/`, event-driven **Agent Hooks** in `.kiro/hooks/`, **Model Context Protocol (MCP)** integrations, and **Property-Based Testing (PBT)** that compiles EARS criteria into generative invariant checks [1][2][5][6]. While Kiro provides strong enterprise governance via [[Amazon Bedrock]] and [[AWS IAM Identity Center]], independent evaluations—including [[Birgitta Böckeler]]'s review on `martinfowler.com`—highlight trade-offs around heavyweight prose for small bugs, spec-code drift during manual edits, and credit-consumption friction [4][9][12][13].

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

[[AWS Kiro]] is built around a deliberate separation between **Vibe Mode** (rapid, ad-hoc conversational prototyping) and **Spec Mode** (structured, artifact-driven engineering) [1][3]. While Vibe Mode lets developers generate code immediately from loose prompts, Kiro's core premise is that non-trivial features and production codebases fail under ad-hoc prompting due to hidden assumptions, architectural drift, and context loss [1][3].

Spec Mode resolves this by enforcing a **contract-first loop** stored directly in Git alongside the codebase [1][3]. Rather than treating chat history as ephemeral context, Kiro externalizes intent into three sequential layers—**Requirements** (*what* the system must do), **Design** (*how* it fits the architecture), and **Tasks** (*which* bounded steps the agent will execute) [1].

> [!info] Key Concept: Three Interlocking Context Layers in Kiro
> Kiro's SDD workflow does not rely on specs in isolation; it combines three persistent `.kiro/` directories [1][2][5]:
> - **Specs (`.kiro/specs/`):** Per-feature or per-bugfix contracts (`requirements.md` / `bugfix.md`, `design.md`, `tasks.md`) scoped to a specific unit of work [1].
> - **Steering (`.kiro/steering/`):** Repository-wide or directory-scoped baseline rules (`product.md`, `tech.md`, `structure.md`) that keep specs lean by offloading global tech-stack and architectural constraints [2][3].
> - **Agent Hooks (`.kiro/hooks/`):** Event-driven automation rules (`PostFileSave`, `PreToolUse`, `PostToolUse`) that run linters, tests, or MCP validations automatically in the background [5].

To make natural-language requirements unambiguous for both humans and LLMs, Kiro formats acceptance criteria in `requirements.md` using **EARS (Easy Approach to Requirements Syntax)**—structuring behavior into testable clauses such as `WHEN [condition/event] THE SYSTEM SHALL [expected behavior]` [1][6].

---

## 2. Historical Evolution & Key Milestones

AWS Kiro evolved rapidly from a desktop preview IDE in mid-2025 into a multi-surface enterprise agent platform across 2025 and 2026 [3][7].

```mermaid
flowchart LR
    A["Jul 2025: Public Preview at AWS NY Summit"] --> B["Nov 2025: GA Release, Kiro CLI, and PBT"]
    B --> C["Late 2025: Kiro Powers and Opus Integration"]
    C --> D["Mid 2026: Kiro Web, Mobile, and Multi-Model Bedrock"]
    D --> E["Late 2026: Fleet Policies and Kiro Reviewer"]
```

- **July 14–15, 2025 (Public Preview):** AWS unveiled Kiro at the AWS New York Summit as an agentic IDE built on **Code OSS** (the open-source core of VS Code), introducing Spec Mode, Steering, Hooks, and MCP support [3]. Demand outstripped initial capacity, triggering waitlists and daily usage limits across July and August 2025 [3].
- **November 17, 2025 (General Availability):** AWS launched Kiro GA alongside the **Kiro CLI** (superseding the older Amazon Q Developer CLI), **Property-Based Testing** for spec correctness, **Checkpointing** (rollback/restore points for agentic edits), and Team/Enterprise plans integrated with AWS IAM Identity Center [3].
- **Late 2025 ("Powers" & Frontier Models):** Kiro introduced **Powers**—one-click installable bundles (`POWER.md` + MCP tools + steering) built with launch partners including Stripe, Supabase, Figma, and Datadog—alongside Claude Opus integration [3].
- **2026 (Multi-Surface Scaling & Governance):** Kiro expanded into **Kiro Web** (`app.kiro.dev`) and Mobile cloud sessions, added multi-root workspaces and global steering, rolled out **AWS GovCloud** support, and broadened [[Amazon Bedrock]] model routing across Anthropic, OpenAI, xAI, and Amazon's open-weight **Ergo** model [7][8][9]. In late 2026, AWS added **Kiro Crew & Fleet Policies** for centralized enterprise guardrails and **Kiro Reviewer** (`/review` in Kiro CLI, December 2026) for pre-PR branch auditing and secret redaction [7].

> [!info] Key Milestone: Property-Based Testing in November 2025
> With Kiro's GA release, AWS moved specs beyond static planning documents by introducing **Spec Correctness** via Property-Based Testing—automatically translating EARS acceptance criteria into universal invariants tested across hundreds of randomized inputs [3][6].

---

## 3. Architecture & Internal Mechanics

Kiro runs a unified agent harness across its Desktop IDE, CLI, and Web/Mobile surfaces, ensuring `.kiro/specs/`, `.kiro/steering/`, `.kiro/hooks/`, and MCP configurations behave identically regardless of entry point [9]. Under the hood, requests route through **Amazon Bedrock**, with an **Auto** mode that dispatches heavy architectural reasoning to frontier models and routine syntax edits to faster models [8][9].

```mermaid
flowchart TD
    Prompt["Developer Prompt + .kiro/steering/"] --> Req["Phase 1: requirements.md (EARS Syntax)"]
    Req -->|"Human Approval"| Design["Phase 2: design.md (Architecture and Data Models)"]
    Design -->|"Human Approval"| Tasks["Phase 3: tasks.md (Dependency-Ordered Checklist)"]
    Tasks --> Exec["Autonomous Task Execution + Checkpointing"]
    Exec -->|"File Save / Tool Call"| Hooks["Agent Hooks and MCP Servers"]
    Exec --> PBT["Spec Correctness (Property-Based Testing)"]
    PBT -->|"Counterexample Shrinking"| Exec
```

### The Three-Phase Spec Pipeline
1. **Requirements Phase (`requirements.md` or `bugfix.md`):** Given a feature prompt, Kiro interviews/analyzes edge cases and drafts user stories paired with EARS acceptance criteria (`WHEN ... THE SYSTEM SHALL ...`) [1][6]. Execution pauses until the developer edits and approves `requirements.md` [1].
2. **Technical Design Phase (`design.md`):** Reading the approved requirements alongside `.kiro/steering/` constraints, Kiro generates architectural blueprints, component boundaries, sequence diagrams, data models, and testing strategies [1][2]. Again, the developer reviews and locks `design.md` before any code is touched [1].
3. **Task Breakdown & Execution (`tasks.md`):** Kiro decomposes `design.md` into an ordered, dependency-aware checklist of discrete coding tasks [1]. During execution, Kiro writes code, creates **checkpoints** for safe rollback, updates task checkboxes sequentially (or in parallel where supported), and invokes test runners [1][3].

### Steering Inclusion Modes, Hooks & Property-Based Testing
- **Steering Inclusion Modes:** Each Markdown file in `.kiro/steering/` (or `~/.kiro/steering/` globally) uses YAML frontmatter to control context-window injection [2][11]:
  - `inclusion: always` (default): Injected into every Vibe and Spec session (ideal for `tech.md` and `product.md`) [2][11].
  - `inclusion: fileMatch` (with a glob pattern such as `"src/legacy/**/*.ts"`): Dynamically loaded only when matching files are touched [2][11].
  - `inclusion: manual`: Excluded from automatic loading until explicitly invoked via slash command or `#filename` [2][11].
- **Agent Hooks & MCP:** Stored as JSON in `.kiro/hooks/`, hooks bind workspace events (`PostFileSave`, `PreToolUse`, `PostToolUse`, `userTriggered`) to shell commands or agent prompts [5]. When paired with local `stdio` or remote `Streamable HTTP` **MCP servers**, hooks can intercept specific MCP tool calls (`mcp_<server>_<tool>`) or query external systems (e.g., AWS CloudWatch or Terraform docs) automatically [5].
- **Spec Correctness (PBT):** To counter "imagination bias" in example-based unit tests, Kiro maps numbered EARS criteria to universal invariants and executes generative tests (using frameworks such as Python's *Hypothesis*), automatically **shrinking** any failing input down to the minimal counterexample traced back to the exact requirement [6].

> [!tip] Design Insight: Offloading Global Rules to Steering
> Keeping global coding standards, database conventions, and security policies in `.kiro/steering/` prevents `requirements.md` and `design.md` from ballooning with repetitive boilerplate, keeping each feature spec tightly scoped to what is changing [2].

---

## 4. Ecosystem, Key Players & Implementations

Kiro occupies the **managed, enterprise-integrated** end of the Spec-Driven Development spectrum, backed by AWS's cloud and identity ecosystem [9][10].

| Surface / Tier | Target User | Key Capabilities | Pricing / Licensing |
|---|---|---|---|
| **Kiro IDE (Code OSS)** | Individual & team developers | Visual Spec Mode, Vibe Mode, VS Code/Open VSX extensions, Checkpoints [3][9] | Free (50 credits/mo); Pro (\$20), Pro+ (\$40), Pro Max (\$100), Power (\$200) [8] |
| **Kiro CLI** | Terminal, SSH & CI/CD users | Terminal agent, MCP configs, `/review` pre-PR auditing (Dec 2026) [7][9] | Included in Kiro credit plans [8] |
| **Kiro Web & Mobile** | Remote & async workflows | Sandboxed cloud sessions (`app.kiro.dev`), mobile monitoring [7][9] | Included in Kiro plans [8][9] |
| **Team & Enterprise** | AWS-standardized organizations | Credit pooling (500/seat), IAM Identity Center SSO, MCP allow-lists, Fleet Policies, GovCloud (+~20%) [7][8][9] | \$20/seat/mo (Team); Enterprise AWS billing; ~\$0.04/add-on credit [8][9] |

> [!info] Ecosystem Note: Enterprise Governance & Data Partitioning
> Unlike bring-your-own-key editors, Kiro enforces enterprise compliance natively: customer code and prompts are excluded from foundation-model training, data residency can be pinned regionally (e.g., EU profiles), and administrators can enforce MCP allow-lists and Fleet Policies from the AWS console [7][9].

---

## 5. Comparative Analysis & Trade-offs

Comparing AWS Kiro against [[GitHub Spec Kit]] (the leading open-source SDD CLI) and [[Cursor]] (the leading speed-first AI IDE) clarifies the structural trade-offs of Kiro's opinionated design [10].

| Dimension | AWS Kiro | GitHub Spec Kit | Cursor |
|---|---|---|---|
| **Form Factor** | Integrated Code OSS IDE + CLI + Web [9][10] | Agent-agnostic Python CLI (`specify`) [10] | AI-native VS Code fork IDE [10] |
| **SDD Workflow** | Prompt → `requirements.md` (EARS) → `design.md` → `tasks.md` [1][10] | `Constitution` → `Spec` → `Plan` → `Tasks` → `Implement` [10] | Fluid Chat/Composer (optional Plan mode) [10] |
| **Repo Artifacts** | `.kiro/specs/`, `.kiro/steering/`, `.kiro/hooks/` [1][11] | `.specify/`, `specs/<feature>/` Markdown [10] | Ephemeral chat (manual rules files) [10] |
| **Model & Cloud Coupling** | Tightly coupled to **Amazon Bedrock** & AWS IAM [9][10] | Completely model- and agent-agnostic [10] | Multi-provider API keys + custom Composer models [10] |
| **Verification** | Built-in **Property-Based Testing** & Hooks [5][6] | External test runner / CI integration | Terminal test execution in Composer |
| **Best Fit** | AWS enterprises wanting enforced spec gates & governance [9][10] | Teams wanting portable SDD across Claude Code, Copilot, Cursor [10] | Developers optimizing for raw interactive velocity [10] |

> [!warning] Decision Caveat: "Using a Sledgehammer to Crack a Nut"
> In her evaluation on `martinfowler.com`, Thoughtworks Distinguished Engineer [[Birgitta Böckeler]] tested Kiro on a small bug fix and noted that forcing a minor change through full requirements, design, and task generation felt like *"using a sledgehammer to crack a nut"*—producing verbose Markdown user stories and acceptance criteria that took longer to review than fixing the code directly [4].

### Trade-offs Summary
- **Choose Kiro Spec Mode when:** Building multi-file features, onboarding onto complex brownfield systems, or operating in regulated AWS environments that require auditable requirements-to-test traceability [1][6][9].
- **Switch to Kiro Vibe Mode (or Cursor) when:** Prototyping throwaway UI, fixing trivial one-line bugs, or iterating rapidly on exploratory spikes [3][10].

---

## 6. Practical Applications, Patterns & Case Studies

In practice, Kiro's SDD workflow shines when **Steering**, **Specs**, **Hooks**, and **MCP** are combined—especially on existing **brownfield** enterprise codebases [11].

> [!example] Case Study Pattern: Brownfield Legacy Onboarding in Kiro
> When introducing Kiro to an existing multi-module repository, teams follow a four-step onboarding pattern [11]:
> 1. **Bootstrap & Privacy:** Initialize `.kiro/` and configure `.kiroignore` to exclude secrets or sensitive files from agent context [11].
> 2. **Auto-Generate Steering:** Run **Generate Steering Docs** so Kiro scans dependencies and directory layouts to draft `product.md`, `tech.md`, and `structure.md` [11].
> 3. **Scope Legacy Guardrails:** Add `fileMatch` steering files (e.g., `inclusion: fileMatch`, `fileMatch: "src/database/legacy/**/*"`) encoding legacy invariants such as *"route queries through `LegacyQueryBuilder`; preserve `snake_case` mainframe column names"* [11].
> 4. **Read-Only Scoping → Spec:** Run a read-only investigation prompt to map tight couplings with cited file/line paths, then transition into `.kiro/specs/<ticket>/` (`requirements.md` → `design.md` → `tasks.md`) [11].

> [!example] Case Study Pattern: Automated IaC Validation Hook with AWS MCP
> Teams managing Terraform or AWS CDK infrastructure pair a `PostFileSave` Agent Hook in `.kiro/hooks/` with an **AWS MCP Server** [5]. Whenever an infrastructure file is saved, the hook automatically triggers Kiro to query live cloud schemas via MCP and run `terraform validate` or secret scans inline—catching misconfigurations without manual prompting [5][11].

### Actionable Best Practices
- **Use `bugfix.md` / Vibe Mode for Small Fixes:** Reserve the full 3-phase `requirements.md → design.md → tasks.md` pipeline for features with architectural impact [1][4].
- **Keep Steering Lean with `fileMatch` & `manual`:** Avoid stuffing every runbook into `always`-included steering files, which bloats context windows across every session [2][11].
- **Leverage Checkpoints Before Autopilot Execution:** Use Kiro's built-in checkpoints before letting the agent execute multi-task checklists autonomously [3].

> [!tip] Best Practice: Trace Every Property Test Back to EARS Criteria
> When using Kiro's Property-Based Testing, verify that each generated invariant maps explicitly to a numbered EARS requirement in `requirements.md`—creating an automated audit trail between business intent and generative stress tests [6].

---

## 7. Limitations, Risks & Future Trajectory

Despite its rapid adoption and pioneering role in SDD, AWS Kiro exhibits concrete operational and architectural limitations documented by practitioners [4][12][13].

> [!warning] Critical Limitation: Spec Drift, Execution Stalls & Credit Drain
> Three recurring pain points dominate developer feedback on Kiro [12][13]:
> 1. **Spec Drift:** When developers pivot mid-implementation or edit code manually, `.kiro/specs/` files do not always auto-update—causing subsequent agent turns to reason over stale requirements and introduce conflicting code [13].
> 2. **Execution Stalls & Infinite Loops:** In autonomous task execution, agents can get stuck looping on a failing build or test without gracefully escalating to the user [13].
> 3. **Credit Anxiety & Billing Friction:** Kiro's credit-based pricing (historically split across vibe/spec requests, alongside early tracking bugs that over-counted requests) led to reports of runaway loops draining hundreds of credits in minutes [12][13].

Additionally, Kiro's tight coupling to **Code OSS**, **Amazon Bedrock**, and AWS billing creates vendor lock-in compared to portable, editor-agnostic CLI toolkits such as GitHub Spec Kit or OpenSpec [10][12].

> [!question] Open Research Question: Automated Bidirectional Spec–Code Sync
> How can IDE-native harnesses like Kiro automatically detect when a manual code edit invalidates an EARS requirement or `design.md` invariant—and propose minimal spec deltas without flooding developers with prose review fatigue?

### Future Trajectory
AWS's 2026 roadmap signals three clear directions for Kiro's SDD evolution:
1. **Continuous Pre-PR Verification:** Features like **Kiro Reviewer** (`/review` in Kiro CLI) extend spec-driven discipline into local branch auditing, catching security and logic defects before code reaches GitHub/GitLab [7].
2. **Fleet-Scale Enterprise Governance:** **Kiro Crew & Fleet Policies** point toward centrally managed agentic IDEs where security teams push MCP allow-lists, steering guardrails, and compliance hooks across thousands of developer workstations [7][9].
3. **Composable Domain "Powers":** Expanding the `POWER.md` ecosystem allows third-party SaaS and infrastructure vendors to ship pre-packaged steering rules, MCP servers, and spec templates directly into Kiro [3].

---

## References

[1] AWS Kiro. "Specs — Features — Kiro Documentation." *kiro.dev*, 2025–2026. https://kiro.dev/docs/features/specs

[2] AWS Kiro. "Steering — Features — Kiro Documentation." *kiro.dev*, 2025–2026. https://kiro.dev/docs/features/steering

[3] KiroTutorial. "AWS Kiro Release Timeline, Preview to GA, and Powers." *kirotutorial.com*, 2025–2026. https://kirotutorial.com/

[4] Birgitta Böckeler. "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl." *martinfowler.com*, 2025–2026. https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html

[5] AWS Kiro. "Agent Hooks & Model Context Protocol (MCP) Integration." *kiro.dev*, 2025–2026. https://kiro.dev/docs/

[6] AWS Kiro. "Spec Correctness and Property-Based Testing." *kiro.dev*, 2025–2026. https://kiro.dev/

[7] AWS Kiro. "Kiro Changelog: 2026 Platform, Governance, and Reviewer Updates." *kiro.dev*, 2026. https://kiro.dev/

[8] AWS Kiro. "Pricing, Credit Tiers, and Team Pooling." *kiro.dev*, 2025–2026. https://kiro.dev/

[9] SysArt Consulting. "AWS Kiro Architecture, Surfaces, and Enterprise Governance." *sysart.consulting*, 2026. https://sysart.consulting/

[10] CodeMySpec. "AWS Kiro vs. GitHub Spec Kit vs. Cursor." *codemyspec.com*, 2026. https://codemyspec.com/

[11] IBM. "Onboarding Brownfield Codebases with AWS Kiro Steering and Specs." *ibm.com*, 2026. https://www.ibm.com/

[12] InfoWorld. "AWS Kiro Pricing, Credit Controversies, and Developer Adoption." *InfoWorld*, 2025–2026. https://www.infoworld.com/

[13] Dev.to. "Kiro Spec Drift, Execution Stalls, and Credit Consumption Analysis." *dev.to*, 2025–2026. https://dev.to/
