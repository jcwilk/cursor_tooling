# Spec Delta

## ADDED Requirements

### Requirement: Dedicated execution modality for OSF refine lifecycle

OSF MUST designate a delegated Task-compatible pathway for the full refine pressure-test procedure so high-impact review work is not satisfied by conversational replay of refine agent guidance in the parent thread.

#### Scenario: Mandatory refine delegation

- **WHEN** OSF documentation assigns refine pass responsibilities that embody the full pressure-test procedure
- **THEN** those responsibilities MUST mandate execution through OSF’s delegated refine worker
- **AND** parent-thread replay of refine agent narratives MUST NOT count as a refine pass

#### Scenario: Apply delegation unchanged

- **WHEN** OSF assigns apply, finish, or abort responsibilities
- **THEN** existing apply delegation rules MUST continue to govern those roles independently of refine delegation

### Requirement: Auto-refine orchestration lane boundaries

When a worker is tasked solely with OSF auto-refine orchestration, the worker MUST drive sequential refine-and-propose cycles for one in-flight change, MUST treat only proposal shaping and orchestration conversation as writable outcomes for refine settlement, and MUST NOT archive, apply, or reconcile living behavioral specifications during that turn.

#### Scenario: Successful auto-refine completion

- **WHEN** auto-refine stops after a clean refine pass
- **THEN** the durable repository outcome MUST be updated change artifacts from proposal passes and bundle conversation
- **AND** archival reconciliation MUST NOT occur without a separate apply-finish directive

#### Scenario: Crossroad pause

- **WHEN** auto-refine stops because only core crossroads remain
- **THEN** the worker MUST present crossroads to the human in conversation
- **AND** MUST NOT archive or apply while waiting for answers