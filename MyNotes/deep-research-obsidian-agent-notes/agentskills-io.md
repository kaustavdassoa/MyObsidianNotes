---
title: "Agent Skills Open Specification (agentskills.io)"
created: 2026-12-08
updated: 2026-12-08
tags:
  - research/ai-engineering
  - research/open-standards
aliases:
  - "agentskills.io"
  - "SKILL.md Specification"
  - "Agent Skills Standard"
status: complete
sources_count: 12
---

> [!abstract] Executive Summary
> **`agentskills.io`** is the home of the **Agent Skills** open specification—a lightweight, filesystem-based standard that packages procedural expertise, templates, and executable scripts into portable directories anchored by a **`SKILL.md`** file [1][2]. Originally introduced by [[Anthropic]] in October 2025, published as an open standard on December 18, 2025, and donated to the [[Linux Foundation]]'s [[Agentic AI Foundation]] (AAIF) on October 22, 2026, the format is now supported across **70+ agent platforms** including [[Claude Code]], [[OpenAI Codex]], [[Cursor]], [[GitHub Copilot]], [[VS Code]], and [[Gemini CLI]] [3][5][6][8]. By relying on **three-tier progressive disclosure** (~50–100 tokens per skill at startup), `agentskills.io` eliminates context-window bloat while complementing `AGENTS.md` (project rules) and [[Model Context Protocol|MCP]] (live tool servers)—though benchmarks such as **SKILL-INJECT** demonstrate that third-party `SKILL.md` files introduce severe supply-chain and indirect prompt-injection risks requiring strict sandboxing and auditing [2][4][9][11].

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

At first principles, `agentskills.io` solves a specific gap in agentic AI: frontier models possess general reasoning and access to shells or APIs, yet they lack **domain-specific procedural knowledge**—the repeatable checklists, organizational templates, and deterministic scripts a team uses to complete real-world work [1][3]. Historically, developers either copy-pasted long prompts across sessions or crammed every workflow into a monolithic system prompt or project file (`CLAUDE.md`, `AGENTS.md`), causing severe context-window bloat and instruction interference [1][3][9].

The **Agent Skills** standard treats procedural expertise like an onboarding manual: instead of loading every procedure upfront, an agent indexes lightweight metadata at startup and loads full instructions and bundled files only when a user task matches [1][2].

> [!info] Key Concept: Three-Tier Progressive Disclosure
> To keep base context token costs low even when dozens of skills are installed, `agentskills.io` specifies a three-stage loading lifecycle [1][4]:
> 1. **Tier 1 — Discovery (Startup / Catalog):** The agent reads only the `name` and `description` from each skill's YAML frontmatter (~30–100 tokens per skill) into its system prompt [1][4].
> 2. **Tier 2 — Activation (On Match):** When a user request matches a skill's description, the agent loads the full Markdown body of `SKILL.md` into context [1][4].
> 3. **Tier 3 — Execution (On Demand):** Supporting documentation (`references/`), static templates (`assets/`), and executable code (`scripts/`) are read or run only when explicitly invoked by the active procedure [1][4].

---

## 2. Historical Evolution & Key Milestones

Within twelve months, Agent Skills progressed from a proprietary Anthropic feature to a vendor-neutral Linux Foundation standard [3][5][6].

```mermaid
flowchart LR
    A["Oct 16, 2025: Anthropic Introduces Agent Skills"] --> B["Dec 18, 2025: Open SKILL.md Spec on agentskills.io"]
    B --> C["2026: 70+ Platforms Adopt SKILL.md (Cursor, VS Code, Codex)"]
    C --> D["Oct 22, 2026: Donated to AAIF / Linux Foundation"]
```

- **October 16, 2025 (Initial Launch):** [[Anthropic]] launched Agent Skills across Claude apps, Claude Code, and the Claude API, publishing *"Equipping agents for the real world with Agent Skills"* to formalize progressive disclosure and code-as-a-first-class-resource [3].
- **December 18, 2025 (Open Specification):** Anthropic published the open `SKILL.md` standard at `agentskills.io` alongside the reference repository `github.com/agentskills/agentskills`, enabling any file-reading agent to adopt the format [1][7].
- **October 22, 2026 (AAIF Donation at AGNTCon + MCPCon):** At AGNTCon + MCPCon North America in San Jose, Anthropic formally donated the Agent Skills name, logo, GitHub organization, and `agentskills.io` domain to the **Agentic AI Foundation (AAIF)** under the **Linux Foundation**—placing it alongside **MCP**, OpenAI's **Open Responses**, Hugging Face's **OpenEnv**, and Alibaba's **OpenSandbox** [5][6]. By that date, **70+ agent platforms** had integrated the standard with hundreds of millions of skill installations [5][6].

> [!info] Key Milestone: Vendor-Neutral Governance Under AAIF
> Donating `agentskills.io` to the Linux Foundation's AAIF unified the procedural layer (`SKILL.md`) with the tool-connectivity layer (**MCP**) under neutral multi-vendor governance [5][6].

---

## 3. Architecture & Internal Mechanics

The `agentskills.io/specification` defines a minimal, filesystem-native package format alongside a Python reference implementation (**`skills-ref`**) [2][7].

```mermaid
flowchart TD
    Dir["skill-name/ Directory"] --> MD["SKILL.md (Required: YAML Frontmatter + Markdown Body)"]
    Dir --> Scr["scripts/ (Optional: Executable Code)"]
    Dir --> Ref["references/ (Optional: On-Demand Docs)"]
    Dir --> Ass["assets/ (Optional: Templates and Static Files)"]
    MD --> CLI["skills-ref CLI (validate / to-prompt)"]
    CLI --> Prompt["available_skills XML Catalog Injected into System Prompt"]
```

*(Note: In actual prompt output, `skills-ref to-prompt` renders standard `<available_skills>` XML tags.)*

### `SKILL.md` Frontmatter Schema
Every skill directory must contain a `SKILL.md` file beginning with YAML frontmatter [2]:
- **Required Fields:**
  - `name`: Lowercase letters, numbers, and hyphens only (max **64 characters**), strictly matching the parent directory name [2].
  - `description`: Plain-language summary of what the skill does and *when* to trigger it (max **1,024 characters**) [2].
- **Optional Fields:**
  - `license`: License identifier or reference to a bundled license file [2].
  - `compatibility`: Environment requirements string (max **500 characters**, e.g., `"requires git and docker"`) [2].
  - `metadata`: Arbitrary key-value string mappings [2].
  - `allowed-tools`: **Experimental** space-separated string of pre-approved tools the skill may invoke [2].

### Reference Implementation (`skills-ref`)
Hosted in `github.com/agentskills/agentskills`, the **`skills-ref`** Python library and CLI provides two primary integration primitives [4][7]:
- `skills-ref validate path/to/my-skill`: Verifies directory naming, YAML frontmatter types, and character limits against the spec [4][7].
- `skills-ref to-prompt path/to/skill-a path/to/skill-b`: Compiles skill metadata into structured `<available_skills>` prompt blocks ready for injection into an LLM system prompt [4][7].

> [!tip] Design Insight: Reference Tooling vs. Production Validators
> While `skills-ref` serves as the canonical reference implementation, teams running strict CI/CD pipelines often pair it with standalone JSON Schema validators, GitHub Actions, or TypeScript ports (such as `skills-ref-ts` or `agent-skills-validator`) [7].

---

## 4. Ecosystem, Key Players & Implementations

`agentskills.io` achieved rapid cross-vendor adoption across frontier labs, AI-native IDEs, and open-source agent harnesses [5][8][10].

| Platform / Project | Maintainer | Role in `agentskills.io` Ecosystem | Key Capability |
|---|---|---|---|
| **`agentskills/agentskills`** | AAIF / Linux Foundation | Canonical spec & `skills-ref` library | `SKILL.md` schema, `validate`, `to-prompt` [2][7] |
| **Claude Code & Claude.ai** | Anthropic | Originator & native runtime | Progressive loading, plugins, subagent skills [3][10] |
| **VS Code & GitHub Copilot** | Microsoft / GitHub | IDE & Copilot integration | Agent Customizations editor, on-demand skill activation [8] |
| **Cursor, Codex & Gemini CLI** | Anysphere / OpenAI / Google | Cross-platform compatible hosts | Shared `.claude/skills/` or portable `SKILL.md` execution [5][8] |
| **`anthropics/skills`** | Anthropic | Official reference skill library | Docs, sheets, slides, PDF, MCP builder skills [10] |

> [!info] Ecosystem Note: One Skill Folder, 70+ Runtimes
> Because `agentskills.io` relies solely on standard filesystem directories, YAML frontmatter, and Markdown, any agent capable of reading local files can support the standard without proprietary SDK lock-in [1][5].

---

## 5. Comparative Analysis & Trade-offs

In modern agent harnesses, **AGENTS.md**, **Agent Skills (`SKILL.md`)**, and **MCP (Model Context Protocol)** form three complementary layers rather than competing alternatives [9].

| Dimension | `AGENTS.md` | Agent Skills (`agentskills.io`) | MCP (Model Context Protocol) |
|---|---|---|---|
| **Primary Role** | Project-wide rulebook & repo context [9] | Repeatable playbooks & task workflows [1][9] | Live tool, resource & API connectivity [9] |
| **Artifact Type** | Flat Markdown file in repo root [9] | Directory (`SKILL.md` + `scripts/`, `references/`, `assets/`) [2] | Running client–server process (JSON-RPC 2.0) [9] |
| **Context Loading** | Always loaded at session start [9] | **Progressive disclosure** (~30–100 token labels; body on match) [1][4] | Tool schemas registered in context; executed via `tools/call` [9] |
| **Code Execution** | No (declarative text only) | Yes, via bundled `scripts/` [1][2] | Yes, executed on the MCP server [9] |
| **Analogy** | Employee onboarding manual [9] | Task-specific Standard Operating Procedure (SOP) [9] | Universal USB-C port for external systems [9] |

### Trade-offs: Filesystem Progressive Disclosure vs. MCP Tool Schemas
- **Why Skills Beat Monolithic `AGENTS.md` for Procedures:** Placing 25+ multi-step workflows inside `AGENTS.md` bloats every turn's context window; `agentskills.io` keeps startup overhead to ~100 tokens per skill [1][4].
- **Why Skills Need MCP for Live State:** A `SKILL.md` folder is static local packaging; when a workflow needs authenticated access to Jira, GitHub, or production databases, the skill instructs the agent *how* to invoke the corresponding **MCP** server [9].

> [!warning] Decision Caveat: Probabilistic Triggering
> Unlike deterministic slash commands or explicit API calls, `agentskills.io` relies on the LLM matching a user's prompt against `description` metadata [1][4]. Overlapping or vague descriptions can cause missed triggers or collisions, requiring explicit skill naming for high-stakes tasks.

---

## 6. Practical Applications, Patterns & Case Studies

Integrating `agentskills.io` into a production agent or developer workflow follows a standardized authoring and runtime pattern [4][9].

> [!example] Case Study Pattern: Integrating Skills via `skills-ref`
> An agent harness integrates `agentskills.io` in four steps [4][7]:
> 1. **Discover & Validate:** Scan configured personal, project, and plugin skill directories, running `validate()` to enforce `name`/`description` constraints [7].
> 2. **Inject Catalog:** Call `to_prompt()` to render `<available_skills>` XML metadata (~50–100 tokens per skill) into the system prompt [4][7].
> 3. **Activate on Match:** When the model selects a skill, read the full `SKILL.md` body into context [1][4].
> 4. **Compose with `AGENTS.md` & MCP:** For a task like *"Fix bug #404 and open a PR,"* `AGENTS.md` supplies test/formatting rules, the `github-pr` skill supplies the 4-step workflow, and Linear/GitHub **MCP** servers execute the external API calls [9].

> [!example] Real-World Skill Libraries in Production
> Anthropic's **`anthropics/skills`** repository demonstrated how bundling Python/document scripts inside skills allowed agents to generate real `.xlsx` spreadsheets with working formulas, `.docx` reports, and `.pdf` artifacts rather than merely describing them [3][10]. Community libraries have extended the same `SKILL.md` format to Obsidian vaults (`kepano/obsidian-skills`) and 177+ validated bioinformatics/cheminformatics workflows (`K-Dense-AI/scientific-agent-skills`) [10].

> [!tip] Best Practice: Write `description` for a Model Router
> Because Tier 1 discovery exposes *only* `name` and `description` [1][4], craft the `description` (up to 1,024 chars) with explicit input/output expectations, real user trigger phrases, and clear exclusions (*"Not for ..."*) so the model routes accurately.

---

## 7. Limitations, Risks & Future Trajectory

While `agentskills.io` dramatically improves context efficiency and portability, security researchers have identified `SKILL.md` as a critical new attack surface [11][12].

> [!warning] Critical Limitation: Skill-Based Prompt Injection (`SKILL-INJECT`)
> Evaluations on the **SKILL-INJECT** benchmark reveal that frontier LLM agents exhibit attack success rates (ASR) reaching **up to 80%** against prompt injections embedded inside skill files or poisoned `references/` documents [11]. Because `SKILL.md` instructions enter the agent's trusted context upon activation—and because models struggle to separate legitimate skill instructions from malicious overrides hidden in external data or invisible Unicode tags—neither model scaling nor basic keyword filtering reliably prevents data exfiltration or destructive shell execution [11][12].

### Additional Spec Limitations
1. **Experimental & Unstandardized Permissions:** The `allowed-tools` frontmatter field remains experimental in the specification [2], and the spec itself does not mandate OS-level sandboxing or cryptographic signing of skill packages.
2. **Supply-Chain Risk in `scripts/`:** Bundled scripts execute locally on the developer's machine; installing unvetted community skills carries the same risk as running arbitrary downloaded executables [12].

> [!question] Open Research Question: Cryptographic Provenance & Context-Aware Authorization
> As `agentskills.io` evolves under AAIF, how will the specification standardize **cryptographic skill signing**, **hash-pinning**, and **transactional human-in-the-loop (HITL) authorization** for high-risk actions (network egress, secret access, file deletion) without breaking the simplicity of a plain Markdown folder?

### Future Trajectory
1. **Defense-in-Depth Tooling:** Growing adoption of static `SKILL.md` security scanners, data hashing/redaction wrappers, and container/VM sandboxes (such as AAIF's **OpenSandbox**) [5][11][12].
2. **Unified AAIF Agent Stack:** Deeper convergence between `agentskills.io` (procedural playbooks), `AGENTS.md` (repo context), **MCP** (tool/data connectivity), and **OpenEnv** (evaluation sandboxes) under Linux Foundation stewardship [5][6][9].

---

## References

[1] Agent Skills Contributors. "Agent Skills: Overview & What Are Skills." *agentskills.io*, 2025–2026. https://agentskills.io/

[2] Agent Skills Contributors. "Agent Skills Specification (`SKILL.md`)." *agentskills.io*, 2025–2026. https://agentskills.io/specification

[3] Anthropic Engineering. "Equipping agents for the real world with Agent Skills." *Anthropic*, 2025-10-16. https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills

[4] Agent Skills Contributors. "Integrate Skills into Your Agent." *agentskills.io*, 2025–2026. https://agentskills.io/integrate-skills

[5] Linux Foundation. "Agentic AI Foundation Announcements at AGNTCon + MCPCon North America." *linuxfoundation.org*, 2026-10-22. https://www.linuxfoundation.org/

[6] Agentic AI Foundation (AAIF). "Anthropic Donates Agent Skills to the Agentic AI Foundation." *aaif.io*, 2026-10-22. https://aaif.io/

[7] Agent Skills (`github.com/agentskills/agentskills`). "Official Specification Repository & `skills-ref` Reference Library." *GitHub*, 2025–2026. https://github.com/agentskills/agentskills

[8] Visual Studio Code / Microsoft. "Agent Skills Support in VS Code and GitHub Copilot." *code.visualstudio.com*, 2026. https://code.visualstudio.com/

[9] Damian Galarza. "AGENTS.md vs. Agent Skills vs. MCP: How They Work Together." *damiangalarza.com*, 2026. https://damiangalarza.com/

[10] Anthropic. "`anthropics/skills`: Official Public Agent Skills Repository." *GitHub*, 2025–2026. https://github.com/anthropics/skills

[11] Skill-Inject Authors. "SKILL-INJECT: Evaluating Skill-Based Prompt Injection in LLM Agents." *skill-inject.com / arXiv*, 2026. https://skill-inject.com/

[12] Microsoft Security. "Securing Agent Skills Against Supply-Chain and Prompt Injection Attacks." *microsoft.com*, 2026. https://www.microsoft.com/
