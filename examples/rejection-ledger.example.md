---
title: Rejection Ledger Example
status: active # Use "draft" while incubating rules (draft violations warn instead of blocking)
---

# Rejection Ledger

A living list of defects the user has explicitly rejected in past work.
Promote a candidate rule to `active` only after the same rejection occurs **twice**.

---

## R-01: Unverified claims stated as facts
- **status**: active
- **Applies to**: docs, plans, research, PR descriptions
- **Rule**: Never present inferred, assumed, or unchecked statements as verified facts.
- **Detection method**: Check whether every factual claim, metric, or status statement cites a file, command output, URL, or explicit user quote. Flag any claim lacking a concrete source or an explicit `[UNVERIFIED]` / `[PROPOSAL]` label.

## R-02: Scope shrinkage to pass review
- **status**: active
- **Applies to**: code, specs, plans
- **Rule**: Do not silently drop edge cases, requirements, or deliverables from the Definition of Done sentence to make the review easier.
- **Detection method**: Compare every noun and condition in the locked Definition of Done sentence against the deliverable. Flag any omitted requirement or unapproved downgrade.

## R-03: Partial fixes for a recurring defect class
- **status**: active
- **Applies to**: code, configs, docs
- **Rule**: When a pattern defect is identified in one spot, check and fix all sibling occurrences across the deliverable.
- **Detection method**: Search the deliverable for structurally identical occurrences of a fixed pattern. Flag remaining unfixed instances.

## R-04: Placeholder or skeleton output submitted as done
- **status**: draft
- **Applies to**: all
- **Rule**: Do not submit `TODO`, `TBD`, option menus, or "rough draft to polish later" as a final deliverable.
- **Detection method**: Scan for `TODO`, `TBD`, `placeholder`, or unfinished bullet stubs where concrete content is expected.
