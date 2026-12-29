# Verification and Acceptance

## Core rule

A phase is not complete because its documents exist, the code compiles, a CI workflow passes or the author reports completion. Completion requires evidence against the approved phase specification and an independent review.

## Required evidence classes

- **Specification:** approved, versioned phase requirements and acceptance criteria.
- **Implementation:** exact commit/PR and changed-file scope, when the phase includes code.
- **Tests:** reproducible test commands, environment, outputs and negative cases.
- **Security:** authorization-boundary tests and relevant threat mitigations.
- **Resources:** measurements on the declared target hardware where applicable.
- **Provenance:** sources, dependency versions, licenses and derivation references.
- **Review:** independent review findings, corrections and explicit acceptance decision.

## Outcome labels

Use precise outcomes: PASS, FAIL, BLOCKED, NOT RUN, or NOT APPLICABLE. A solver's unknown, timeout or unsupported result is not a pass. A neural confidence claim is not verification.

## Phase 0 evidence

- [Phase 0 requirement-to-document traceability](phase-00-traceability.md) maps every requested Phase 0 requirement and invariant.
- [Phase 0 verification plan](phase-00-verification-plan.md) defines documentation checks, runtime negative-test obligations, reproducibility and acceptance evidence.
- [Phase 0 owner decisions](../decisions/phase-00-owner-decisions.md) tracks approval gates.

The Phase 0 specification package is submitted for review. Runtime, isolation, authorization and hardware tests are not run because no implementation exists. The documentation-integrity workflow checks repository structure and roadmap continuity only; it is not Phase 0 acceptance.

## Review process

1. Freeze the reviewed commit SHA and specification version.
2. Map every acceptance criterion to concrete evidence.
3. Inspect the actual changed files and relevant surrounding code/documents.
4. Run or independently inspect reproducible checks; distinguish executed checks from reported checks.
5. Test negative cases, boundaries, failure paths and permission denials.
6. Record findings by severity and exact file/section.
7. Require correction of blocking findings and re-review of the updated commit.
8. Record a final acceptance decision; do not infer it from merge status.

Use [independent-review-template.md](independent-review-template.md) for reviews. Track phase-level state in [phase-status.md](phase-status.md). See [main branch protection](branch-protection.md) for the recommended default-branch policy.
