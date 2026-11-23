# Proposal

Refs GitHub issue [#1](https://github.com/jcwilk/cursor_tooling/issues/1).

## Why

Shaping a change still needs a human for intent, but the review-and-tighten loop afterward does not. Today `/osf-refine` runs as a full skill in the parent thread one pass at a time; the human must answer, re-invoke propose, and start the next pass manually. Real changes often need many passes. The human should not sit in the middle of every one.

The working loop is: propose captures intent → one read-only refine pass returns a reply sheet → the parent settles what it can from artifacts, code, live behavior, and stated intent via another propose pass → repeat until a pass reports nothing left that would change what gets built. Apply already splits orchestration (`/osf-apply-changes`) from the Task worker (`osf-apply-start`); refine should follow the same pattern.

## What Changes

- **BREAKING (refine lane):** The full refine pass procedure moves into a Task subagent (`osf-refine`). The parent MUST NOT read the agent definition and replay the pass in conversation. The refine subagent returns only the reply sheet; it does not edit the change or run proposal shaping.
- **Thin `/osf-refine` skill:** Retained for humans who want a single pass. It only spawns the `osf-refine` subagent and relays the sheet—no second copy of the pass procedure.
- **New `/osf-auto-refine` skill:** Orchestrator (same role class as `/osf-apply-changes`) driving the propose ↔ refine loop until a stop condition. Does not archive, apply, or merge.
- **Model constraint:** Every refine Task spawn uses the designated slow Composer 2.5 model slug; if unavailable, stop and report—do not substitute a faster or different family without human direction.
- **Bundle follow-through:** Add entries to `OPENSPEC_FLOW.md` and Task-only discipline in `AGENTS.md`; propagate agent, thin refine skill, and auto-refine skill via `/openspec-flow-install`; bump `OPENSPEC_FLOW_VERSION` and `CHANGELOG.md`.
- **Out of scope:** Reply-sheet format, per-pass item cap, and single-pass ranking rules stay as today. No auto-apply; the loop ends at a settled change and `/osf-explain`.

## Capabilities

### New Capabilities

- `openspec-change-refinement`: Normative behavior for a single read-only refine pass, delegated refine execution, parent settlement rules, core-crossroad handling, and the auto-refine orchestration loop through proposal shaping (without apply or archive).

### Modified Capabilities

- `openspec-flow-reference`: Extend OSF delegated-execution and explore-like read-only lane rules to cover refine and auto-refine orchestration boundaries (Task-only refine worker; orchestrator does not archive or apply).
- `openspec-flow-target-sync`: Consumer propagation includes the refine Task agent, thinned refine skill, and auto-refine orchestrator skill as part of the OSF bundle inventory.

## Impact

- `.cursor/agents/osf-refine.md` (new Task worker)
- `.cursor/skills/osf-refine/SKILL.md` (thinned to spawn-only)
- `.cursor/skills/osf-auto-refine/SKILL.md` (new orchestrator)
- `AGENTS.md`, `OPENSPEC_FLOW.md`, `OPENSPEC_FLOW_VERSION`, `CHANGELOG.md`
- `.cursor/skills/openspec-flow-install/SKILL.md` (rsync paths)
- Living specs via archive: `openspec-change-refinement`, `openspec-flow-reference`, `openspec-flow-target-sync`