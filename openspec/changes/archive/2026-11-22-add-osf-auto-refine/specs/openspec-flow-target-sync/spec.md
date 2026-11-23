# Spec Delta

## ADDED Requirements

### Requirement: Consumer propagation includes refine delegation assets

When OSF target synchronization propagates the reference bundle inventory to a consumer under default scope, the synchronized assets MUST include the delegated refine worker, the thin single-pass refine entry skill, and the auto-refine orchestrator skill attributable to OSF change refinement.

#### Scenario: First-time consumer install

- **WHEN** an operator synchronizes OSF integration assets to a consumer that lacks prior refine delegation assets
- **THEN** the consumer MUST receive the refine worker and both refine-related skills as part of the propagated bundle inventory

#### Scenario: Consumer upgrade

- **WHEN** an operator upgrades an existing consumer with default synchronization scope
- **THEN** updates to the refine worker and refine-related skills MUST propagate with the reference bundle version
- **AND** obsolete monolithic refine skill content that duplicated the full pass procedure MUST NOT remain as the authoritative consumer copy after upgrade

#### Scenario: Coexistence with local skills

- **WHEN** the consumer retains non-OSF skills alongside OSF-managed skills
- **THEN** synchronization MUST update only OSF-attributable refine assets
- **AND** MUST NOT delete unrelated local skills under the same subtree