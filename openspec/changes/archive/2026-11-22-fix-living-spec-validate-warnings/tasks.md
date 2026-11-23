# Tasks

## 1. Living spec Purpose sections

Authorized exception for this change only: apply workers MAY edit **only** each file’s `## Purpose` section below—no other living-spec hand edits (requirement splits merge via archive in §2).

- [x] 1.1 Replace the `## Purpose` placeholder in `openspec/specs/openspec-flow-reference/spec.md` with concise prose (what this capability governs: OSF reference bundle workflow, lanes, apply/finish/refine/debrief norms); verify the section is not `TBD` and is at least 50 characters
- [x] 1.2 Replace the `## Purpose` placeholder in `openspec/specs/openspec-flow-target-sync/spec.md` with concise prose (reference-to-consumer OSF asset propagation and version alignment); verify the section is not `TBD` and is at least 50 characters

## 2. Archive requirement splits

- [x] 2.1 Run `npx @fission-ai/openspec@latest validate fix-living-spec-validate-warnings --type change` and fix structural issues until exit 0
- [x] 2.2 After tasks **1.1** and **1.2** are complete, archive via `osf-apply-finish` so REMOVED/ADDED deltas merge into `openspec/specs/openspec-flow-reference/spec.md`; verify removed headers are gone and five added requirements (with scenarios) are present

## 3. Validation evidence

- [x] 3.1 Run `npx @fission-ai/openspec@latest validate --specs` and confirm no Purpose-placeholder or requirement-length warnings on `openspec-flow-reference` or `openspec-flow-target-sync`; capture command output in finish verification notes
- [x] 3.2 Run `npx @fission-ai/openspec@latest validate --specs --strict` when supported; confirm exit 0 or document only unrelated strict warnings

## Explicitly deferred

None.

## Workflow follow-up

- Archive through `/osf-apply-changes` after approval.