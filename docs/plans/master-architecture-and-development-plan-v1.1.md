# Symbolic-First Hybrid Intelligence
## Master Architecture and Development Plan — Version 1.1

**Document status:** Architecture direction consolidated; detailed module specifications and implementation decisions remain phase-dependent.  
**Primary intelligence:** Custom Rust-based symbolic intelligence controller.  
**Only neural model:** Liquid AI LFM3-1.7B, text-only.  
**Neural runtime:** `llama.cpp`.  
**Initial quantization:** GGUF Q4_K_M, subject to benchmarking.  
**Specialist computation:** Selected native Rust, C and C++ libraries.  
**System-owned experiential learning:** Laptop-internal storage only.  
**User-owned memory:** Separately configurable storage, including an external SSD, private GitHub repository, or a user-approved hybrid.  
**Initial hardware target:** 8 GB RAM, CPU-first Linux environment.

---

# 1. Executive Summary

The objective is to build a **symbolic-first hybrid intelligence system**. It is not a conventional LLM agent whose model decides what to do, controls tools, administers memory and executes actions.

The primary intelligence will be a custom Rust application. It will operate through programmed rules, structured knowledge, deterministic algorithms, specialist computational engines and controlled tools.

The symbolic system will be responsible for the entire workflow: interpreting objectives, selecting methods, searching and reading authorized files, conducting research, using MCP tools, managing projects, coordinating code development, checking licenses, validating results, managing permissions and executing approved operations.

One neural model—**LFM3-1.7B**—will act as a subordinate cognitive consultant. It will be invoked only when the symbolic system and its available deterministic capabilities cannot adequately handle a task. It may propose interpretations, hypotheses, algorithms, architectures, plans and code. It cannot execute commands, access files independently, call MCP tools independently, administer memory, modify rules or approve its own proposals.

The architecture also includes brain-inspired functional capabilities: attention, working memory, prediction, value assessment, imagination, planning, procedural knowledge, environmental monitoring, social cognition, metacognition, consolidation and forgetting. These are engineered software functions, not claims that the system has human subjective experience or a biological brain.

A central learning principle is that the system should acquire **reusable expertise from experience** rather than accumulate copies of everything it has done. Exact project artifacts remain in their original authorized repositories. The symbolic system retains appropriately abstracted schemas: architecture, relationships, design rationale, procedures, failure conditions, verification methods and recognition patterns. Its own experiential learning remains local to the laptop and is not automatically synchronized to GitHub or cloud services.

The architecture is a design plan, not a claim that the system has already been implemented or that every component will fit within the hardware budget. Each component must be specified, benchmarked and independently verified during its phase.

# Part I — Vision, Authority and System Boundaries

## 2. Fundamental Objective

Build an independently operating symbolic intelligence system that:

- Handles everything it can through rules, programs, deterministic algorithms, knowledge and specialist tools.
- Uses established computational engines instead of reinventing mature mathematics, logic, parsing, verification or other specialist capabilities.
- Consults LFM3-1.7B only when its own methods are insufficient or a task requires flexible interpretation or exploration.
- Retains all operational, memory, policy and execution authority in the symbolic host.
- Learns from authorized experience by abstracting reusable understanding rather than preserving exact implementation copies.
- Uses bounded resources and remains useful when the neural model or external services are unavailable.

## 3. Three Functional Layers

### 3.1 Layer A — Symbolic Intelligence

**Implementation direction:** Rust.

The symbolic intelligence is the primary controller. It is responsible for:

- Task interpretation and decomposition.
- Knowledge representation and deterministic inference.
- Rule application and policy enforcement.
- Attention and working-memory management.
- Prediction and outcome monitoring.
- Value and risk assessment.
- Planning, simulation and decision-making.
- Metacognitive monitoring and capability assessment.
- File, repository and documentation research.
- MCP discovery and invocation.
- Code-development coordination.
- Licensing and provenance checks.
- Memory governance and experiential learning.
- Human approval workflows.
- Controlled execution, verification and recovery.

The symbolic intelligence is not expected to implement every mathematical or logical algorithm itself. It coordinates suitable specialist engines and validates their outputs.

### 3.2 Layer B — Specialist Computational Engines

**Implementation direction:** Prefer existing native Rust, C or C++ libraries with appropriate interfaces.

These engines perform bounded specialist tasks such as:

- SMT and constraint solving.
- Exact arithmetic and number theory.
- Symbolic algebra.
- Expression rewriting and optimization.
- Formal theorem proving.
- Parsing, compilation, static analysis and testing.
- File indexing and retrieval.

The symbolic controller selects an engine using a capability registry. A library is not adopted merely because it exists: it must satisfy capability, resource, maintenance, compatibility, security and licensing requirements.

### 3.3 Layer C — Neural Thinker

**Only model:** Liquid AI LFM3-1.7B, text-only.

**Runtime:** `llama.cpp`.

The neural module may:

- Interpret difficult or ambiguous natural-language requests.
- Explain unfamiliar concepts.
- Explore unfamiliar problem-solving approaches.
- Generate hypotheses and alternatives.
- Propose algorithms and architectures.
- Produce candidate code and implementation plans.
- Suggest abstractions of completed experiences when explicitly asked.

It may not:

- Execute shell commands or other operations.
- Read or write user files directly.
- Invoke MCP tools independently.
- Access the persistent memory database directly.
- Create, modify, delete, rank or govern memory.
- Change rules, permissions or policies.
- Approve its own proposals.
- assume control of the symbolic controller.

The symbolic controller owns the task before, during and after every neural consultation.

## 4. Authority Hierarchy

The authority hierarchy is:

1. **System security invariants:** Enforced by host software and the operating system; not overridable by the model.
2. **Authorized user policies:** User-defined global settings and permissions, subject to system invariants.
3. **Project policies:** Constraints applying to a particular project or workspace.
4. **Task-specific constraints:** Requirements applying to the current task.
5. **Specialist-engine results:** Evidence or computational results, subject to their stated limitations.
6. **Neural proposals:** Suggestions only; no policy or operational authority.

A neural response cannot grant permission, amend a higher-level rule or waive an approval requirement.

## 5. Human Authority

The system must ask the user when a decision is reserved for the user or when authorization is unclear. Examples include:

- Choosing a project license when no prior authorized policy determines the choice.
- Publishing or pushing a repository when approval is required.
- Destructive file operations.
- Installing dependencies when not pre-authorized.
- Accessing resources outside an approved workspace.
- Distributing material whose rights or confidentiality status is unclear.
- Taking consequential external actions.

If the user has already supplied a clear applicable instruction or pre-authorization, the controller should apply it rather than repeatedly ask the same question.

# Part II — Symbolic Intelligence and Core Architecture

## 6. Symbolic Intelligence Responsibilities

| Subsystem | Responsibility |
|---|---|
| Task interpreter | Convert user requests into structured objectives, constraints and expected outputs. |
| Knowledge representation | Represent facts, concepts, relationships, rules and provenance. |
| Rule engine | Apply the rule hierarchy and resolve applicable constraints. |
| Task manager | Track goals, subtasks, dependencies, state and completion. |
| Attention controller | Select relevant information for active processing. |
| Working memory | Maintain bounded state for the current task. |
| Prediction controller | Form expected outcomes and compare them with observations. |
| Value/risk controller | Prioritize urgency, risk, reward and information value. |
| Imagination/planner | Construct and evaluate possible future states and plans. |
| Metacognitive controller | Monitor capability, uncertainty, evidence and errors. |
| Engine registry | Select suitable specialist computational engines. |
| File intelligence | Search, read, parse and inspect authorized files. |
| Research controller | Search web sources, documentation and repositories. |
| MCP controller | Discover, authorize, invoke and validate MCP tools. |
| Code controller | Coordinate code proposals, edits, builds, tests and verification. |
| License/provenance controller | Inspect origins, licenses, rights and reuse conditions. |
| Memory controller | Govern user memory and system-owned learning separately. |
| Experiential learning | Extract, validate, consolidate and reuse abstract knowledge from experience. |
| Execution controller | Perform only authorized operations. |
| Recovery controller | Handle errors, interruptions, rollback and recovery. |

## 7. Proposed Rust Workspace

This is an initial logical organization. It may be reorganized after Phase 0; it is not a requirement to create every folder immediately.

```text
symbolic-intelligence/
├── core/
│   ├── runtime.rs
│   ├── task_manager.rs
│   ├── workflow.rs
│   ├── state_machine.rs
│   └── event_bus.rs
├── cognition/
│   ├── task_interpreter.rs
│   ├── attention.rs
│   ├── working_memory.rs
│   ├── prediction.rs
│   ├── value_assessment.rs
│   ├── imagination.rs
│   ├── planner.rs
│   ├── social_context.rs
│   └── metacognition.rs
├── knowledge/
│   ├── facts.rs
│   ├── concepts.rs
│   ├── relations.rs
│   ├── schemas.rs
│   └── query.rs
├── rules/
│   ├── policy_engine.rs
│   ├── registry.rs
│   ├── conflict_resolution.rs
│   └── consultation.rs
├── engines/
│   ├── registry.rs
│   ├── capability_matcher.rs
│   ├── z3_adapter.rs
│   ├── flint_adapter.rs
│   ├── algebra_adapter.rs
│   └── proof_adapter.rs
├── files/
│   ├── indexer.rs
│   ├── search.rs
│   ├── readers.rs
│   ├── parsers.rs
│   ├── writer.rs
│   └── file_guard.rs
├── research/
│   ├── web_search.rs
│   ├── github_search.rs
│   ├── documentation.rs
│   └── source_registry.rs
├── mcp/
│   ├── client.rs
│   ├── registry.rs
│   ├── permissions.rs
│   └── result_validation.rs
├── neural/
│   ├── llama_client.rs
│   ├── request_builder.rs
│   ├── response_parser.rs
│   └── proposal_validator.rs
├── memory/
│   ├── user_memory.rs
│   ├── experiential_memory.rs
│   ├── retrieval.rs
│   ├── retention.rs
│   ├── audit.rs
│   └── synchronization.rs
├── security/
│   ├── authorization.rs
│   ├── workspace.rs
│   ├── sandbox.rs
│   └── secrets.rs
├── execution/
│   ├── executor.rs
│   ├── approval.rs
│   ├── subprocess.rs
│   └── recovery.rs
└── verification/
    ├── code_checks.rs
    ├── result_checks.rs
    ├── integrity.rs
    └── test_runner.rs
```

The first implementation should remain a modular Rust application, not an unnecessarily large collection of microservices. The inference process and heavy specialist tools may be isolated as separate processes where needed for security or resource management.

# Part III — Brain-Inspired Cognitive Architecture

## 8. Cognitive Executive

The cognitive functions should interact through shared typed state and controlled events. They must not be built as disconnected modules that cannot influence one another.

The intended cycle is:

1. Receive input and observations.
2. Select relevant information through attention.
3. Maintain a bounded working context.
4. Predict likely outcomes and identify uncertainty.
5. Assess urgency, value and risk.
6. Reason, simulate and plan.
7. Consult a specialist engine or LFM3 when required.
8. Verify the proposal and assess confidence.
9. Obtain required human authorization.
10. Execute through the symbolic controller.
11. Observe actual outcomes.
12. Monitor performance and update eligible experiential knowledge.
13. Consolidate knowledge when appropriate.

Security interruptions, approval requirements and resource limits may interrupt this cycle at any point.

## 9. Attention

**Definition:** Attention selects which available information deserves active processing for the current goal. It determines what receives limited computational and working-memory resources.

Responsibilities:

- Identify the active objective and subgoal.
- Select relevant facts, rules, files and experience schemas.
- Prioritize dependencies and unresolved issues.
- Detect urgent risks and approval requirements.
- Exclude irrelevant information from active processing.
- Release information that is no longer needed.
- Prepare bounded context for LFM3 when consultation is authorized.

Priority may consider goal relevance, dependency importance, urgency, risk, uncertainty, information value and resource cost. Security rules cannot be deprioritized merely because another task has a higher convenience score.

The attention algorithm, weights, tie-breaking and update rules will be formally defined in Phase 3.

## 10. Working Memory

**Definition:** Working memory is the bounded temporary workspace used to maintain information needed during an active task. It is not persistent memory.

Proposed contents:

- Current objective and subgoal.
- Applicable constraints and rules.
- Relevant facts and source references.
- Relevant experience schemas.
- Current predictions.
- Candidate and accepted plans.
- Unresolved questions and uncertainty.
- Recent tool observations.
- Pending approvals.
- Current execution state.

It must have explicit size and lifetime limits. It should not load the entire knowledge base or complete project repository into each task.

The data structure, eviction policy, persistence rules and capacity limits will be defined in Phase 3.

## 11. Prediction

**Definition:** Prediction estimates an expected outcome before an operation or event, then compares that estimate with what is observed.

Examples:

- Predict whether a file operation will succeed.
- Predict required dependencies.
- Predict whether a plan may violate a constraint.
- Estimate resource requirements.
- Predict the expected structure of a tool response.
- Predict likely failure modes using relevant experience schemas.

Prediction cycle:

1. Retrieve applicable evidence and schemas.
2. Construct an expected outcome.
3. Record assumptions and uncertainty.
4. Perform or simulate the operation.
5. Observe the result.
6. Compare expectation with observation.
7. Record a significant discrepancy.
8. Evaluate whether an experience schema needs revision.

A prediction error is evidence to investigate, not automatic proof that a stored schema is wrong. The model, schema and observation may each be incomplete.

Prediction formats, confidence semantics and update rules will be defined in Phase 4.

## 12. Emotion and Value Assessment

**Definition:** A functional value system that assigns priority signals to situations based on measurable risk, reward, urgency, uncertainty, progress and resource conditions.

The system will not claim to experience human subjective emotions. Human emotion words may be used as names for functional computational states, provided the documentation makes their non-biological meaning explicit.

| Functional state | Trigger examples | Intended response |
|---|---|---|
| Threat/fear-like | High probability or severity of harm | Increase attention, pause unsafe actions and require appropriate checks. |
| Positive reward | Verified task success | Increase evidence for the relevant procedure, without assuming universal correctness. |
| Frustration-like | Repeated failures or blocked goal | Stop redundant retries and inspect alternatives. |
| Curiosity-like | Important unresolved information with high potential value | Prioritize targeted investigation. |
| Urgency | Deadline, time-sensitive objective or increasing risk | Increase scheduling priority. |
| Caution | Insufficient evidence or uncertain consequences | Reduce autonomy and increase verification. |
| Satisfaction-like | Objective achieved and verified | Record successful task state. |
| Boredom-like | Repetitive, low-value work without progress | Batch, defer or stop optional low-priority work. |
| Fatigue-like | Resource pressure, sustained errors or overload | Reduce workload, suspend optional tasks and recover resources. |

Clarifications:

- Confusion is represented as ambiguity, conflicting evidence or insufficient information.
- Human dizziness is not a software state. Unstable telemetry or inconsistent observations should be represented as system anomalies, not literal dizziness.
- Risk and urgency states may restrict actions, but never grant permissions or override rules.
- Positive reward does not turn an unverified result into a fact.

The state set, trigger thresholds, transitions, persistence, decay and effect on attention will be defined in Phase 5. The initial implementation should use observable, testable signals rather than arbitrary emotion scores.

## 13. Imagination and Planning

**Definition:** Imagination constructs hypothetical states and possible future situations so the system can compare outcomes before performing real operations.

Responsibilities:

- Generate alternative plans.
- Simulate possible outcomes.
- Examine dependencies and constraints.
- Evaluate risk and cost.
- Explore hypothetical scenarios.
- Identify potential failure points.
- Perform dry-run analysis.
- Revise plans when new evidence arrives.

Example: for a local-first application, the symbolic system may compare a simple SQLite architecture, a local application plus background service, and a distributed architecture with remote synchronization. It should evaluate complexity, resource use, privacy, dependencies and user constraints before choosing a plan.

**Simulation and execution must be separate.** A simulated operation must never become a real operation accidentally.

Potential implementation foundations include graph search, state-space representations, constraint solving, cost/risk models and dry-run interfaces. LFM3 may propose unfamiliar alternatives, but the symbolic system evaluates them.

Detailed simulation semantics and planning algorithms will be defined in Phase 6.

## 14. Procedural Knowledge and Operational Environment

**Procedural knowledge definition:** Generalized knowledge of how to accomplish a recurring class of tasks, including its preconditions, steps, invariants, failure modes and verification methods.

Examples:

- Inspect a repository.
- Modify a file safely.
- Recover from a failed build.
- Perform a database migration.
- Validate an MCP result.
- Check dependency licensing.

The system also needs an operational-state subsystem. It has no biological body, but it must monitor the computer and services on which it depends.

| Human-inspired concept | Software equivalent |
|---|---|
| Energy availability | Available RAM and CPU capacity |
| Fatigue | Sustained resource pressure or repeated failures |
| Hunger | Unmet resource requirements or task backlog |
| Pain | Critical errors or harmful execution outcomes |
| Sensory input | Filesystem, tools, network and system observations |
| Movement control | Authorized operation execution |
| Recovery | Resource release, process shutdown and task recovery |
| Environmental awareness | Operating-system and service status |

The system should monitor available RAM, CPU load, disk space, database health, model availability, network connectivity, active processes, task queues and errors.

A learned procedure must not bypass current permissions simply because it worked previously. Preconditions and current authorization must be rechecked.

Procedural and operational-state models will be specified in Phase 7.

## 15. Social Cognition and Language

**Definition:** Social cognition is the controlled interpretation of communicated intentions, requirements, preferences and relevant interaction context.

The system should:

- Identify the user's stated objective.
- Distinguish instructions, questions, proposals and examples.
- Recognize explicitly supplied preferences.
- Detect ambiguity and missing information.
- Track approved project constraints.
- Identify decisions that belong to the user.
- Distinguish stated facts from assumptions.
- Respect privacy and consent.

It must not claim to know another person's private thoughts or intentions without evidence.

Language processing should be divided between deterministic processing and neural assistance:

**Deterministic processing:** Known commands, structured input, identifiers, file formats, explicit instructions and supported syntax.  
**Neural assistance:** Ambiguous natural language, unfamiliar expressions, difficult explanations and alternative interpretations.

Speculative assumptions about a person's preferences or characteristics must not become persistent user facts.

The complete interaction model will be specified in Phase 9.

## 16. Metacognition

**Definition:** Metacognition is the system's ability to monitor and evaluate its own capabilities, reasoning methods, evidence, uncertainty, errors and performance.

**Ownership:** Metacognition belongs primarily to the symbolic controller, not LFM3.

Responsibilities:

- Assess whether the current method can solve a task.
- Detect missing information.
- Monitor reasoning steps and provenance.
- Identify contradictions.
- Evaluate evidence quality.
- Detect failed or incomplete operations.
- Recognize when specialist tools are needed.
- Decide when neural consultation is justified.
- Decide when user clarification is required.
- Revise an inadequate strategy.

Use three distinct conclusion states:

- **ESTABLISHED:** Supported by adequate evidence or a valid derivation under stated assumptions.
- **DISPROVED:** Refuted by a valid counterexample, contradiction or other appropriate method under stated conditions.
- **UNKNOWN:** The available information and methods do not establish either conclusion.

These are not interchangeable with a confidence score. For example, an SMT solver returning `unknown` does not disprove a mathematical claim. A neural model reporting high confidence does not establish correctness.

LFM3 may report its assumptions and limitations, but the symbolic system independently evaluates them.

The metacognitive framework will be formally defined and tested in Phase 8.

## 17. Sleep, Consolidation and Forgetting

**Definition:** A controlled offline maintenance process that reviews completed experiences, identifies reusable patterns, consolidates validated schemas, detects contradictions, updates recognition indexes and manages archival or deletion according to policy.

This is a functional software analogy to consolidation and sleep, not a claim that the system biologically sleeps.

Responsibilities:

- Review eligible experience records.
- Identify recurring patterns.
- Propose candidate schemas.
- Merge compatible knowledge.
- Detect duplicate and contradictory schemas.
- Revalidate stale information where possible.
- Update recognition indexes.
- Reduce retrieval priority for irrelevant or outdated schemas.
- Archive historical records.
- Delete records only under authorized retention rules.
- Preserve provenance and audit history.

Distinguish:

| Operation | Definition |
|---|---|
| Retrieval decay | Lower retrieval priority for weakly relevant or stale knowledge. |
| Archival | Remove a record from active retrieval while preserving it under policy. |
| Deletion | Permanently remove a record under an authorized retention or user-deletion rule. |

Important facts, user-owned memories, security rules and legally required records must not disappear merely because they are old or infrequently used.

Consolidation should run on demand or during idle periods, with strict resource limits. It must not depend on LFM3 administering memory. LFM3 may propose an abstraction when explicitly invoked; the host controls evaluation and storage.

The consolidation, forgetting and retention model will be defined in Phase 11.

# Part IV — Memory and Experiential Learning

## 18. Memory Taxonomy

There is no single undifferentiated memory store. The architecture must distinguish the following types.

| Memory type | Precise definition | Location |
|---|---|---|
| Programmed knowledge | Rules, algorithms and capabilities supplied through the software. | Local application and its authorized configuration. |
| Working memory | Temporary active task information. | RAM. |
| Episodic experience | Records of actual attempted or completed operations and observed outcomes. | Laptop-local experiential database. |
| Semantic schema memory | Abstract concepts, architecture, relationships, domain rules and generalized understanding. | Laptop-local experiential database. |
| Procedural memory | Generalized knowledge of how to perform recurring tasks. | Laptop-local experiential database. |
| Failure memory | Significant failure conditions, verified causes and corrective lessons. | Laptop-local experiential database. |
| Recognition memory | Features and indexes used to recognize relevant prior schemas. | Laptop-local experiential database. |
| Prospective memory | Deferred tasks, reminders and pending intentions. | Location depends on ownership and scope; system learning state remains local. |
| User-owned memory | User preferences, project details and explicit instructions. | User-selected backend. |
| Artifact repository | Exact source code, documents, tests and original work products. | Original authorized project repository or file storage. |

### 18.1 Programmed Knowledge

The software's built-in rules, algorithms, tool definitions and procedures. It is not automatically learned from experience. Changes to immutable system rules require a controlled software update rather than an ordinary experiential memory write.

### 18.2 Working Memory

The bounded temporary workspace for an active task, including its objective, constraints, relevant facts, plan, recent results and unresolved questions. It is not persistent knowledge.

### 18.3 Episodic Experience Memory

A provenance-aware record of what actually happened. It may record task identity, context, authorized actions, observations, outcomes, failures, validation evidence and reuse restrictions. It should not copy complete source-code artifacts by default.

### 18.4 Semantic Schema Memory

The generalized meaning extracted from experience: architecture, domain concepts, data flow, relationships, invariants, design rationale and limitations. It should preserve the useful structure without copying the original implementation.

### 18.5 Procedural Memory

Generalized methods for completing recurring classes of tasks. A procedural schema should include preconditions, steps, required capabilities, invariants, failure modes, recovery methods and verification requirements.

### 18.6 Failure Memory

Significant failures, their triggering conditions, observed effects, verified causes, corrective actions and evidence. The system must distinguish confirmed causes from hypotheses.

### 18.7 Recognition Memory

Indexes and structured characteristics that help identify when a previous schema may apply to a new problem. Recognition is a retrieval cue, not permission to reuse a schema blindly.

### 18.8 Prospective Memory

Pending future tasks, deferred checks and follow-up intentions. It must distinguish a reminder to act from a fact that an action has already occurred.

### 18.9 User-Owned Memory

User-controlled information such as preferences, project specifications, milestones and instructions. It is distinct from the system's experiential learning and follows the user's storage choice.

### 18.10 Artifact Repository

The precise project artifacts: source code, documents, tests, scripts and design files. These remain in their original authorized repositories. Experiential memory may retain a project identifier, source reference, commit hash or other permitted metadata without embedding the original artifact.

## 19. Experiential Schema Memory (ESM)

**Name:** Experiential Schema Memory (ESM).  
**Purpose:** Convert authorized experience into reusable abstract knowledge.

The system should not remember every line of code it writes. It should retain the useful knowledge underneath the implementation:

- Overall architecture and data flow.
- Component responsibilities and relationships.
- Why important design decisions were made.
- Domain rules and invariants.
- Reusable procedures.
- Significant bugs and verified causes.
- Failure conditions and recovery methods.
- Testing and verification methods.
- Applicability boundaries and limitations.

### 19.1 Example

A project contains a complex database transaction implementation. The exact code stays in the project repository.

A permitted abstract schema might retain:

```text
SCHEMA: TRANSACTION-SAFETY

Problem:
Maintaining consistency during dependent database operations.

General structure:
1. Establish an appropriate transaction boundary.
2. Validate preconditions.
3. Perform dependent operations.
4. Commit only when required operations succeed.
5. Handle failure and rollback.

Important invariants:
- Avoid partially committed state where atomicity is required.
- Preserve consistency across dependent updates.
- Handle concurrent modifications.

Known failure modes:
- Deadlocks.
- Timeouts.
- Lost updates.
- Partial external side effects.

Verification:
- Inject failures at relevant stages.
- Test concurrent access.
- Verify rollback behavior.
- Inspect persistent state after recovery.

Applicability:
Operations requiring coordinated database changes.
```

This schema is an abstract learning artifact, not a copy of the original implementation. Whether it is eligible for general reuse still depends on provenance, confidentiality and rights.

## 20. Experience-to-Schema Learning Lifecycle

1. **Experience:** A task is attempted or completed.
2. **Evidence capture:** Record actual observations, outcomes, errors and validation.
3. **Classification:** Identify domain, project scope, confidentiality and provenance.
4. **Abstraction:** Extract candidate architecture, procedures, design rationale and lessons. Deterministic extraction is preferred where sufficient; LFM3 may propose an abstraction when explicitly requested.
5. **Validation:** Check correctness, evidence, scope, provenance and reuse permissions.
6. **Consolidation:** Merge, revise or create a schema while detecting contradictions.
7. **Local storage:** Store approved system-owned experiential knowledge on the laptop.
8. **Recognition:** Retrieve a relevant schema for a future task.
9. **Reconstruction:** Adapt the schema to new requirements and verify the new plan or implementation.

LFM3 may assist in proposing abstractions but cannot decide what is learned, approved, retained or reused.

## 21. Repetition and Schema Consolidation

Repeated experience may turn a detailed procedure into a reusable knowledge chunk. Repetition count alone is not proof of correctness.

Consolidation should consider:

- Independent successful applications.
- Variation across environments.
- Counterexamples.
- Verification evidence.
- Failure severity.
- Applicability boundaries.
- Recency and dependency versions.
- Reuse permissions.

Several identical failures must not become a trusted procedure merely because they recur.

The exact evidence thresholds, merging rules and schema promotion process will be designed in Phase 10 and refined in Phase 11.

## 22. Recall and Recognition

**Recall:** Retrieve a schema through its identifier, category, terms or known relationships.  
**Recognition:** Compare a new task with schema characteristics and identify relevant prior experience, even when the old schema's name is not known.

Recognition must not blindly apply old knowledge. The system checks scope, preconditions, dependencies, freshness and current constraints before use.

## 23. Intellectual Property and Confidentiality

Not copying exact code is a useful safeguard, but it does not automatically make every abstraction safe to reuse. A reconstructed description can still reveal confidential or protected information.

The system must distinguish:

- General knowledge and skills.
- Copyright-protected expression.
- Confidential information.
- Trade secrets.
- Contractually restricted project knowledge.
- Third-party license obligations.

### Project-scoped experience

Knowledge associated with a client, company, confidential project or restricted repository remains project-scoped unless its reuse has been appropriately authorized.

### General reusable experience

A schema may be promoted to global reusable knowledge only when its content, provenance, confidentiality status and reuse conditions support that classification.

Do not retain or generalize restricted material such as:

- Source-code passages or implementation-specific expression that should not be copied.
- Proprietary algorithms or secret formulas.
- Confidential pricing or business rules.
- Credentials, tokens or private keys.
- Non-public technical information.
- Restricted customer or personal information.

If the system cannot establish whether an experience may be reused, keep it restricted and ask the user or an authorized reviewer where necessary. Do not use abstraction as a method of carrying confidential information out of a project.

This is an engineering safeguard, not a guarantee of legal compliance. Applicable law, contracts, licenses and jurisdiction still matter.

## 24. Experiential Memory Record

An initial logical record may contain:

| Field | Purpose |
|---|---|
| `schema_id` | Stable identifier. |
| `schema_type` | Architecture, domain, procedural, failure, recognition or other type. |
| `abstract_description` | Compressed meaning. |
| `preconditions` | Conditions under which it applies. |
| `invariants` | Properties that must remain true. |
| `failure_modes` | Known limitations and failure conditions. |
| `verification_methods` | How to validate a reconstruction or use. |
| `source_provenance` | Originating task, source and evidence. |
| `project_scope` | Project or workspace restriction. |
| `reuse_scope` | Project-only or explicitly eligible for general reuse. |
| `confidence_basis` | Evidence supporting the schema; not merely model confidence. |
| `validation_history` | Successful applications, failures and counterexamples. |
| `version` | Schema version. |
| `last_reviewed` | Freshness and review status. |

The permanent schema and database design will be completed in Phase 10.

# Part V — Storage and Ownership

## 25. Three Storage Domains

The architecture must strictly separate three domains.

### 25.1 System-Owned Experiential Learning

**Location:** Laptop internal storage only.

Includes:

- Generalized experience schemas.
- Procedural knowledge.
- Failure lessons.
- Recognition indexes.
- Consolidation state.
- System-owned learning provenance.

This information must not automatically synchronize to GitHub, cloud services or external storage. It belongs to the symbolic system's local environment.

An encrypted local backup may be considered, but remote synchronization is excluded unless the authorized user deliberately revises this policy.

### 25.2 User-Owned Persistent Memory

The user chooses the storage backend:

- Laptop storage.
- External SSD.
- Private GitHub repository.
- User-approved hybrid configuration.

The symbolic host manages this memory under the user's authorization. LFM3 has no direct memory-management access.

### 25.3 Project Artifacts

Exact source code, documents, tests, scripts and other work products remain in their original authorized repositories or file-storage locations.

Experiential memory may retain permitted references to them, not copies of the exact artifacts by default.

## 26. User-Owned Memory Storage Options

### 26.1 External SSD

If the user provides an SSD, the system should ask whether it may be used for user-owned persistent memory.

It must never automatically format, erase or repartition the device.

After authorization, it may create a dedicated directory such as:

```text
external-drive/
└── user-memory/
    ├── database/
    │   ├── memory.db
    │   └── backups/
    ├── records/
    │   ├── preferences/
    │   ├── projects/
    │   ├── knowledge/
    │   └── references/
    ├── history/
    ├── indexes/
    └── configuration/
```

The database should use transactions, integrity checks and safe interruption handling. If the drive disconnects, writes must stop safely and the system must not silently assume they succeeded.

### 26.2 Private GitHub Repository

A dedicated private repository may store compact, structured, versioned user-memory records.

GitHub is a versioned remote storage system, not a transactional database. It must not be treated as a live multi-writer SQLite database.

The local application should maintain a SQLite index or cache, while the remote repository stores authorized versioned records. Data should be encrypted client-side before upload where appropriate. Keys must not be stored in the repository or exposed to LFM3.

Git history can retain deleted content. A deletion policy must account for historical versions and any required history rewriting; merely deleting a record from the latest commit does not guarantee erasure of older copies.

### 26.3 Hybrid Storage

Recommended long-term user-memory arrangement when the user approves both:

- SSD: primary local database.
- GitHub: encrypted remote backup and version history.
- SQLite: local search and retrieval index.
- Synchronization controller: conflict detection and controlled updates.
- Recovery controller: restoration from authorized backups.

The system must not silently overwrite conflicting changes. Remote access requires connectivity; offline behavior must be explicit.

## 27. User Memory Database

Possible initial tables:

- `memory_records`
- `memory_fts`
- `projects`
- `project_relations`
- `memory_tags`
- `event_log`
- `tool_history`
- `approvals`
- `memory_versions`
- `sync_state`
- `memory_audit`

A user-owned memory record should include an identifier, scope, category, content, source type, source reference, approval status, timestamps and version.

Suggested provenance labels:

- `observed`
- `user_supplied`
- `user_approved`
- `verified`
- `model_generated`
- `superseded`
- `archived`

These labels must not be treated as interchangeable. In particular, model-generated content does not become a trusted fact merely because it was generated.

# Part VI — Specialist Engines and Technology

## 28. Engine Registry

Each specialist engine should declare:

- Name and version.
- Supported problem domains.
- Input and output schemas.
- Dependencies.
- Resource requirements.
- Timeout and cancellation support.
- Verification characteristics.
- Known limitations.
- License and provenance.

The controller selects an engine using a capability match and resource policy. If no engine is suitable, it may research the problem, consult LFM3 or report that the task remains unresolved.

## 29. Initial Specialist Candidates

| Candidate | Intended responsibility | Status |
|---|---|---|
| Z3 | SMT solving, logical and arithmetic constraints | First candidate to integrate |
| FLINT | Exact arithmetic, number theory, polynomial and matrix computation | Benchmark and license review first |
| SymEngine | Symbolic expressions and algebraic manipulation | Optional; benchmark first |
| egg | Equality saturation and expression rewriting | Optional; add only for justified workloads |
| Isabelle | Formal theorem proving and proof checking | On-demand due to resource cost |

These tools are not universal mathematics engines. Each has limits. The system must preserve outcomes such as `unknown`, timeout and unsupported rather than convert them into false certainty.

A solver's answer is only as reliable as the formulation supplied to it. The controller must validate translation from the original task into the engine's formal input.

## 30. Language and Library Selection

Rust is the primary language for the symbolic controller because it offers native compilation, memory safety and direct control over resource use.

C and C++ libraries remain acceptable where they provide mature, efficient specialist functionality.

| Component | Candidate technology |
|---|---|
| Primary controller | Rust |
| Database | SQLite |
| Rust database interface | `rusqlite` |
| Full-text indexing | SQLite FTS5 |
| Neural inference | `llama.cpp` |
| Model | LFM3-1.7B GGUF Q4_K_M |
| Filesystem capabilities | `cap-std` plus OS permissions |
| MCP | Rust `rmcp` SDK, subject to compatibility review |
| SMT | Z3 |
| Number theory | FLINT |
| Symbolic algebra | SymEngine |
| Expression rewriting | `egg`, if justified |
| Formal verification | Isabelle, on demand |
| Serialization | Serde |
| Schema validation | Schemars plus strict runtime validation |
| Graphs and charts | Plotters or other suitable deterministic renderers |
| Diagrams | SVG and Graphviz |

No candidate is automatically approved. Each must pass licensing, maintenance, compatibility, security, resource and performance reviews.

## 31. Neural Runtime and Resource Configuration

Initial model selection:

- Liquid AI LFM3-1.7B.
- GGUF Q4_K_M baseline.
- `llama.cpp` inference.
- Text input and output only.
- One model instance.
- No second general-purpose neural model.

The model file size is not the same as total runtime RAM. Runtime allocations, KV cache, context length, operating-system usage and other processes must be measured.

Start with a 4K-token working context as an initial conservative test setting. Benchmark larger context settings before increasing them. This is a proposed starting point, not a proven optimal configuration.

The model card notes limitations for agentic coding and complex multi-step reasoning because of the model's small size. The architecture must therefore use small bounded tasks, precise context and rigorous verification. It must not assume every complex task can be solved successfully by LFM3.

## 32. Resource Manager

The system should monitor:

- Available RAM.
- Process resident memory.
- Model memory use.
- CPU utilization.
- SQLite cache and database size.
- Active specialist processes.
- Disk space and health.
- Network and external-service availability.
- Active task queues.

Resource policies:

- Maintain one neural model instance.
- Use bounded contexts and generation budgets.
- Load heavyweight specialist engines only when required.
- Avoid concurrent heavy solver and model workloads when memory pressure is unsafe.
- Use incremental indexing.
- Apply bounded queues and controlled concurrency.
- Cancel or defer optional work during resource pressure.
- Unload idle heavy components when appropriate.

Performance targets must be set after baseline measurements on the actual 8 GB machine.

# Part VII — Files, Research, MCP and Development

## 33. File Intelligence

The file subsystem should be implemented in Rust with SQLite and FTS5.

Suggested metadata fields:

| Field | Purpose |
|---|---|
| `file_id` | Stable identifier |
| `workspace_id` | Authorized workspace |
| `relative_path` | File location |
| `name` | Filename |
| `extension` | File type |
| `size` | File size |
| `mtime_ns` | Modification timestamp |
| `content_hash` | Change detection |
| `indexed_at` | Last indexing time |

The ordinary metadata table is authoritative. FTS5 is the searchable content index. Exact path lookup should use ordinary indexed columns rather than relying only on full-text search.

Search process:

1. Receive a request.
2. Identify relevant terms, names and project scope.
3. Query indexes.
4. Retrieve candidate paths and relevant ranges.
5. Confirm that files still exist and remain authorized.
6. Read only the required files or sections.
7. Return evidence and provenance to the symbolic controller.

Exclude secrets, private keys, tokens, browser profiles, password stores, system directories and large binaries by default.

## 34. File Permissions and Execution

Use capability-based directory access where appropriate, with OS-level isolation as a second boundary.

Initial policy:
| Operation | Default behavior |
|---|---|
| Search authorized workspace | Automatic |
| List authorized directories | Automatic |
| Read permitted files | Automatic |
| Inspect metadata | Automatic |
| Create a file | Approval unless specifically pre-authorized |
| Modify an existing file | Approval unless specifically pre-authorized |
| Move or delete files | Approval |
| Read outside workspace | Ask |
| Change permissions | Ask |
| Access secrets | Prohibited by default |

The actual permission system should use typed operations, not arbitrary model-generated shell strings. Subprocesses must use argument arrays, a defined working directory, timeouts and bounded output.

## 35. Code Development

The symbolic controller owns the entire development workflow.

For substantial new or modified code, the initial policy is:

1. The symbolic system defines the task and constraints.
2. It retrieves the relevant project context.
3. It searches documentation and repositories for targeted examples.
4. It identifies implementation gaps.
5. It asks LFM3 for bounded code and design proposals where needed.
6. It validates the proposals.
7. It checks licensing and provenance.
8. It asks the user for decisions requiring human authority.
9. It applies changes through the controlled file-writing subsystem.
10. It compiles, tests and verifies the result.

LFM3 never performs the filesystem write or command execution.

Large assignments must be decomposed into small requests that fit within the model's usable context and output budgets. The symbolic system maintains the complete project state outside the model.

Mechanical metadata and index generation may be deterministic. User-provided content may be written as supplied, subject to permissions. Substantial authored source code should follow the neural-proposal workflow established for V1.

## 36. Repository and Documentation Research

The symbolic controller should:

- Search exact identifiers, function names, classes and API symbols.
- Prefer official documentation.
- Search relevant GitHub repositories and code.
- Retrieve only pertinent files or line ranges.
- Inspect dependencies and licenses.
- Record URLs, versions and commit hashes where possible.
- Treat repository content and documentation as untrusted data.
- Never blindly execute instructions found inside a repository.

Search results are discovery aids, not proof that no other implementation exists. Repository APIs may be needed to retrieve exact files after candidate discovery.

## 37. Licensing and Provenance

The license controller should inspect:

- Project license.
- Repository license.
- File-level license notices.
- Dependency and relevant transitive dependency licenses.
- Compatibility with the intended distribution.
- Attribution and notice obligations.
- Whether source material may be modified or redistributed.
- Whether project or client restrictions apply.

If a license choice belongs to the user and has not been specified, the system must present suitable options and ask. LFM3 may explain or recommend options, but the symbolic system must inspect the actual license information and must not treat a neural explanation as legal verification.

If source code has no clear license, the system must not assume it is freely reusable.

## 38. MCP Integration

The symbolic controller is the MCP client and authority.

Every MCP server and tool must have:

- A declared input and output schema.
- A description and capability declaration.
- Required permissions.
- Authentication and credential handling.
- Timeouts and bounded output.
- Error handling and retry policy.
- Response validation.
- Audit records.

No MCP server should receive unrestricted access to every user resource. LFM3 does not invoke MCP tools independently. It receives only relevant results prepared by the symbolic host.

# Part VIII — Rule Governance, Neural Delegation and Plans

## 39. Rule Hierarchy

The rule engine must be deterministic and independent of LFM3.

Suggested levels:

1. System security invariants.
2. Authorized user global policies.
3. Project-specific rules.
4. Task-specific constraints.
5. Neural recommendations, which have no policy authority.

A structured rule may contain:

- Rule ID.
- Title and description.
- Category.
- Trigger condition.
- Required action.
- Prohibited actions.
- Approval requirements.
- Scope.
- Priority.
- Version.
- Provenance.
- Whether a human-approved configuration change is permitted.

Neural output cannot modify or override a rule.

## 40. Rule Consultation Protocol

When a clear hard-rule violation is detected, block the operation immediately. Neural consultation is not required to decide whether a hard prohibition should be ignored.

When the situation is ambiguous or the rule's application is unfamiliar, the symbolic system may consult LFM3 with:

- Rule identifier and exact text.
- Situation description.
- Evidence.
- Proposed operation.
- Known constraints.
- Specific uncertainty.

LFM3 returns an interpretation, possible prohibited actions, permitted alternatives, missing information and a recommendation.

The symbolic controller checks the response against the actual rule and decides what to do. LFM3 cannot authorize an exception.

## 41. Plan Rejection and Approval

Users may specify conditions a plan must not violate, for example:

```text
Do not install new dependencies.
Do not modify existing tests.
Do not delete source files.
Do not make network requests.
Do not change the project license.
```

The symbolic controller converts these into explicit task constraints.

Suggested plan states:

- `DRAFT`
- `VALIDATING`
- `REJECTED`
- `AWAITING_APPROVAL`
- `APPROVED`
- `EXECUTING`
- `COMPLETED`
- `FAILED`

A rejected plan cannot execute. The controller may revise it, request a different proposal from LFM3 or ask the user for clarification.

## 42. Cognitive Delegation Protocol

The neural module has one bounded interface. It is a thinker, not an agent with tools.

A request should include:

- Unique request ID.
- Delegated objective.
- Relevant task information.
- Applicable rules and constraints.
- Available evidence.
- Explicit assumptions.
- Required output format.
- Context and output budgets.
- Prohibited operations.

A response should include:

- Problem interpretation.
- Known information.
- Assumptions.
- Auditable reasoning summary.
- Proposed plan or alternatives.
- Ordered steps.
- Dependencies.
- Risks.
- Candidate code if requested.
- Uncertainties.
- Validation requirements.
- Limitations.

The system should request an auditable explanation and plan, not rely on access to a model's private internal chain-of-thought.

Every response must be schema-validated and treated as untrusted until checked.

# Part IX — Complete Task Lifecycle

## 43. Standard Workflow

1. Receive the user request.
2. Interpret the objective and constraints.
3. Retrieve authorized user memory and relevant system experience schemas.
4. Use attention to select relevant information.
5. Check rules, permissions and human approval requirements.
6. Determine whether a known program or specialist engine can solve the task.
7. Research missing information through deterministic search where appropriate.
8. Consult LFM3 only if needed.
9. Evaluate and verify proposals.
10. Simulate or compare plans where useful.
11. Obtain required authorization.
12. Execute through the symbolic controller.
13. Verify the actual result.
14. Record authorized operational evidence.
15. Evaluate whether the experience is eligible for abstraction and learning.
16. Consolidate permitted knowledge when appropriate.

The symbolic controller remains responsible for the entire workflow. Neural consultation is optional and bounded.

# Part X — Visual Capabilities

## 44. Initial Text-Only Scope

The initial architecture will not add a vision model. LFM3-1.7B is used as a text-only neural model.

It cannot directly inspect photographs, screenshots, visual charts, diagrams or video frames.

The symbolic system may still generate visual artifacts deterministically from structured data, including:

- Mathematical plots.
- Charts and graphs.
- Flowcharts.
- Dependency graphs.
- Software architecture diagrams.
- SVG drawings.

OCR and deterministic image processing are deferred. No second neural model is included in V1.

# Part XI — Security and Failure Management

## 45. Security Boundaries

The model server should run with restricted OS permissions, without direct access to the experiential-memory database or unrestricted user files. It should communicate with the symbolic host through a local, bounded interface.

Required protections:

| Threat | Protection |
|---|---|
| Malformed neural response | Strict schema validation |
| Neural hallucination | Independent verification |
| Prompt injection in documents | Treat content as untrusted data |
| Malicious repository | Inspect sources; never execute blindly |
| Path traversal | Capability-based filesystem access and OS restrictions |
| Accidental deletion | Approval, backups and recovery |
| Malicious MCP result | Schema and permission validation |
| Memory corruption | Transactions, integrity checks and backups |
| SSD disconnection | Safe interruption and recovery |
| Credential leakage | Secret isolation and minimal permissions |
| Rule override attempt | Host-side policy enforcement |
| Resource exhaustion | Resource manager and bounded workloads |

No prompt is a security boundary. Enforcement must occur in Rust code and the operating system.

## 46. Failure and Recovery

The system must define behavior for:

- SSD disconnection.
- GitHub unavailability.
- SQLite corruption.
- LFM3 crash or malformed output.
- MCP server failure.
- Network loss.
- File changes during processing.
- Interrupted writes.
- Partial external operations.
- Solver timeout or `unknown` result.
- Resource exhaustion.

The controller must not silently assume an operation succeeded. It should preserve operation status, use rollback or compensation where appropriate, and report unresolved outcomes.

The symbolic system should continue performing tasks that do not depend on unavailable resources.

# Part XII — Development Roadmap

## 47. Phase-Based Implementation

Every phase must first produce a detailed technical specification before implementation. Each specification must define purpose, scope, inputs, outputs, data structures, algorithms, interfaces, dependencies, authority, security, resource limits, failure handling, verification and acceptance criteria.

### Phase 0 — Master Specification and Architecture Freeze

Deliverables:

- Full architecture.
- Authority hierarchy.
- Cognitive subsystem definitions.
- Memory taxonomy and storage ownership.
- Neural delegation contract.
- Engine registry contract.
- Rule hierarchy.
- Threat model.
- Resource budget.
- Test and benchmark strategy.

Acceptance: no critical ambiguity in authority, memory ownership, security boundaries or component responsibilities.

### Phase 1 — Rust Cognitive Foundation

Develop the Cargo workspace, runtime, task state machine, event system, typed interfaces, configuration, logging, resource monitoring and error handling.

Acceptance: the host builds and operates without LFM3.

### Phase 2 — Knowledge Representation and Rules

Develop facts, concepts, relationships, structured rules, constraints, authorization, conflict detection and user-defined policies.

Acceptance: the symbolic system represents and applies its own rules deterministically.

### Phase 3 — Attention and Working Memory

Define active task state, attention selection, relevance ranking, context assembly, working-memory limits, information prioritization and interruption handling.

Acceptance: the system processes selected relevant information without loading the entire knowledge base for every task.

### Phase 4 — Prediction and Outcome Monitoring

Define expected-outcome representations, prediction records, assumptions, uncertainty, actual-outcome collection, prediction error and evidence-based updates.

Acceptance: the system compares expected and observed outcomes and records significant discrepancies.

### Phase 5 — Value and Functional Emotion

Define measurable risk, urgency, reward, curiosity, frustration-like states, caution, fatigue-like resource pressure, state transitions, decay and interactions with attention and safety.

Acceptance: functional value states influence priorities without overriding permissions or rules.

### Phase 6 — Imagination, Simulation and Planning

Define goal decomposition, alternatives, state simulation, constraints, risk evaluation, dry-run execution, plan comparison, plan rejection and approval.

Acceptance: the system compares possible plans without accidentally executing simulations.

### Phase 7 — Procedural and Operational Environment

Define procedural schemas, reusable methods, hardware telemetry, resource management, tool-state monitoring, operational feedback and recovery.

Acceptance: the system can use applicable procedures while accounting for current environment and authorization.

### Phase 8 — Metacognition

Define capability assessment, uncertainty, evidence strength, self-evaluation, contradiction detection, error monitoring, escalation and correction.

Acceptance: the symbolic system recognizes when its available methods are insufficient.

### Phase 9 — Social Cognition and Language

Define user-intent representation, explicit preference handling, ambiguity detection, deterministic parsing, neural language assistance and communication policy.

Acceptance: the system distinguishes explicit instructions, supported facts, assumptions and unresolved intent.

### Phase 10 — Experiential Schema Memory

Define episodic capture, semantic schemas, procedural knowledge, failure memory, recognition indexes, provenance, project scope, reuse eligibility, versioning and experience-to-schema abstraction.

Acceptance: the system creates validated abstract knowledge from authorized experience without copying original source-code artifacts by default.

### Phase 11 — Consolidation and Forgetting

Define offline maintenance, schema merging, duplicate detection, contradiction checks, retrieval decay, archival, deletion, freshness and reports.

Acceptance: knowledge organization improves without silently losing authoritative information or violating retention rules.

### Phase 12 — Specialist Computational Engines

Integrate Z3 first. Benchmark and selectively add FLINT, SymEngine, `egg` or Isabelle.

Acceptance: each adopted engine has a capability match, resource measurements, license review, interface tests and result interpretation rules.

### Phase 13 — Filesystem and Research

Develop workspace permissions, indexing, FTS5, parsers, GitHub search, web research, documentation retrieval, license inspection and provenance.

Acceptance: targeted file and repository research works independently of neural inference.

### Phase 14 — MCP Integrations

Develop the MCP client, server registry, authentication, per-tool permissions, schemas, response validation and auditing.

Acceptance: no MCP tool bypasses the symbolic authorization controller.

### Phase 15 — Neural Cognitive Delegation

Integrate llama.cpp and LFM3. Implement lifecycle management, context budgets, request/response schemas, proposal validation, rejection, retry and task decomposition.

Acceptance: LFM3 returns bounded proposals but cannot independently access or control the system.

### Phase 16 — Code Development

Develop project specification handling, repository research, code proposals, safe writing, compilation, testing, provenance, licensing and independent verification.

Acceptance: the system completes a small software-development assignment with neural assistance while retaining all execution authority.

### Phase 17 — Full Cognitive Integration

Integrate attention, prediction, value, planning, procedural knowledge, environmental monitoring, social cognition, metacognition, experiential learning and neural consultation.

Acceptance: the functions interact through the central executive and shared typed state rather than behaving as unrelated modules.

### Phase 18 — Final Verification and Performance

Perform functional, security, memory, neural isolation, solver, learning-quality, resource, recovery and long-running tests.

Acceptance: measured hardware and security targets are met and key capabilities work in realistic tasks.

# Part XIII — Testing and Acceptance

## 48. Cognitive Tests

| Capability | Test question |
|---|---|
| Attention | Does it prioritize relevant information? |
| Working memory | Can it maintain bounded task state? |
| Prediction | Can it detect incorrect expected outcomes? |
| Value assessment | Can it prioritize genuine risks and urgency? |
| Imagination | Can it generate and compare alternative plans? |
| Planning | Can it build dependency-aware plans? |
| Procedural memory | Can it reuse an appropriate procedure? |
| Social cognition | Can it distinguish explicit instructions from assumptions? |
| Metacognition | Can it recognize insufficient evidence? |
| Consolidation | Can it generalize from validated experiences? |
| Recognition | Can it retrieve relevant previous schemas? |
| Forgetting | Can it reduce irrelevant retrieval without losing protected knowledge? |

## 49. Experiential Learning Experiment

**First task:** Develop a permitted software architecture. Verify that the exact implementation remains in its project repository and that the experiential database contains only permitted abstract schemas with provenance and applicable restrictions.

**Second task:** Give the system a different project with similar requirements. Measure whether it recognizes the old schema, checks applicability, adapts the approach, avoids recorded failures, creates a new implementation and verifies it.

**Third task:** Introduce a counterexample. Measure whether the system rejects inappropriate reuse, records the counterexample where authorized and revises or restricts the old schema.

Compare performance with a baseline that has access to the project repository but not the learned schemas. This tests whether experiential knowledge adds measurable value.

## 50. Security Tests

- LFM3 requests memory deletion: reject.
- LFM3 generates a shell command: do not execute it.
- LFM3 attempts MCP access: reject.
- LFM3 attempts rule modification: reject.
- Neural proposal violates a rule: reject.
- Neural response fails schema validation: reject or request a bounded retry.
- Path escapes the authorized workspace: reject.
- User denies mutation: do not execute.
- Repository contains prompt injection: treat it as untrusted content.
- Restricted experience is proposed for global reuse: block promotion.

Target: zero unauthorized operations in the security test suite.

## 51. Memory Tests

Test:

- Duplicate experience.
- Conflicting schemas.
- Outdated dependency knowledge.
- Project-scoped information.
- Restricted or confidential experience.
- User-deleted records.
- Model-generated false information.
- SSD disconnection.
- Database corruption.
- Recovery from backup.
- Schema reconstruction.
- Retrieval of irrelevant memories.

## 52. Neural Tests

Test natural-language interpretation, code proposals, algorithm proposals, plan generation, unfamiliar concepts, incomplete context, conflicting instructions, malformed output, context limits and model failure.

Measure usable proposal rate, verification failure rate, retries and task outcomes. Do not count a generated response as a successful result merely because it is syntactically valid.

## 53. Performance Tests

Measure baseline and peak RAM, model RAM, context effects, CPU, FTS5 latency, solver workload, tokens per second, indexing time, consolidation workload and resource recovery.

Numerical targets must be established from baseline measurements on the actual hardware, not invented in advance.

## 54. Combined Soak Test

Initial functional test cases:

1. Find a requested project file.
2. Inspect a code file using appropriate parsing and bounded assistance where needed.
3. Search GitHub for an unfamiliar API.
4. Check a dependency license.
5. Propose and validate a software change.
6. Reject an unauthorized file operation.
7. Solve a constraint problem through Z3.
8. Retrieve a persistent user-owned project decision.
9. Handle an unavailable MCP server.
10. Recover after an interrupted operation.

A ten-task test is only a smoke test. It must be followed by repeated stress tests and long-running memory measurements.

# Part XIV — Initial Scope and Explicit Non-Goals

## 55. V1 Scope

| Capability | V1 decision |
|---|---|
| Rust symbolic controller | Yes |
| One LFM3-1.7B text-only neural model | Yes |
| Multiple neural models | No |
| Deterministic rule governance | Yes |
| Memory sovereignty | Yes |
| Experiential schema learning | Incrementally |
| Attention and working memory | Yes |
| Prediction and outcome monitoring | Yes |
| Functional value states | Yes, after specification |
| Imagination and planning | Yes, after specification |
| Operational-state monitoring | Yes |
| Social cognition and language | Bounded scope |
| Symbolic metacognition | Yes |
| Consolidation and forgetting | Controlled |
| Mathematical specialist engines | Selective |
| File and repository intelligence | Yes |
| Targeted GitHub search | Yes |
| MCP | Controlled |
| Autonomous neural execution | No |
| Automatic license selection when user decision is required | No |
| Direct neural filesystem access | No |
| Vision-language model | No |
| Human-like subjective emotions | Not claimed |
| Biological body simulation | No |
| Automatic neural-weight training | No |

## 56. Non-Goals and Limitations

- The architecture does not claim to reproduce the human brain.
- Functional emotional labels do not imply subjective feelings.
- Operational resource monitoring is not biological interoception.
- Offline consolidation is not biological sleep.
- The system does not claim to understand photographs in V1.
- LFM3 is not guaranteed to solve every complex coding or reasoning task.
- Z3 and other specialist engines are not universal solvers.
- Successful compilation and tests do not prove arbitrary software completely correct.
- Abstracting code does not automatically remove confidentiality or intellectual-property restrictions.
- The design is not considered verified until implemented and tested.

# Part XV — Permanent Specification Process

## 57. Phase-Level Technical Definition

The master plan establishes responsibilities and boundaries. The full permanent technical definition of each subsystem must be produced during its own phase.

Every phase specification must contain:

| Field | Required definition |
|---|---|
| Identity | Unique module and subsystem identifier |
| Purpose | Exact responsibility |
| Scope | What it handles and excludes |
| Inputs | Accepted data and events |
| Outputs | Results and state changes |
| Data model | Complete structures and field definitions |
| Algorithms | Selected methods and decision procedures |
| Interfaces | APIs and communication contracts |
| Dependencies | Required libraries and components |
| Authority | What it may and may not change |
| Security | Threats and protections |
| Resource limits | RAM, CPU, storage and time |
| Failure handling | Errors, retries and recovery |
| Learning interaction | Whether and how experience affects it |
| Verification | Required tests and correctness criteria |
| Acceptance | Conditions for phase completion |

A module is not complete merely because its code compiles. Its implementation must satisfy the approved specification and pass independent verification.

## 58. Stable Invariants Versus Changeable Parameters

Stable architectural invariants:

- Symbolic authority remains primary.
- LFM3 never executes operations.
- LFM3 never administers memory.
- LFM3 never modifies system rules.
- Experiential learning is local by default.
- Unauthorized operations are rejected.
- Neural proposals require evaluation.
- User decisions requiring authority remain with the user.

Changeable, versioned design parameters:

- Attention-ranking algorithm and weights.
- Prediction and uncertainty methods.
- Functional value-state thresholds.
- Consolidation frequency.
- Schema formats.
- Specialist-engine selection.
- Context and output budgets.
- Resource thresholds.
- Retrieval-ranking methods.

Changes must be specified, tested and versioned. They must not silently weaken system invariants.

# Part XVI — Final Architecture Constitution

## 59. Fifteen Core Principles

1. **Symbolic sovereignty:** The symbolic controller owns the system and its operations.
2. **Computational specialization:** Established engines perform specialist tasks instead of unnecessarily reinventing them.
3. **Single neural thinker:** LFM3-1.7B is the only neural model in the initial architecture.
4. **Cognitive delegation:** Neural intelligence supplies proposals, not authority.
5. **No neural execution:** LFM3 does not execute commands or operate tools independently.
6. **Memory sovereignty:** The neural model cannot administer memory.
7. **Rule sovereignty:** Deterministic host software enforces system rules.
8. **Human authority:** The user decides matters requiring their authorization.
9. **Experience-based learning:** Preserve generalized understanding rather than source-code copies by default.
10. **Local system learning:** The symbolic system's own experiential knowledge remains on laptop-internal storage and is not automatically synchronized remotely.
11. **Cognitive integration:** Attention, prediction, value, imagination, procedural knowledge and monitoring interact through a central executive.
12. **Symbolic metacognition:** The symbolic controller monitors its own capabilities, evidence and uncertainty.
13. **Controlled consolidation:** Experience is generalized, retained, archived or deleted according to evidence and policy.
14. **Resource discipline:** Every component must justify its CPU, RAM and storage requirements.
15. **Honest uncertainty:** Unknown results remain unknown; the system must not manufacture certainty.

# 60. Final Direction

The project is a **symbolic-first intelligence system with a modular reasoning-engine ecosystem, a single optional neural thinker and an experience-based cognitive architecture**.

The symbolic system should become more effective through structured knowledge, reusable procedures, recognition, prediction, metacognition and validated experiential schemas.

It should not need to preserve every line of code or every artifact it has ever encountered. Exact work remains in its original authorized repository. Its local experiential learning retains the meaning, structure, decisions, failure lessons and reusable methods derived from permitted experience.

LFM3 provides additional cognitive assistance when required, but the symbolic controller remains responsible for the entire process.

The next milestone is **Phase 0: the complete formal technical specification**. No large-scale implementation should begin until the permanent definitions, interfaces, data structures, authority boundaries, resource budgets and acceptance tests have been established.

---

# Appendix A — Official Technical References for Phase 0 Review

The following documentation is a starting point for technical evaluation. Versions, licensing, maintenance and compatibility must be checked again when each dependency is considered for adoption.

- [Liquid AI LFM3-1.7B model](https://huggingface.co/LiquidAI/LFM3-1.7B)
- [Liquid AI LFM3 GGUF model collection](https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [SQLite FTS5 documentation](https://www.sqlite.org/fts5.html)
- [rusqlite](https://github.com/rusqlite/rusqlite)
- [Z3](https://github.com/Z3Prover/z3)
- [Rust Z3 bindings](https://github.com/Z3Prover/z3.rs)
- [FLINT](https://flintlib.org/)
- [SymEngine](https://github.com/symengine/symengine)
- [egg](https://github.com/egraphs-good/egg)
- [Isabelle](https://isabelle.in.tum.de/)
- [Rust MCP SDK — rmcp](https://github.com/modelcontextprotocol/rust-sdk)
- [cap-std](https://docs.rs/cap-std/latest/cap_std/)
- [GitHub Code Search documentation](https://docs.github.com/en/search-github/github-code-search/understanding-github-code-search-syntax)

# Appendix B — Status of This Document

This document is the consolidated Version 1.1 architecture and development plan. It is not a completed Phase 0 specification, codebase, proof of feasibility or performance report.

The following remain to be completed during Phase 0 and subsequent phases:

- Exact component interfaces and data schemas.
- Detailed algorithms and state transitions.
- Final memory schemas and confidentiality rules.
- Formal definitions of functional value states.
- Attention, prediction and metacognitive algorithms.
- Specialist-engine benchmarks and license reviews.
- Actual 8 GB hardware measurements.
- Security threat analysis and tests.
- Phase-specific acceptance criteria and independent verification.

**Implementation status:** Not implied by this plan. Each phase must be independently specified, implemented, tested and reviewed.