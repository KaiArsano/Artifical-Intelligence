# Symbolic-First Hybrid Intelligence

A **symbolic-first hybrid intelligence system** in which a custom Rust controller owns reasoning workflows, policy, memory, tools, execution and verification. A single bounded neural model may be consulted for proposals; it is not the agent, system operator or authority.

> **Current status: Planning — the Phase 0 specification package has been prepared and submitted for owner/independent review. Phase 0 is not yet accepted.** This repository contains project documentation and governance scaffolding, not an implemented system. No runtime, performance, security or learning capability is claimed as complete.

## Architecture at a glance

| Layer | Responsibility | Direction |
|---|---|---|
| Symbolic intelligence | Primary controller: task interpretation, knowledge, rules, planning, memory governance, tool orchestration, authorization and verification | Rust |
| Specialist computational engines | Bounded specialist work such as SMT, exact arithmetic, symbolic algebra, rewriting, theorem proving, parsing and analysis | Existing native Rust, C or C++ libraries selected after review |
| Neural thinker | Optional consultation for difficult interpretation, unfamiliar approaches, hypotheses, plans and candidate code | **Only LFM3-1.7B**, text-only, through llama.cpp |

The intended initial deployment target is an 8 GB RAM, CPU-first Linux laptop. GGUF Q4_K_M is the initial quantization candidate, subject to benchmarking. These are design targets, not measured results.

### Authority boundary

The symbolic host retains operational authority at all times. Neural output is untrusted proposal data. LFM3 must not execute commands, access files independently, invoke MCP tools, administer persistent memory, alter rules or approve its own proposals. Human authorization remains required for decisions reserved to the user.

```mermaid
flowchart TD
    U[User request] --> S[Symbolic controller — Rust]
    S --> P[Policy, permissions and task state]
    P --> D{Can deterministic methods handle it?}
    D -->|Yes| E[Specialist engines and controlled tools]
    D -->|No / needs flexible exploration| N[LFM3-1.7B proposal interface]
    N --> V[Host-side schema and evidence validation]
    E --> V
    V --> A{Approval required?}
    A -->|Yes| H[Human approval]
    A -->|No| X[Authorized execution]
    H --> X
    X --> O[Observe and verify outcome]
    O --> M[Eligible experience abstraction and local learning]
```

See the [Phase 0 architecture views](docs/architecture/phase-0-architecture.md) for authority, memory, neural-consultation and action-authorization diagrams.

## Architectural invariants

- Symbolic sovereignty: host software owns the complete workflow and all operations.
- One neural model only in the initial architecture: Liquid AI LFM3-1.7B, text-only.
- No neural execution, independent tool access, memory administration or rule modification.
- Rules and permissions are enforced by host code and the operating system, not prompts.
- System-owned experiential learning stays on laptop-internal storage by default.
- User-owned memory is a separate ownership domain with a user-selected backend.
- Exact project artifacts remain in their original authorized repositories.
- Experience is abstracted only when provenance, confidentiality and reuse permissions allow it.
- Unknown, timeout and unsupported results remain unknown; they are not converted into success.
- Every phase requires a technical specification, evidence, tests and independent review.

## Repository map

~~~text
.
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .editorconfig
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── architecture/
│   ├── decisions/
│   ├── plans/
│   ├── research/
│   ├── specifications/
│   └── verification/
├── benchmarks/
├── experiments/
└── tests/
~~~

The proposed future Rust module layout is documented in the master plan. Implementation directories are deliberately not created yet: Phase 0 must finish its technical definitions, interfaces, boundaries, resource budgets and acceptance tests before large-scale implementation.

## Roadmap

The project has 19 ordered phases, from Phase 0 (master specification and architecture freeze) through Phase 18 (final verification and performance). See [the phase roadmap](docs/plans/phase-roadmap.md).

**Current milestone:** review and approve the [Phase 0 master specification](docs/specifications/phase-00-master-specification-v1.0.md), including the [owner-decision register](docs/decisions/phase-00-owner-decisions.md). See [Phase status](docs/verification/phase-status.md).

## Start here

1. Read the [Master Architecture and Development Plan, Version 1.1](docs/plans/master-architecture-and-development-plan-v1.1.md).
2. Review the [Phase 0 master specification](docs/specifications/phase-00-master-specification-v1.0.md) and [architecture diagrams](docs/architecture/phase-0-architecture.md).
3. Review [ADR-0001](docs/decisions/ADR-0001-symbolic-first-authority.md) through [ADR-0005](docs/decisions/ADR-0005-specialist-engine-admission-governance.md) and the [owner-decision register](docs/decisions/phase-00-owner-decisions.md).
4. Use the [phase specification template](docs/specifications/phase-specification-template.md) for later phases.
5. Track evidence through [verification policy](docs/verification/README.md), [Phase 0 traceability](docs/verification/phase-00-traceability.md), [Phase 0 verification plan](docs/verification/phase-00-verification-plan.md) and [phase status](docs/verification/phase-status.md).

## Technology direction (provisional)

Rust is the primary controller language. Native Rust, C and C++ specialist libraries may be integrated where justified. SQLite/FTS5, llama.cpp, Z3, FLINT, SymEngine, egg, Isabelle, rmcp, cap-std, Serde and schema-validation libraries are **candidates, not blanket approvals**. Each requires capability, resource, security, compatibility, maintenance and license review.

## Scope and non-goals

V1 excludes multiple neural models, a vision model, autonomous neural execution, neural memory administration, automatic neural-weight training, claims of human subjective emotions and claims of biological brain equivalence. OCR and deterministic image processing are deferred.

A successful build or test run does not establish complete correctness or prove feasibility on target hardware. Performance targets must be measured on the actual machine.

## Project licensing

No repository license has been selected in this setup. Until a license is added, do not assume repository contents are licensed for reuse or redistribution. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Current status

- [x] Repository documentation structure initialized.
- [x] Master plan recorded as the source architecture document.
- [x] Phase 0 specification package drafted and submitted for review.
- [ ] Phase 0 owner approval and independent verification.
- [ ] Phase 0 accepted.
- [ ] Implementation phases started.

See [phase status](docs/verification/phase-status.md).
