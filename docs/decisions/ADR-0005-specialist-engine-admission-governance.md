# ADR-0005: Capability- and Evidence-Based Specialist-Engine Admission

- **Status:** Proposed — owner approval pending
- **Date:** 2026-12-29
- **Related specification:** [Phase 0, Section 7](../specifications/phase-00-master-specification-v1.0.md#7-specialist-engine-registry-and-governance)

## Context

The master plan identifies a set of possible Rust, C and C++ specialist libraries. Their presence in a plan does not establish capability fit, safety, compatibility, resource suitability, maintenance or license compatibility.

## Proposed decision

1. Every engine begins as a candidate and is unusable by ordinary tasks until admitted as approved.
2. Admission requires documented capability, typed schemas, result semantics, version/provenance, dependency and license review, maintenance/security review, target resource evidence, isolation profile and reproducible tests.
3. The host invokes an engine only through a bounded adapter with explicit capability, timeout, cancellation, input/output limits and audit provenance.
4. Engine outputs are untrusted evidence. The host validates translation, status semantics, output and postconditions.
5. Z3 is the first candidate to evaluate. FLINT, SymEngine, egg and Isabelle remain candidates; this ADR does not approve any package or version.
6. Dependency upgrades and changes of build flags or transitive dependencies trigger impact review.

## Alternatives considered

- Approve all named candidates as a bundle: rejected because capabilities, licenses and resource profiles differ.
- Trust an engine's result without checking the input translation: rejected because a correct answer to the wrong formalization is not a correct task result.
- Run all engines concurrently: rejected until target resource evidence demonstrates safety.

## Consequences

- An engine registry and evidence package are prerequisites for integration.
- Engine evaluation adds time but prevents unreviewed dependencies and false certainty.
- Version, license and platform compatibility must be revisited during the phase that actually adopts an engine.

## Owner approval required

Confirm the registry lifecycle, admission gates and any engine-specific approval authority. Decide Z3's exact version/build only in its integration phase.

## Verification obligations

Test unapproved-engine invocation denial; malformed and oversized inputs; timeout/cancel; result status preservation; version mismatch; license/provenance records; resource ceilings; known-answer and adversarial workloads.
