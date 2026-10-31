---
name: osf-refine
description: Pressure-test one OpenSpec change under `openspec/changes/<name>/` against the code and living specs, then return obvious fixes plus a short numbered list of yes/no decisions the human can answer in shorthand. Use when the user says `/osf-refine`, attaches this skill, or asks to comb a proposal for ambiguities, overreach, inconsistencies, or incoherencies. Read-only; hands off to `/osf-propose` once the human settles the list.
disable-model-invocation: true
---

# `/osf-refine` — pressure-test a change, return decisions

One invocation is **one pass**: read the change against reality, rank what would mislead an implementer, hand back a reply sheet. The human answers in shorthand; accepted answers land via **`/osf-propose`**. Expect several passes on the same change.

Usually invoked with nothing but a change name — sometimes not even that. Resolve scope the way **`/osf-explain`** does: named change, else the most recently modified non-archived folder under `openspec/changes/` (say which one you picked).

## Read-only

Never edit, create, or delete files from this skill — including the change folder. The output is conversation. Writes happen in the **`/osf-propose`** turn that follows.

## The pass

Read `proposal.md`, `design.md`, every `specs/<capability>/spec.md`, and `tasks.md`. Then read the **code and living specs** the change claims to describe. An item that cites no artifact is not an item; an item claiming something about current behavior cites a path.

Also run, and surface failures verbatim:

```bash
npx @fission-ai/openspec@latest validate "<name>" --type change
```

Name the artifacts that do not exist yet rather than inventing their contents. Mid-shaping changes with no deltas or tasks are normal input here.

**What counts.** Ambiguity an implementer would resolve by guessing. Overreach — the spec claiming more than the design or the tasks deliver. Contradiction between artifacts, or between an artifact and the code. Requirements that survive archive still demanding a retired world. Not wording nits.

**Rank by the cost of being wrong at apply time.** At most five items. Four bullets describing one undecided scope are one item. **Return the real count** — two material issues means two items. Padding hides the exit condition, which is "nothing here would change what gets built."

## Sorting fixes from decisions

An item is an **obvious fix** when only one reading survives contact with the code or living specs and the alternative is a behavior change nobody asked for. Blind acceptance should be an improvement; if the human has to think, it is a decision.

Everything else is **one yes/no question**. Two decisions in one item means splitting it, or keeping only the one that unblocks the other. When a third path genuinely exists, say so in the explanation — do not turn the lead line into a menu.

## Output

Lead with the fixes as a flat bullet list, nested bullets for evidence and grouping. No numbers. Then numbered decisions.

Each decision is three parts:

1. **Lead line** — a numbered yes/no question in **active voice**, as short as it can be and still be answerable. The question is the whole point; the human should often answer without reading further.
2. **Consequence** — one or two sentences on what yes writes and what stays untouched.
3. **Explanation** — inverted pyramid, so the first sentences usually suffice. Why this is live, what the artifacts currently say, what breaks under the other reading.

Headers make the eye travel too far. Lead lines are bold paragraphs anchored with `**1.)**`, `**2.)**`, and so on. Do not restate the reply grammar beyond the two labels below.

```markdown
Obvious fixes:

- <fix stated as the edit to make>
  - <evidence: artifact, requirement name, or path>
  - <second piece of evidence, or a related requirement folded into this fix>
- <second fix>

**1.)** <Yes/no question in active voice?>

Yes <what it writes>. <What stays as it is.>

<Why it matters. What the artifacts say now. What the other reading costs.>

**2.)** <Yes/no question in active voice?>

Yes <what it writes>.

<Explanation, most important sentence first.>
```

When the pass is clean, say so in a line and skip the scaffolding.

## Reply and handoff

The human answers like `1 yes, 2 no, skip 3`, and objects to fixes by naming them. Bare approval covers the fixes.

**Hand off automatically.** Once every surfaced decision has an answer and no fix is contested, do not ask permission for the next step — read and follow **`.cursor/skills/osf-propose/SKILL.md`**, applying exactly what the human accepted, and dropping anything skipped or refused. Partial answers mean waiting; a request for another pass means running this skill again on the updated change.

## Reference

- `.cursor/skills/osf-propose/SKILL.md` — where accepted outcomes get written
- `.cursor/skills/osf-explain/SKILL.md` — fixed close-out debrief; scope resolution matches
- `OPENSPEC_FLOW.md` → "What a spec actually is" — the bar an item is judged against
