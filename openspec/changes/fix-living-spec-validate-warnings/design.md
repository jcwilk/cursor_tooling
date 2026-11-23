# Design

## Context

See `proposal.md` — Why. Validator output (0-indexed requirements):

- `openspec-flow-reference` and `openspec-flow-target-sync`: `Purpose` still `TBD … Update Purpose after archive`.
- `openspec-flow-reference` `requirements[10]`: **Apply-complete distinct from merge-complete**.
- `openspec-flow-reference` `requirements[22]`: **Finish completes on working branch by default**.

OpenSpec documents that `## Purpose` in a delta applies only when a capability is **created**, so Purpose fixes for existing specs land as direct living-spec edits in apply tasks, then archive merges requirement deltas.

## Goals / Non-Goals

**Goals:**

- Clear Purpose prose (50+ characters, not placeholder) on both capabilities.
- Each resulting requirement body stays within validator length guidance by stating one behavior per header; examples live in scenarios.
- Preserve every existing scenario’s WHEN/THEN meaning (may redistribute scenarios across split headers).

**Non-Goals:**

- Changing apply, finish, refine, or debrief semantics.
- Splitting `add-osf-auto-refine` retroactively or policy for “>10 deltas” archive hints.
- Bumping `OPENSPEC_FLOW_VERSION`.

## Decisions

### Purpose via apply task, requirements via delta

**Choice:** `tasks.md` includes explicit Purpose replacement on the two living spec files; change folder carries REMOVED/ADDED (and scenario carry-over) for the two split requirements only.

**Rationale:** Matches OpenSpec validator messaging and OSF discipline (living specs change through approved apply + archive).

**Apply authorization:** Tasks 1.1–1.2 are an explicit, change-scoped exception to default “no hand edits under `openspec/specs/`” in apply agents: workers MAY edit **only** the `## Purpose` section in the two named living spec files for this change. Requirement reconciliation for splits remains archive-only via task 2.2.

### Split strategy

**Choice:** REMOVED the two long requirements with migration notes; ADDED shorter replacements that own the same scenarios (copy scenario blocks verbatim unless a trivial header tweak helps cohesion).

**Alternative:** MODIFIED in place with trimmed bodies — rejected because multiple distinct behaviors are packed in one paragraph today; split clarifies review.

### Finish split shape

**Choice:** Two ADDED requirements: (1) working-branch archive, commit, optional push; (2) default prohibition on default-branch integration unless same-message authorization. The three scenarios from **Finish completes on working branch by default** map to these two headers (default successful finish and finish without remote push on the first; explicit default-branch integration on the second).

### Apply-complete split shape

**Choice:** Three ADDED requirements: **Apply-complete composition** (archive-complete plus operational evidence; carries **Merge without operational proof**), **Apply-complete worktree gate** (the two worktree scenarios from the removed requirement), **Archive-complete scope** (short definition plus new **Archive without default-branch integration** derived from former body text—not a fourth split header).

## Risks / Trade-offs

- **[Scenario mis-attachment]** → Copy scenarios verbatim from living spec; validate before archive.
- **[Purpose/edit ordering]** → Apply Purpose edits in the same apply unit before `osf-apply-finish` archive so one reconciled tree lands.

## Migration Plan

Single apply run on the **working branch already chosen when apply is invoked** (default: current branch): complete Purpose tasks, then archive this change on that branch; verify with `validate --specs` per tasks §3.

## Open Questions

None.