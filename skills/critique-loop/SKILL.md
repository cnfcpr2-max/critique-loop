---
name: critique-loop
description: Enforce author/critic separation on any deliverable. A context-isolated critic audits the finished output against a user-maintained rejection ledger, citing exact rule IDs and locations, and iterates author-fix -> critic-review until violations drop to zero or stagnation stops the loop. Use for code PRs, design docs, specs, plans, and content.
---

# Critique Loop

Separate the **Author** from a **Context-Isolated Critic** to drive deliverables to a verifiable standard. The critic reads your rejection ledger and flags concrete violations with exact locations. The author can never self-certify completion, and the critic can never edit the artifact.

- **Rejection ledger path**: Configure a ledger file in your workspace (e.g. `./rejection-ledger.md` or `docs/rejection-ledger.md`; see `examples/rejection-ledger.example.md`).
- If project-specific lessons or post-mortems exist, include them in the critic's input alongside the ledger.

## Before Starting — Lock the Definition of Done

Before creating anything, write a single sentence stating **"Done means `<what>` is in `<which verifiable state>`"** and show it to the user. Preserve the user's original scope and nouns verbatim. Do not start work without this sentence. Every downstream judgment uses this sentence as the baseline.

## Procedure

1. **Author.** Produce a complete deliverable. Candidate lists, option matrices, or "rough drafts to polish later" do not count as deliverables.
   **Run mechanical checks first.** For code: tests, typecheck, lint, execution. For data: schema validation and reproducibility. For automation: actual run output. If mechanical checks fail, fix them before calling the critic. Mechanical checks do not count as critique rounds. Only artifacts that pass mechanical gates move to step 2. For prose, specs, or plans without mechanical checks, the rejection ledger is the gate.

2. **Invoke the Critic.** Spawn a fresh subagent that inherits **no parent conversation context** (e.g., Codex `spawn_agent` with `fork_turns: "none"`, or a fresh clean thread/subagent). Provide **only**:
   - The locked Definition of Done sentence
   - The full current deliverable
   - The full rejection ledger (plus any project-specific lessons doc)
   - If available, paths to 2-3 previously rejected examples and 2-3 accepted examples
   - Mechanical check results (e.g., passing test list) so the critic does not re-litigate already verified facts

   **Withhold**: the original brief, this conversation, earlier drafts, the author's reasoning, and prior critique outputs.
   The critic reads alone — no child subagents, no web search, no external tools. It must be a single accountable review based strictly on the artifact and ledger.

3. **Critic Output Format.** Every finding must follow:
   `LedgerID | Location | Quote | Reason`
   - `Location` matches the artifact type: `file:line`, function name, section heading, slide number, or sentence.
   - Findings without a concrete location are invalid and discarded.
   - Do not accept numeric scores, generic summaries, or rewrite suggestions.
   - If there are no violations, output `"No violations"` plus the list of ledger items checked.
   - The critic must never edit the ledger or invent new rules. Given the same artifact and ledger, the verdict should be deterministic.

4. **Author Verification.** Because the critic is instructed to be adversarial, it may fabricate or exaggerate issues. Check each finding against the artifact and label it as one of three states:
   - `CONFIRMED` — genuine violation of the cited rule.
   - `REFUTED` — does not violate the rule's stated detection method (include a one-line reason).
   - `UNVERIFIED` — plausible, but cannot be verified right now (state in one line what evidence is needed).

   Fix **only** `CONFIRMED` findings. `REFUTED` must be grounded strictly in the ledger's detection method — `"that was intentional"` or `"it was in the brief"` is not a valid refutation.

5. **Iterate.** If any `CONFIRMED` items remain, revise the artifact and send it to a fresh critic. Track the `CONFIRMED` count per round. There is no arbitrary round cap; the loop stops on **stagnation**:
   - If the `CONFIRMED` count strictly decreases, continue.
   - If the count does not decrease, or a new `CONFIRMED` violation appears that did not exist in the previous round, **revert this round's edits** and restore the previous artifact. Two consecutive stagnations stop the loop. Never ship a regression introduced while fixing.
   - If the exact same violation is `CONFIRMED` two rounds in a row, the author is only rephrasing — stop the loop.
   - While the ledger is in `status: draft`, stop after **one** stagnation so the author does not overfit to a thin rubric.

6. **Report.**
   - On pass: show the final critic output, the author verification table, and the per-round `CONFIRMED` count trajectory (e.g., `3 -> 2 -> 1 -> 0`).
   - On stagnation stop: show the remaining `CONFIRMED` and `UNVERIFIED` items alongside the trajectory, and **do not** label the result as passed.
   - If all findings are validly `REFUTED`, `"Critic found no valid defects"` is a legitimate passing outcome.

## Ledger Lifecycle

- When the ledger (or a rule) has `status: draft`, treat violations of draft items as **warnings**, not failure gates. Only `active` rules block completion.
- If the critic discovers a defect not covered by the ledger, report it separately under **"Ledger Candidates"**. Never write directly to the ledger; promote a candidate only when the user rejects the same pattern a second time.

## Anti-Patterns (Never Do)

- Never shrink or water down the user's requirements just to satisfy the critic. The Definition of Done sentence is the invariant.
- Never treat multi-model debate or consensus as verification. Keep a strict adversarial split: one builds, an isolated other audits.
- Never re-prompt the critic when it gives vague, locationless feedback (e.g., "feels generic overall") — discard that item instead.
