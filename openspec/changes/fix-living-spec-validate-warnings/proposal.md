# Proposal

## Why

After archiving `add-osf-auto-refine`, `openspec validate --specs` passes but reports four hygiene warnings: placeholder **Purpose** sections on two mature capabilities and two **openspec-flow-reference** requirements whose normative text exceeds the 500-character guidance. These warnings clutter finish debriefs and fail `--strict` validation if we adopt it later. The behavior is already right; the living specs need editorial reconciliation.

## What Changes

- Replace **Purpose** placeholders on **openspec-flow-reference** and **openspec-flow-target-sync** with concise capability descriptions (living spec edit during apply—delta `## Purpose` does not apply to existing capabilities per OpenSpec tooling).
- **Split without behavior change** two long requirements on **openspec-flow-reference**:
  - `Apply-complete distinct from merge-complete` → several shorter requirements that preserve existing scenarios.
  - `Finish completes on working branch by default` → shorter requirements that preserve existing scenarios.
- Re-run `openspec validate --specs` (and `--strict` if available) as apply evidence.

No bundle version bump, skill edits, or process changes unless a task discovers doc drift.

## Capabilities

### New Capabilities

- (none)

### Modified Capabilities

- `openspec-flow-reference`: Split two oversized requirements into shorter siblings; scenarios and externally visible behavior unchanged.
- `openspec-flow-target-sync`: Purpose text only (living-spec edit during apply; no requirement delta).

## Impact

- `openspec/specs/openspec-flow-reference/spec.md` — Purpose text + requirement structure (via archive deltas and explicit Purpose task)
- `openspec/specs/openspec-flow-target-sync/spec.md` — Purpose text only (explicit task; no requirement delta)