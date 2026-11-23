# Design

## Context

See `proposal.md` — Why. Today `.cursor/skills/osf-refine/SKILL.md` holds the full pass procedure and auto-handoffs to `/osf-propose` after the human answers. Apply already splits orchestration (`.cursor/skills/osf-apply-changes/SKILL.md`) from workers (`.cursor/agents/osf-apply-*.md`) with Task-only invocation in `AGENTS.md`. Refine has no agent file and no multi-pass orchestrator.

## Goals / Non-Goals

**Goals:**

- One authoritative refine pass procedure in `.cursor/agents/osf-refine.md`, invoked only via Task with `subagent_type: osf-refine`.
- Thin `.cursor/skills/osf-refine/SKILL.md` that spawns the subagent and relays the reply sheet (manual single-pass UX preserved).
- New `.cursor/skills/osf-auto-refine/SKILL.md` that loops: spawn refine → wait → parent runs `/osf-propose` for accepted fixes/decisions → repeat until stop.
- Enforce `model: composer-2.5` on every refine Task; fail closed if slug unavailable.
- Document auto-refine and Task-only refine in `OPENSPEC_FLOW.md`, `AGENTS.md`; propagate via `/openspec-flow-install`; bump bundle version.

**Non-Goals:**

- Changing reply-sheet format, five-item cap, or ranking rules inside a pass (keep existing refine semantics).
- Auto-apply, archive, or default-branch merge.
- Replacing human intent at initial propose time.

## Decisions

### Split agent vs orchestrator (mirror apply)

**Choice:** Move pass mechanics to `osf-refine` agent; keep `/osf-refine` as spawn-only; add `/osf-auto-refine` as parent orchestrator that owns propose handoffs.

**Rationale:** Prevents the reviewer from editing the change it reviews; keeps isolation equivalent to apply workers.

**Alternative:** Leave full pass in skill and only add auto-refine — rejected because parent replay of agent steps remains possible and two copies of the pass would drift.

### Propose handoff moves to parent

**Choice:** Remove automatic `/osf-propose` from the refine worker and agent. The refine subagent ends at the reply sheet. `/osf-refine` (manual) and `/osf-auto-refine` (loop) run propose in the parent after settlement.

**Rationale:** Issue #1: reviewer must not write specs it is reviewing. Auto-refine parent applies obvious fixes and resolved yes/no without re-asking.

### Model slug

**Choice:** Task prompt always sets `model` to `composer-2.5` (slow). Parent checks availability; if missing, stop with explicit message — no silent fallback to fast or other families.

**Rationale:** Issue specifies slow Composer for quality of pressure-test passes.

### Core crossroads

**Choice:** Auto-refine parent continues on unblocked items; when only core crossroads remain, stop and present yes/no sheet; resume same loop after answers without re-opening settled items.

**Rationale:** Matches issue behavior; avoids guessing on decisions that would change what gets built.

### Living spec split

**Choice:** New capability `openspec-change-refinement` for pass and loop behavior; deltas on `openspec-flow-reference` (delegation + lane boundaries) and `openspec-flow-target-sync` (bundle propagation).

## Risks / Trade-offs

- **[Long auto-refine runs]** → Sequential passes only; human can say stop; crossroad pause limits wasted propose work.
- **[Parent over-settlement]** → Spec limits auto-settlement to obvious fixes and sources that already pick a side; core crossroads remain human.
- **[Install drift]** → Delete duplicated pass text from refine skill on apply; install skill rsyncs agent + both skills.

## Migration Plan

1. Add agent and auto-refine skill; thin refine skill (apply).
2. Update bundle docs and install paths; bump `OPENSPEC_FLOW_VERSION`.
3. Consumers upgrade via `/openspec-flow-install`; existing manual `/osf-refine` still works but spawns Task.

Rollback: revert bundle files and restore monolithic refine skill from prior tag.

## Open Questions

- None blocking: issue #1 is explicit on stop conditions, model, and bundle follow-through.