# Tasks

## 1. Refine Task worker

- [ ] 1.1 Create `.cursor/agents/osf-refine.md` by porting the full pass procedure from `.cursor/skills/osf-refine/SKILL.md` (read-only scope, validation, ranking, reply-sheet format, clean-pass exit line); remove automatic `/osf-propose` handoff; verify the agent text states stop-at-reply-sheet and Task-only invocation
- [ ] 1.2 Document in the agent that each spawn MUST use `model: composer-2.5` and that unavailable slugs require stop-not-substitute; verify the constraint appears in the agent opening section

## 2. Thin refine skill and auto-refine orchestrator

- [ ] 2.1 Rewrite `.cursor/skills/osf-refine/SKILL.md` to spawn-only: Task `subagent_type: osf-refine`, `model: composer-2.5`, relay reply sheet, forbid parent replay of agent steps; verify no duplicate pass procedure remains beyond spawn contract
- [ ] 2.2 Add `.cursor/skills/osf-auto-refine/SKILL.md` with sequential loop (spawn refine → wait → parent `/osf-propose` settlement → repeat), settlement rules, core-crossroad pause, stop conditions, `/osf-explain` close, and explicit bans on archive/apply; verify skill references Task-only refine and persist per propose pass

## 3. Bundle documentation and install propagation

- [ ] 3.1 Update `AGENTS.md` Task-only rule to include `osf-refine` alongside `osf-apply-*`; verify parent-thread replay is forbidden for refine
- [ ] 3.2 Update `OPENSPEC_FLOW.md` capability table with `/osf-refine` (thin) and `/osf-auto-refine` entries; verify narration matches apply-style orchestration split
- [ ] 3.3 Update `.cursor/skills/openspec-flow-install/SKILL.md` rsync inventory for `.cursor/agents/osf-refine.md`, thinned refine skill, and auto-refine skill; verify install doc lists all three paths
- [ ] 3.4 Bump `OPENSPEC_FLOW_VERSION` and add `CHANGELOG.md` entry for refine delegation and auto-refine; verify version monotonicity and changelog mentions breaking refine lane (propose handoff in parent)

## 4. Validation

- [ ] 4.1 Run `npx @fission-ai/openspec@latest validate add-osf-auto-refine --type change` and fix any reported structural issues until it passes
- [ ] 4.2 Smoke-check: manual `/osf-refine` skill text spawns Task only; auto-refine skill text never calls archive or apply; verify by grep for forbidden phrases in new skills

## Explicitly deferred

- Live multi-pass auto-refine acceptance on a real change in CI or a named environment (human-driven dogfood after merge).

## Workflow follow-up

- Archive via `/osf-apply-changes` → `osf-apply-finish` after human approval.