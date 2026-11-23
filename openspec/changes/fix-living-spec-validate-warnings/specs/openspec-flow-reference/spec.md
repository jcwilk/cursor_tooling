# Spec Delta

## REMOVED Requirements

### Requirement: Apply-complete distinct from merge-complete

**Reason:** Requirement body exceeded validator length guidance while stating multiple independent behaviors; behavior is unchanged.

**Migration:** Replaced by **Apply-complete composition**, **Apply-complete worktree gate**, and **Archive-complete scope**.

### Requirement: Finish completes on working branch by default

**Reason:** Requirement body exceeded validator length guidance while mixing working-branch outcomes with default-branch integration rules; behavior is unchanged.

**Migration:** Replaced by **Finish archives on the working branch** and **Finish default excludes default-branch integration**.

## ADDED Requirements

### Requirement: Apply-complete composition

OSF documentation and workers MUST treat archival reconciliation success as distinct from apply-complete when the approved task list includes operational delivery or live verification obligations. Apply-complete MUST require archive-complete plus class-appropriate evidence or authorized override for every non-deferred task.

#### Scenario: Merge without operational proof

- **WHEN** a change archives while non-deferred operational tasks lack evidence or authorized override
- **THEN** OSF MUST NOT describe the apply unit as apply-complete
- **AND** reviewers relying on the task list and debrief MUST be able to see either execution evidence or an abort blocker

### Requirement: Apply-complete worktree gate

OSF documentation and workers MUST treat archival reconciliation success as distinct from apply-complete when uncommitted or untracked worktree changes attributable to the apply unit remain unresolved. OSF MUST NOT describe an apply unit as apply-complete while those leftovers remain.

#### Scenario: Merge with unresolved apply-attributable leftovers

- **WHEN** a change archives while uncommitted or untracked worktree changes attributable to the apply unit remain
- **THEN** OSF MUST NOT describe the apply unit as apply-complete
- **AND** the finish debrief MUST surface those leftovers as unresolved hygiene rather than as an authorized success warning alone

#### Scenario: Unrelated concurrent dirt does not deny apply-complete

- **WHEN** the only remaining worktree dirt is attributed to unrelated concurrent work outside the apply unit
- **AND** operational evidence obligations are otherwise satisfied
- **THEN** OSF MAY describe the apply unit as apply-complete
- **AND** the debrief MUST note the excluded paths so humans can see what was left untouched

### Requirement: Archive-complete scope

Archive-complete MUST mean living behavioral specifications are reconciled on the working branch through OSF archival and MUST NOT require integration into the repository default branch.

#### Scenario: Archive without default-branch integration

- **WHEN** archival reconciliation succeeds on the working branch without default-branch integration
- **THEN** OSF MAY describe the unit as archive-complete
- **AND** MUST NOT require default-branch integration for archive-complete labeling

### Requirement: Finish archives on the working branch

When OSF finish succeeds under default guidance, the finish worker MUST verify the approved change, archive on the working branch, commit the archival result there, and MAY push that branch when push is not waived.

#### Scenario: Default successful finish

- **WHEN** finish runs without an explicit default-branch integration override
- **AND** verification and archival succeed on the working branch
- **THEN** living behavioral specifications are reconciled on the working branch
- **AND** the finish worker pushes only the working branch when remote push is part of the finish directive and not waived

#### Scenario: Finish without remote push

- **WHEN** the finish directive waives remote push
- **THEN** finish MUST still complete archival reconciliation on the working branch
- **AND** MUST NOT treat absence of remote push as failure when archival succeeded locally

### Requirement: Finish default excludes default-branch integration

Default finish MUST NOT check out the repository default branch, merge the working branch into it, or push the default branch unless the initiating human authorized default-branch integration in the same finish directive.

#### Scenario: Explicit default-branch integration

- **WHEN** the initiating human explicitly authorizes default-branch integration in the same finish directive
- **THEN** the finish worker MAY merge the working branch into the default branch and push the default branch
- **AND** MUST record that override in the finish debrief