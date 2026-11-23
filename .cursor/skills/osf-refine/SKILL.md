---
name: osf-refine
description: Spawn one read-only refine pass for an OpenSpec change and relay the reply sheet. Use when the user says `/osf-refine`, attaches this skill, or asks for a single pressure-test pass. Does not contain the pass procedure; the Task subagent `osf-refine` does.
disable-model-invocation: true
---

# `/osf-refine` — one pass, spawn only

This skill is **spawn and relay**. It does not contain the pressure-test procedure. One human request is **one** Task.

The pass lives only in **`.cursor/agents/osf-refine.md`**, and that file is **not** run by reading it here. The worker returns a reply sheet and stops. It does not edit the change.

## Non-negotiable: Task-only

- Spawn **`osf-refine` only** via the **Task** tool with **`subagent_type: osf-refine`**.
- Set **`model`** to **`composer-2.5`**. If that slug is not available, **stop** and tell the human the required profile is **`composer-2.5`**. Do not substitute **`composer-2.5-fast`** or any other model without human direction. Do not start the pass.
- **Do not** read **`.cursor/agents/osf-refine.md`** and replay the pass in this thread. Parent-thread replay is not a refine pass.
- Do not copy ranking rules, the reply-sheet template, or the clean-pass procedure into this skill or into a homemade pass. The worker owns that text.
- Wait until the Task returns before treating the pass as done. Do not spawn a second refine worker for the same request.

## Resolve scope

Usually invoked with a change name — sometimes not even that. Use the named change. If none is named, take the most recently modified non-archived folder under `openspec/changes/` and say which one you picked.

## Spawn

Prompt must be **self-contained**:

- Repository root (absolute path).
- Change name.
- Instruction: one read-only pass; return the reply sheet; do not edit files; do not run **`/osf-propose`**.
- Any decisions the human already marked settled, listed as closed.

Then **relay the worker's reply sheet** to the human. Do not paraphrase validation failures or replace the sheet with a summary. If the sheet is the clean-pass line, relay that line.

## After the sheet

This skill does not edit the change. The subagent must not be asked to write artifacts.

When the human later settles the sheet (shorthand such as `1 yes, 2 no`, objections to named fixes, bare approval covering uncontested fixes), proposal shaping is a **parent** **`/osf-propose`** turn — not another copy of the pass, and not work inside the refine worker. Do not start that propose turn before the human has answered. Do not archive, apply, or merge from this skill.

For an unattended multi-pass loop, the human uses **`/osf-auto-refine`** instead of repeating this skill by hand.

## Reference

- Worker: **`.cursor/agents/osf-refine.md`** (Task-only; do not replay).
- Orchestrator: **`.cursor/skills/osf-auto-refine/SKILL.md`**.
- Settlement: **`.cursor/skills/osf-propose/SKILL.md`**.
