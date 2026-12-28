# Architecture Overview

## Purpose

Build a symbolic-first hybrid intelligence system. The Rust application is the primary intelligence and orchestrator; specialist engines provide bounded capabilities; one optional neural model supplies proposals only.

## Three functional layers

### A. Symbolic intelligence

The Rust host owns task interpretation and decomposition, knowledge representation, deterministic inference, rule enforcement, attention and working memory, prediction, value/risk assessment, planning, metacognition, file/repository research, MCP invocation, code-development coordination, licensing/provenance, memory governance, human approvals, controlled execution, verification and recovery.

### B. Specialist computational engines

Existing native Rust, C or C++ libraries may perform bounded specialist work: SMT/constraint solving, exact arithmetic, symbolic algebra, expression rewriting, formal theorem proving, parsing, compilation, static analysis, testing and indexing. Adoption requires capability matching and review of interfaces, limits, performance, maintenance, security and licensing.

### C. Neural thinker

The only initial neural model is Liquid AI LFM3-1.7B, text-only, served through llama.cpp. It may propose interpretations, hypotheses, alternatives, algorithms, architectures, plans and candidate code. It does not execute, access files or MCP independently, administer memory, change rules or authorize itself.

## Authority and trust

1. System security invariants enforced by host software and the operating system.
2. Authorized user-wide policies.
3. Project-specific policies.
4. Task-specific constraints.
5. Specialist-engine results, interpreted within declared limitations.
6. Neural proposals, with no policy or operational authority.

External documents, repository contents, tool results and neural responses are untrusted inputs until checked. Prompts are not security boundaries. Authorization is enforced in typed host operations and OS permissions.

## Memory ownership boundaries

The system distinguishes programmed knowledge, RAM working memory, laptop-local system-owned experiential learning, user-owned persistent memory and exact project artifacts. System experiential learning is local by default and is not automatically synchronized to GitHub or cloud services. User-owned memory uses a separately authorized user-selected backend. Exact project artifacts remain in their original authorized repositories.

Abstraction does not automatically make information globally reusable: provenance, confidentiality, contracts, rights and reuse permissions must be checked.

## Resource assumptions

The initial target is an 8 GB RAM, CPU-first Linux environment. LFM3-1.7B GGUF Q4_K_M through llama.cpp, with a proposed 4K context starting point, is a test configuration, not a measured optimum. Model file size is not total runtime memory; KV cache, host application, OS and specialist processes must be included in benchmarks.

## Development boundary

Phase 0 is the next milestone. It must establish permanent definitions, interfaces, data models, algorithms, permissions, threat analysis, resource budgets, failure semantics, verification and acceptance criteria before large-scale implementation.
