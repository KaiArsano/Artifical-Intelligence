# ADR-0001: Symbolic-First Authority and Bounded Neural Consultation

- **Status:** Provisional — Phase 0 specification submitted; owner approval pending
- **Date:** 2026-12-28
- **Updated:** 2026-12-29
- **Source:** Master Architecture and Development Plan, Version 1.1
- **Formalization:** [Phase 0 Master Specification](../specifications/phase-00-master-specification-v1.0.md)

## Context

The project is intended to be a symbolic-first hybrid intelligence system, not a conventional LLM agent. The primary Rust application must retain the complete workflow and authority over rules, memory, tools, permissions, execution and verification.

## Decision direction

Adopt the following as the working architecture direction for Phase 0 formalization:

1. A custom Rust symbolic controller is the primary intelligence and orchestrator.
2. Specialist work is delegated to selected existing native Rust, C or C++ engines when justified.
3. The initial architecture contains one optional text-only neural model: Liquid AI LFM3-1.7B through llama.cpp.
4. Neural output is proposal data only. The model cannot execute commands, access files or MCP independently, administer persistent memory, alter rules or approve its own proposals.
5. Host code and OS controls enforce security and authorization; prompts are not security boundaries.
6. System-owned experiential learning remains on laptop-internal storage by default and is separate from user-owned memory and project artifacts.
7. Phase 0 must complete the permanent technical specification before large-scale implementation.

## Alternatives considered in the source direction

- A conventional model-led tool-using agent: rejected because it would place operational authority in the neural model.
- Multiple general-purpose neural models: outside the initial V1 scope.
- Reimplementing all specialist mathematics and formal methods inside the controller: rejected in favor of selected mature specialist engines.

## Consequences

- The host needs explicit typed interfaces, policy enforcement, bounded delegation, schema validation, auditability and independent verification.
- The system must remain useful when LFM3 or external services are unavailable.
- The one-model restriction, model suitability and resource profile require Phase 0/15 evaluation and actual benchmarking.
- Specialist candidates and library licenses are not pre-approved by this ADR.
- Memory abstraction does not automatically remove confidentiality or intellectual-property restrictions.
- The Phase 0 proposal formalizes memory, action-authorization and engine-admission details in ADR-0002 through ADR-0005; those records are also provisional pending owner approval.

## Review required

The Phase 0 specification now formalizes the interfaces, data models, authority semantics, threat model, resource policy, failure behavior and acceptance tests. The repository owner must review the specification and associated decision register. This ADR becomes Accepted only after that approval and the required independent verification; changes to the direction require a new ADR or a documented superseding revision.
