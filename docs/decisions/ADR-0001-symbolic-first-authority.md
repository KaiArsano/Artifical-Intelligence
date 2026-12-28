# ADR-0001: Symbolic-First Authority and Bounded Neural Consultation

- **Status:** Provisional — pending Phase 0 architecture freeze
- **Date:** 2026-12-28
- **Source:** Master Architecture and Development Plan, Version 1.1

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

## Review required

Phase 0 must formalize the interfaces, data models, authority semantics, threat model, resource budgets, failure behavior and acceptance tests. This ADR becomes Accepted only after that review; changes to the direction require a new ADR or a documented superseding revision.
