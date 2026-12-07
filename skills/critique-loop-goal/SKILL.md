---
name: critique-loop-goal
description: Goal-driven variant of critique-loop. Iterates author -> context-isolated critic until confirmed violations reach zero. Instead of halting on stagnation, rolls back regressions, switches repair strategies, and escalates to the human only when the exact same finding is confirmed three times.
---

# Critique Loop — Goal Mode

Shares the exact Author / Context-Isolated Critic separation of [critique-loop](../critique-loop/SKILL.md). The sole difference is the stopping rule: standard mode stops on stagnation, whereas **Goal Mode** switches repair strategy on stagnation to reach **zero confirmed violations**, handing off to the user only when the exact same violation is confirmed three times.

## Inherited from Base Critique Loop

Read `../critique-loop/SKILL.md` first and follow all baseline rules unchanged:
- Lock the Definition of Done sentence before starting.
- Step 1 (Author + mechanical checks first).
- Step 2 (Fresh, context-isolated critic — cross-vendor model preferred when available; inputs limited to Definition of Done, full artifact, rejection ledger, project lessons, and mechanical check results).
- Step 3 (Strict `LedgerID | Location | Quote | Reason` output; discard locationless remarks).
- Step 4 (Author verification table: `CONFIRMED` / `REFUTED` / `UNVERIFIED`; fix only `CONFIRMED`).
- Ledger lifecycle (`draft` items are warnings, not blockers) and anti-patterns.

## Replaces Step 5 — Iterate Until Zero Violations

- **Exit condition:** A round where a fresh, context-isolated critic outputs `"No violations"`. Rounds with only `draft` warnings or ledger candidates also count as passed (fix candidates when convenient, but do not treat them as blocking gates).
- **Fresh critic every round:** Never reuse a prior critic session. Record the `CONFIRMED` count each round (e.g., `3 -> 2 -> 1 -> 0`).
- **Sweep per defect class:** Whenever fixing a confirmed item, search the entire artifact for the same defect class and fix every instance together. Verify that edits actually landed on disk (re-read or grep the modified strings).

### On Stagnation — Roll Back and Switch Strategy

**Stagnation** occurs when the `CONFIRMED` count fails to drop, or when a new `CONFIRMED` violation is introduced by your latest edit.

1. **Revert** the latest round's edits and restore the previous clean version (never carry a regression forward).
2. **Switch strategy.** Do not repeat the same repair approach. Choose an unused strategy from the list below and record which one you applied:
   - **Return to primary sources:** Stop polishing wording; re-read the original user requirements, decision logs, or source data and transfer exact conditions and exceptions verbatim.
   - **Batch sweep by class:** Enumerate every occurrence of the defect class across the whole artifact and fix them in one systematic pass.
   - **Restructure:** If patching one sentence conflicts with another rule, redesign the section's structure (ordering, ownership, condition table, or module boundary).
   - **Downgrade scope / mark uncertainty:** Remove unsupported claims or explicitly mark them `[UNVERIFIED]` / `[PROPOSAL]` instead of presenting guesses as facts.
3. If a newly surfaced `CONFIRMED` item was a pre-existing defect unrelated to your latest edit, do not count it as stagnation — fix it normally.

### On 3-Strike Same Finding — Escalate to the Human

A **same finding** has the same `LedgerID` and points to the same underlying defect at the same location (even if phrased slightly differently). If it is `CONFIRMED` across three separate rounds, stop editing that item and ask the user. You may still fix unrelated findings, but never declare `"Passed"` while a 3-strike item remains open.

Include all three items in the escalation prompt:
- The exact finding (`LedgerID | Location | Quote | Reason`)
- The three strategies attempted and what each produced
- 2-3 concrete options with a recommended default (e.g., align strictly to primary source / accept as `REFUTED` with a one-line rationale / adjust the Definition of Done or scope)

Record the user's answer verbatim and persist it if it constitutes a project decision.

## Report

- On pass: present the final critic output, the author verification table, the per-round `CONFIRMED` trajectory, and any stagnation strategies used.
- On 3-strike escalation: present the remaining findings, the trajectory, and the structured question — and **do not** mark the run as passed.
- If the critic ran on the same model family as the author, explicitly note `"same-vendor critique"`.
