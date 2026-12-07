# Critique Loop

> **Context-isolated Author / Critic quality loops for AI coding and writing agents.**
> Mechanical gates first, ledger-backed adversarial review, stagnation rollback, and 3-strike human escalation — packaged as portable [Agent Skills](https://agentskills.io) (`SKILL.md`).

[한국어 문서 (Korean)](./README.ko.md)

---

## Why Critique Loop?

Most agent self-review prompts fail for predictable reasons:

1. **Shared context bias**: The same thread that wrote a draft remembers its own excuses and rubber-stamps weak output.
2. **Vague feedback**: "Looks good overall, maybe tighten section 2" cannot be mechanically verified or tracked.
3. **Regression during fixes**: Fixing one issue quietly breaks two others, and the agent ships the degraded version.
4. **Silent scope shrinkage**: Agents quietly drop hard requirements just to pass a reviewer's score.

**Critique Loop** fixes these with a strict structural split: **the Author cannot self-certify completion, and the Critic cannot edit the artifact.**

---

## Architecture

```mermaid
flowchart TD
    A["Lock Definition of Done (1 sentence)"] --> B["1. Author builds complete deliverable"]
    B --> C{"Mechanical gate?<br/>(tests / lint / types / run)"}
    C -- Fail --> B
    C -- Pass / N/A --> D["2. Spawn fresh Context-Isolated Critic<br/>(no chat history, no brief, no drafts)"]
    D --> E["3. Critic outputs strict findings<br/>LedgerID | Location | Quote | Reason"]
    E --> F["4. Author verifies each finding<br/>CONFIRMED / REFUTED / UNVERIFIED"]
    F --> G{"CONFIRMED == 0?"}
    G -- Yes --> H["Done: Report final audit & trajectory"]
    G -- No --> I{"Count decreased<br/>& no new regression?"}
    I -- Yes --> B
    I -- No (Stagnation) --> J["Revert edits to prior clean state"]
    J --> K{"Mode?"}
    K -- critique-loop --> L["Halt on 2nd stagnation<br/>(report remaining defects)"]
    K -- critique-loop-goal --> M{"Same finding<br/>confirmed 3x?"}
    M -- No --> N["Switch repair strategy<br/>(Source / Batch / Restructure / Scope)"]
    N --> B
    M -- Yes --> O["Escalate to Human<br/>with 2-3 concrete options"]
```

---

## Core Design Principles

- **Definition of Done First**: Lock a single verifiable sentence preserving the user's exact nouns and scope before generating anything.
- **Mechanical Gates Before LLM Review**: Run tests, typechecks, linters, or schema checks first. Never waste critic rounds on defects a compiler can catch.
- **Strict Context Isolation**: Spawn a clean critic subagent with zero conversation history, zero prior drafts, and zero author rationale. Feed only the Definition of Done, the artifact, the rejection ledger, and mechanical check results.
- **Location-Pinned Findings Only**: Every critique line must follow `LedgerID | Location | Quote | Reason`. Locationless opinions ("feels generic") are discarded immediately.
- **Author Verification Table**: Because adversarial critics can hallucinate defects, the author audits every finding as `CONFIRMED`, `REFUTED` (strictly grounded in the ledger's detection method), or `UNVERIFIED`.
- **Stagnation Rollback**: If a fix fails to reduce `CONFIRMED` violations or introduces a regression, roll back immediately. Never ship a worse revision.

---

## Two Modes

| Feature | `critique-loop` | `critique-loop-goal` |
| --- | --- | --- |
| **Best for** | Fast PR checks, daily docs, specs, drafts | High-stakes deliverables, long autonomous runs |
| **Stopping rule** | Zero `CONFIRMED` findings **or** 2 consecutive stagnations | Zero `CONFIRMED` findings (never stops early on stagnation) |
| **On stagnation** | Revert to clean state; halt after 2x stagnation (1x if ledger is `draft`) | Revert to clean state **and switch repair strategy** (Primary Source → Batch Sweep → Restructure → Scope Downgrade) |
| **Human handoff** | Reports remaining open findings on halt | Escalates **only** when the exact same finding is confirmed 3 times |

---

## Quick Start

### 1. Install the skills

Copy `skills/critique-loop` and `skills/critique-loop-goal` into your agent's skills directory (works with Claude Code, Codex CLI, Cursor, and any `SKILL.md`-compatible agent):

```bash
git clone https://github.com/cnfcpr2-max/critique-loop.git

# Universal Agent Skills path (~/.agents/skills)
mkdir -p ~/.agents/skills
cp -r critique-loop/skills/critique-loop ~/.agents/skills/
cp -r critique-loop/skills/critique-loop-goal ~/.agents/skills/
```

For Korean-language instructions, copy from `skills-ko/` instead of `skills/`.

### 2. Create your Rejection Ledger

Copy the example ledger into your project and customize it with real defects you have rejected before:

```bash
cp critique-loop/examples/rejection-ledger.example.md ./rejection-ledger.md
```

> **Tip**: Keep newly added rules in `status: draft` first (warnings only). Promote a rule to `status: active` only when the same mistake happens twice.

### 3. Invoke in your agent

```text
Audit this PR with $critique-loop using ./rejection-ledger.md
```

```text
Draft the architecture spec and run $critique-loop-goal until confirmed violations hit 0
```

---

## Repository Structure

```text
.
├── skills/
│   ├── critique-loop/SKILL.md        # Base author/critic loop (English)
│   └── critique-loop-goal/SKILL.md   # Goal-driven loop with strategy shift (English)
├── skills-ko/
│   ├── critique-loop/SKILL.md        # Base author/critic loop (Korean)
│   └── critique-loop-goal/SKILL.md   # Goal-driven loop (Korean)
├── examples/
│   └── rejection-ledger.example.md   # Starter rejection ledger template
├── README.md
├── README.ko.md
└── LICENSE
```

---

## Author & License

Created by **Curlyman**. Released under the [MIT License](./LICENSE).
