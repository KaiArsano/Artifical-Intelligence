# ADR-0004: Host-Enforced Human Authorization for Consequential Actions

- **Status:** Proposed — owner approval pending
- **Date:** 2026-12-29
- **Related specification:** [Phase 0, Section 8](../specifications/phase-00-master-specification-v1.0.md#8-tool-execution-permissions-and-human-authorization)
- **Related view:** [Tool authorization state machine](../architecture/phase-0-architecture.md#4-tool-authorization-state-machine)

## Context

The master plan requires the user to decide matters that belong to them, including destructive operations, publication, dependencies, external access and consequential third-party actions. It also allows narrow prior pre-authorization for routine operations. A reusable, underspecified approval could otherwise be replayed against a changed action.

## Proposed decision

1. The host classifies every action before execution and binds it to actor, task, target, scope, tool, data, side effects and risk.
2. Read-only operations inside authorized workspaces may proceed under an active workspace capability.
3. File creation/modification may proceed only under exact per-operation approval or a narrow explicit pre-authorization covering operation class and scope.
4. Move/delete, publication, external transmission, third-party communication, access/security changes, credential use, dependency installation, memory deletion/retention changes and other destructive, costly or legally consequential actions require explicit human authorization under the owner's final policy.
5. Approval is bound to an action-plan digest, exact target/destination, actor, task, capability and expiry; single-use by default. Material plan/precondition changes invalidate it.
6. Denied, missing, expired, ambiguous or stale approval blocks execution. Approval cannot be inferred from model output, previous success or retrieved documents.
7. Affected operations are audited without logging secrets. External outcomes that cannot be established are reported as unknown and reconciled before retry.

## Alternatives considered

- One blanket approval for a task: rejected because plan details may change.
- Approval inferred from a neural recommendation or natural-language document: rejected as untrusted.
- Automatic execution after a previous similar operation succeeded: rejected because scope, destination or impact may differ.

## Consequences

- Approval UI/protocol and canonical action digest are required in implementation.
- Host policy must support expiration, revocation, idempotency and precondition revalidation.
- Some automation will pause for human input; this is intentional.
- Exact risk thresholds and permitted pre-authorization classes remain owner decisions.

## Owner approval required

Approve the list of consequential categories, which routine actions may be pre-authorized, expiry/revocation rules, and whether any category always requires per-action approval.

## Verification obligations

Test denial, replay, expiry, changed target/diff/recipient, altered tool, altered data scope, stale preconditions, user cancellation, model-generated approval, and ambiguous external side effects.
