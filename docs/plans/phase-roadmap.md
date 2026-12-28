# Phase Roadmap

The master plan defines 19 ordered development phases. Each phase must produce a detailed technical specification before implementation. The acceptance objectives below are concise indexes; consult the master plan for full scope.

| Phase | Name | Principal deliverable | Acceptance objective |
|---:|---|---|---|
| 0 | Master Specification and Architecture Freeze | Full permanent architecture specification, authority, cognition, memory, neural contract, engine registry, rules, threat model, resources and test strategy | No critical ambiguity in authority, memory ownership, security boundaries or responsibilities |
| 1 | Rust Cognitive Foundation | Cargo workspace, runtime, task state machine, events, typed interfaces, config, logging, resource monitoring and errors | Host builds and operates without LFM3 |
| 2 | Knowledge Representation and Rules | Facts, concepts, relations, structured rules, constraints, authorization and conflict detection | Rules are represented and applied deterministically |
| 3 | Attention and Working Memory | Active task state, selection, ranking, context assembly, capacity and interruption semantics | Relevant information is processed without loading the full knowledge base per task |
| 4 | Prediction and Outcome Monitoring | Expected outcomes, assumptions, uncertainty, observations and prediction error | Expected and observed outcomes are compared and significant discrepancies recorded |
| 5 | Value and Functional Emotion | Measurable risk, urgency, reward, functional states, transitions, decay and safety interactions | Value states affect priority but never override rules or permissions |
| 6 | Imagination, Simulation and Planning | Goal decomposition, alternatives, state simulation, constraints, risk and dry-run semantics | Plans are compared without accidental execution of simulations |
| 7 | Procedural and Operational Environment | Procedures, hardware telemetry, resource management, tool monitoring, feedback and recovery | Procedures are reused only after current environment and authorization checks |
| 8 | Metacognition | Capability assessment, uncertainty, evidence, contradiction and error monitoring, escalation | Symbolic host recognizes when its methods are insufficient |
| 9 | Social Cognition and Language | User-intent representation, preferences, ambiguity, deterministic parsing and bounded neural assistance | Instructions, facts, assumptions and unresolved intent are distinguished |
| 10 | Experiential Schema Memory | Episodic capture, schemas, procedures, failure and recognition memory, provenance and reuse eligibility | Validated abstract knowledge is created from authorized experience without default source-code copying |
| 11 | Consolidation and Forgetting | Offline maintenance, schema merge, duplicate/contradiction checks, decay, archival and deletion | Knowledge organization improves without losing authoritative or protected information |
| 12 | Specialist Computational Engines | Z3 first; selective benchmarking/integration of FLINT, SymEngine, egg or Isabelle | Every engine has capability, resource, license, interface and result-semantics evidence |
| 13 | Filesystem and Research | Workspace permissions, indexing, FTS5, parsers, GitHub/web/docs research, licensing and provenance | Targeted research works independently of neural inference |
| 14 | MCP Integrations | Client, registry, authentication, per-tool permissions, schemas, validation and audit | No MCP tool bypasses symbolic authorization |
| 15 | Neural Cognitive Delegation | llama.cpp/LFM3 lifecycle, budgets, schemas, validation, rejection, retry and decomposition | LFM3 returns bounded proposals and cannot independently control the system |
| 16 | Code Development | Project specs, repository research, proposals, safe writing, builds, tests and provenance | A small development task is completed with neural assistance while host retains execution authority |
| 17 | Full Cognitive Integration | Executive integration of attention, prediction, value, planning, procedures, monitoring, social cognition, metacognition, learning and neural consultation | Functions interact through shared typed state and the central executive |
| 18 | Final Verification and Performance | Functional, security, memory, isolation, solver, learning-quality, resource, recovery and long-running tests | Measured hardware/security targets are met and key capabilities work in realistic tasks |

## Sequencing rules

- Phase 0 precedes large-scale implementation.
- Every phase specification defines identity, purpose, scope, inputs, outputs, data model, algorithms, interfaces, dependencies, authority, security, resource limits, failure handling, learning interaction, verification and acceptance.
- Compilation is not phase acceptance.
- Each phase is independently reviewed against its approved specification.
- Performance targets are measured on the actual 8 GB target hardware; do not invent benchmark thresholds.
- Unknown solver/model/tool outcomes remain explicitly unknown or unresolved.

No development phase is recorded as complete by this roadmap. See [phase status](../verification/phase-status.md).
