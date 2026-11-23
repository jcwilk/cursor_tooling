# openspec-change-refinement Specification

## Purpose

Governs read-only pressure-testing of in-flight OpenSpec changes, delegated refine execution, and optional automated multi-pass refinement through proposal shaping—without apply or archival reconciliation.

## Requirements

### Requirement: Single refine pass is read-only on change artifacts

When OSF performs one refine pass on an in-flight change, the pass MUST NOT create, edit, move, or delete files under that change folder or reconciled behavioral specifications.

#### Scenario: Pass completes with findings

- **WHEN** a refine pass finishes with obvious fixes or numbered decisions
- **THEN** durable change content MUST remain unchanged by that pass
- **AND** settlement MUST occur only through a separate proposal-shaping turn

### Requirement: Refine pass returns a bounded reply sheet

A refine pass MUST validate the change, surface structural validation failures to the human, and return at most five ranked apply-time items plus unnumbered obvious fixes, using the established reply-sheet shape for this bundle.

#### Scenario: Material issues present

- **WHEN** a refine pass finds ambiguity, overreach, contradiction, or spec-quality problems that would change what gets built
- **THEN** the pass MUST return obvious fixes and numbered yes-or-no decisions within the established per-pass item cap
- **AND** MUST NOT persist artifact edits

#### Scenario: Clean pass

- **WHEN** a refine pass finds nothing that would change what gets built
- **THEN** the pass MUST state that explicitly using the bundle’s agreed clean-pass wording
- **AND** MUST omit numbered decisions

### Requirement: Refine execution uses delegated workers only

OSF refine pass work that embodies the full pressure-test procedure MUST run only through OSF’s delegated Task-compatible refine worker. Conversational replay of the refine worker definition in the parent thread MUST NOT satisfy refine execution.

#### Scenario: Parent asked for one refine pass

- **WHEN** a human or orchestrator requests a refine pass on a named change
- **THEN** execution MUST spawn exactly one delegated refine worker and wait for its reply sheet
- **AND** MUST NOT inline the refine procedure in the parent thread

#### Scenario: Manual single-pass entry point

- **WHEN** a human invokes the thin refine entry skill for one pass
- **THEN** that skill MUST only spawn the delegated refine worker and relay the reply sheet
- **AND** MUST NOT embed a second copy of the full pass procedure

### Requirement: Refine worker stops at the reply sheet

The delegated refine worker MUST return the reply sheet and MUST NOT invoke proposal shaping or mutate repository files.

#### Scenario: Worker completes

- **WHEN** a delegated refine worker finishes its pass
- **THEN** its durable output MUST be the reply sheet in conversation
- **AND** proposal shaping MUST be attributable to the parent or auto-refine orchestrator, not the refine worker

### Requirement: Refine worker uses designated slow inference

Each delegated refine worker invocation MUST request the bundle-designated slow Composer inference profile. If that profile is unavailable, the spawner MUST stop and report unavailability rather than substituting a different profile without human direction.

#### Scenario: Designated profile available

- **WHEN** a spawner starts a refine worker and the designated profile is available
- **THEN** the worker MUST run under that profile

#### Scenario: Designated profile missing

- **WHEN** the designated profile cannot be selected
- **THEN** the spawner MUST NOT start the pass with an unapproved substitute
- **AND** MUST inform the human which profile was required

### Requirement: Auto-refine runs sequential propose-refine cycles

When OSF auto-refine orchestration is active for a change, each cycle MUST spawn one refine worker, wait for its reply sheet, then run proposal shaping for accepted settlement before starting another refine worker.

#### Scenario: Mid-loop with open items

- **WHEN** a refine reply sheet lists fixes or decisions not yet settled into artifacts
- **THEN** the orchestrator MUST settle via proposal shaping what sources allow
- **AND** MUST spawn the next refine worker only after that propose pass completes

#### Scenario: Parallel passes forbidden

- **WHEN** auto-refine orchestration is driving a change
- **THEN** at most one refine worker for that change MAY be in flight
- **AND** the orchestrator MUST wait for completion before the next spawn

### Requirement: Auto-refine prompts carry settled context

Each refine worker prompt under auto-refine MUST be self-contained with repository context, the target change identity, and decisions already closed so reviewers do not re-open them.

#### Scenario: Second and later passes

- **WHEN** auto-refine starts another refine pass after a propose update
- **THEN** the prompt MUST list conclusions already written into the change
- **AND** the reviewer MUST treat those items as closed unless new contradiction appears

### Requirement: Orchestrator may settle without re-asking when sources agree

The auto-refine parent MAY apply obvious fixes and yes-or-no answers when the change artifacts, living specifications, implementation, live behavior of named targets, conversation intent, or prior closed items already determine one side—and MUST record conclusions through proposal shaping.

#### Scenario: Obvious fix

- **WHEN** only one reading survives contact with implementation or living specs and the alternative is unsolicited behavior change
- **THEN** the orchestrator MAY apply that fix through proposal shaping without a human re-answer

#### Scenario: Already-decided yes-or-no

- **WHEN** a numbered decision’s answer is already determined by the sources above
- **THEN** the orchestrator MUST NOT re-ask on a later pass
- **AND** MUST persist the conclusion through proposal shaping

### Requirement: Core crossroads require human answers

When a decision is a core crossroad—no agreeing source picks a side and the wrong choice would change what gets built in a way the human would undo—the orchestrator MUST NOT guess or apply a default.

#### Scenario: Partial progress with open crossroad

- **WHEN** a crossroad remains open but other items are settleable
- **THEN** the orchestrator MUST continue proposal shaping on unblocked items
- **AND** MUST NOT block unblocked work solely because a crossroad is open

#### Scenario: Only crossroads remain

- **WHEN** every remaining item depends on one or more core crossroads
- **THEN** the orchestrator MUST stop the loop
- **AND** MUST present those crossroads using the established numbered yes-or-no reply format
- **AND** downstream questions MUST be folded under the crossroad rather than listed separately

#### Scenario: Human answers crossroads

- **WHEN** the human answers the crossroad sheet
- **THEN** the orchestrator MUST resume the same loop without restarting from scratch
- **AND** MUST NOT re-open items already written into the change

### Requirement: Auto-refine stop conditions

Auto-refine orchestration MUST stop when a refine pass reports nothing left that would change what gets built, when only core crossroads block further autonomous progress and unblocked work is already in the change, or when the human directs stop.

#### Scenario: Clean refine pass

- **WHEN** a refine worker returns the clean-pass wording
- **THEN** auto-refine MUST stop
- **AND** MUST close with a whole-change explain debrief

#### Scenario: Human stop

- **WHEN** the human directs stop during auto-refine
- **THEN** orchestration MUST halt without archive or apply

### Requirement: Auto-refine excludes apply and archive

Auto-refine orchestration MUST NOT archive approved changes, reconcile living behavioral specifications, invoke apply workers, or merge branches.

#### Scenario: Loop completes successfully

- **WHEN** auto-refine stops after a clean pass
- **THEN** the change MUST remain an in-flight proposal until the human separately approves apply
- **AND** living specs MUST remain unchanged by auto-refine itself

### Requirement: Auto-refine persists each propose pass

Each proposal-shaping pass triggered by auto-refine MUST follow the same persist discipline as standalone proposal shaping for that bundle, without skipping commit or push steps that proposal shaping normally performs.

#### Scenario: Mid-loop artifact update

- **WHEN** auto-refine completes a propose pass that updates change artifacts
- **THEN** those updates MUST be persisted under normal propose rules before the next refine worker starts
