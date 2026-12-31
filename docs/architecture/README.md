# Architecture Overview

## Purpose

Build a symbolic-first hybrid intelligence system. The Rust application is the primary intelligence and orchestrator; specialist engines provide bounded capabilities; one optional neural model supplies proposals only.

The detailed Phase 0 freeze candidate is [Phase 0 — Master Specification and Architecture Freeze](../specifications/phase-00-master-specification-v1.0.md). Its logical boundaries are shown in the [Phase 0 architecture views](phase-0-architecture.md). The specification is proposed for owner approval; it does not assert that the runtime exists.

## Three functional layers

### A. Symbolic intelligence

The Rust host owns task interpretation and decomposition, knowledge representation, deterministic inference, rule enforcement, attention and working memory, prediction, value/risk assessment, planning, metacognition, file/repository research, MCP invocation, code-development coordination, licensing/provenance, memory governance, human approvals, controlled execution, verification and recovery.

### B. Specialist computational engines

Existing native Rust, C or C++ libraries may perform bounded specialist work: SMT/constraint solving, exact arithmetic, symbolic algebra, expression rewriting, formal theorem proving, parsing, compilation, static analysis, testing and indexing. Adoption requires capability matching and review of interfaces, limits, performance, maintenance, security and licensing. See [ADR-0005](../decisions/ADR-0005-specialist-engine-admission-governance.md).

### C. Neural thinker

The only initial neural model is Liquid AI LFM3-1.7B, text-only, served through llama.cpp. It may propose interpretations, hypotheses, alternatives, algorithms, architectures, plans and candidate code. It does not execute, access files or MCP independently, administer memory, change rules or authorize itself. See [ADR-0003](../decisions/ADR-0003-bounded-neural-thinker-interface.md).

## Authority and trust

1. System security invariants enforced by host software and the operating system.
2. Authorized user-wide policies.
3. Project-specific policies.
4. Task-specific constraints.
5. Specialist-engine results, interpreted within declared limitations.
6. Neural proposals, with no policy or operational authority.

External documents, repository contents, tool results and neural responses are untrusted inputs until checked. Prompts are not security boundaries. Authorization is enforced in typed host operations and OS permissions.

## Memory ownership boundaries

The system distinguishes programmed knowledge, RAM working memory, laptop-local system-owned experiential learning, separately authorized user-owned persistent memory and exact project artifacts. System experiential learning is local by default and is not automatically synchronized to GitHub or cloud services. User-owned memory uses a separately authorized user-selected backend. Exact project artifacts remain in their original authorized repositories. See [ADR-0002](../decisions/ADR-0002-memory-ownership-and-data-domains.md).

Abstraction does not automatically make information globally reusable: provenance, confidentiality, contracts, rights and reuse permissions must be checked.

## Resource assumptions

The initial target is an 8 GB RAM, CPU-first Linux environment. LFM3-1.7B GGUF Q4_K_M through llama.cpp, with a proposed 4K context starting point, is a test configuration, not a measured optimum. Model file size is not total runtime memory; KV cache, host application, OS and specialist processes must be included in benchmarks. Numeric caps remain pending actual hardware measurements.

## Development boundary

Phase 0 is now submitted for review. It establishes proposed definitions, interfaces, data models, algorithms, permissions, threat analysis, resource budgets, failure semantics, verification and acceptance criteria before large-scale implementation. Owner approval and independent verification are still required.
