---
name: osf-auto-refine
description: Orchestrate sequential refine-and-propose cycles for one in-flight OpenSpec change until a clean pass, a core-crossroad pause, or the human says stop. Use when the user says `/osf-auto-refine` or asks to tighten a change across passes without sitting in the middle of each one. Does not archive, apply, or merge.
disable-model-invocation: true
---

# `/osf-auto-refine` — propose ↔ refine loop

This skill is **orchestration only**, the same role class as **`/osf-apply-changes`**. It drives one in-flight change through sequential cycles. The pressure-test pass lives in the **`osf-refine`** Task worker. Proposal shaping stays in this parent, via **`/osf-propose`**.

It does **not** archive, apply, merge, or reconcile living specs. A finished loop leaves an in-flight change plus an **`/osf-explain`** debrief. The human still decides whether to apply.

## Non-negotiable: Task-only refine

- Spawn **`osf-refine` only** via the **Task** tool with **`subagent_type: osf-refine`**.
- Every spawn sets **`model`** to **`composer-2.5`**. If that slug is unavailable, **stop** and tell the human the required profile is **`composer-2.5`**. Do **not** substitute **`composer-2.5-fast`** or another family. Do not start the pass.
- **Do not** read **`.cursor/agents/osf-refine.md`** and replay the pass in this thread. Replaying the agent is not a refine pass.
- **At most one** refine worker for this change in flight. Wait for its reply sheet before spawning another.
- Do not embed a second copy of the pass procedure (ranking rules, per-pass cap, reply-sheet template) in this skill. Point the worker at the change and relay its sheet.

## Resolve scope

Use the named change. If none is named, take the most recently modified non-archived folder under `openspec/changes/` and say which one you picked. Stay on that change for the whole loop.

## Loop

Repeat until a stop condition:

1. **Spawn** one **`osf-refine`** Task. The prompt is self-contained:
   - Repository root (absolute path).
   - Change name.
   - One read-only pass; return the reply sheet; do not edit files; do not run **`/osf-propose`**.
   - **Closed items:** conclusions already written into the change. The reviewer treats them as closed unless a new contradiction appears. Do not re-ask them.
   - **Still open:** core crossroads the human has not answered, listed so the worker does not treat them as settled.
2. **Wait** for the reply sheet.
3. If the sheet is exactly `Nothing here would change what gets built.`, **stop** (see Stop conditions).
4. Otherwise **settle** what the rules below allow by reading and following **`.cursor/skills/osf-propose/SKILL.md`** for this change, then **persist that propose pass** before any next spawn.
5. Only after that propose pass — including its persist — has finished, return to step 1.

Do not run passes in parallel. Do not spawn the next worker while propose is unfinished.

## What the parent may settle without re-asking

Apply these through **`/osf-propose`**, not by hand-editing around that skill:

- **Obvious fixes**, in the sense the refine worker already uses: only one reading survives contact with the code or the living specs, and the other reading is a behavior change nobody asked for. Also accept a fix when implementation, living specs, or the live behavior of a host the change names leaves only one reading.
- **Yes/no decisions** that the change artifacts, living specifications, implementation, live behavior of named targets, the human's stated intent in the conversation, or a prior closed item already pick. Prefer the human's stated direction when a reviewer offers a more elaborate reading.
- Record the conclusion in the propose pass so the next worker sees it as closed. Do not re-ask it on a later pass.

Inspect hosts the change names when the sheet depends on how they actually behave. Do not invent that behavior.

## Core crossroads

A **core crossroad** is a decision where none of those sources pick a side, and the wrong side would change what gets built in a way the human would have to undo.

- Do not guess. Do not unblock it with a reasonable default.
- If other items are still settleable, **continue** proposal shaping on those items. An open crossroad does not block unblocked work.
- When every remaining item depends on one or more core crossroads, **stop the loop**. Present those crossroads and nothing downstream of them. Downstream questions fold under the crossroad; they are not separate decisions.
- Present them in the established numbered yes/no shape so the human can answer `1 yes, 2 no`: bold `**1.)**` lead line, what yes writes, short explanation.
- When the human answers, **resume this same loop**. Do not restart from scratch. Do not re-open items already written into the change. Persist the answers through **`/osf-propose`**, then spawn the next refine worker.

## Persist each propose pass

Every proposal-shaping pass follows **`/osf-propose`** in full, including **`.cursor/skills/persist/SKILL.md`** as that skill requires (commit, and push the current branch per persist). Do not skip commit or push to hurry the next pass. Do not opt out of persist unless the human opted out in the same directive.

The next refine worker starts only after that persist has finished.

## Stop conditions

Stop the loop when any of these is true:

1. A refine worker returns `Nothing here would change what gets built.`
2. The only remaining items are core crossroads, and every unblocked change is already written into the change (pause for the human sheet above).
3. The human says stop.

On a **clean pass**, close by reading and following **`.cursor/skills/osf-explain/SKILL.md`** for this change (whole-change template). There is nothing left to propose on that turn.

On **human stop**, halt. Do not start another pass.

Stopping never continues into archive or apply.

## Explicit bans

This orchestrator MUST NOT:

- Archive the change, run archive, or move it under `openspec/changes/archive/`.
- Reconcile living specs under `openspec/specs/`.
- Invoke apply workers (**`osf-apply-start`**, **`osf-apply-finish`**, **`osf-apply-abort`**) or **`/osf-apply-changes`**.
- Merge branches or request default-branch integration.
- Treat "just archive it" or "just apply it" as a shortcut when the loop ends.

A later human request may start implementation. This orchestrator does not.

## Reference

- Worker: **`.cursor/agents/osf-refine.md`** (Task-only; do not replay).
- Single pass: **`.cursor/skills/osf-refine/SKILL.md`**.
- Settlement: **`.cursor/skills/osf-propose/SKILL.md`** and **`.cursor/skills/persist/SKILL.md`**.
- Close-out: **`.cursor/skills/osf-explain/SKILL.md`**.
- Flow: **`OPENSPEC_FLOW.md`**. Discipline: **`AGENTS.md`**.
