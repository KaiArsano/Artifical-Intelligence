# Phase 0 — Master Specification and Architecture Freeze

> **Status:** Proposed freeze candidate — owner approval and independent verification pending  
> **Specification version:** 1.0.1-draft  
> **Baseline:** Master Architecture and Development Plan, Version 1.1  
> **Phase:** 0 — Master Specification and Architecture Freeze  
> **Target:** CPU-first Linux laptop, approximately 8 GB RAM  
> **Last updated:** 2026-12-31  
> **Normative language:** MUST / MUST NOT express invariants or mandatory requirements; SHOULD / SHOULD NOT express strong defaults; MAY expresses an option. A MUST in this document is a proposed specification requirement until the owner approves this version.

## 1. Identity and purpose

### 1.1 System identity

The system is a **symbolic-first hybrid intelligence system**. Its primary controller is a custom Rust host that owns task interpretation, knowledge and rules, cognition orchestration, memory governance, permissions, tool access, execution, verification and recovery. Existing specialist computational engines may provide bounded capabilities. One optional neural thinker may provide proposals.

The system is software. Brain-inspired names such as attention, working memory, prediction, functional emotion, imagination, metacognition, consolidation and forgetting describe engineered functions. They do not assert biological equivalence, subjective consciousness, human feelings or a biological body.

### 1.2 Purpose

The system is intended to:
1. Solve tasks deterministically where programmed rules, structured knowledge, algorithms or specialist engines suffice.
2. Coordinate bounded specialist computation instead of needlessly reimplementing mature capabilities.
3. Consult one bounded text-only neural thinker when flexible interpretation or exploration is useful.
4. Keep policy, memory, tool, execution and verification authority in the symbolic Rust host.
5. Learn reusable, provenance-aware abstractions from authorized experience without copying exact project artifacts by default.
6. Operate usefully when the neural thinker, a specialist engine, network, MCP server or optional storage is unavailable.
7. Operate within measured CPU, RAM and storage constraints on the declared target environment.

### 1.3 Intended users and operating context

The primary operator is the authorized user/owner. Project-specific users, services and collaborators receive only explicit scoped capabilities. The initial deployment is a single-user, local Linux environment; multi-user hosting, remote administration and multi-tenant isolation are not V1 assumptions.

### 1.4 Scope and non-goals

**In scope for the architecture:** Rust symbolic host; cognition executive; knowledge and deterministic rules; separate memory ownership domains; one optional neural thinker (Liquid AI LFM3-1.7B, text-only, through llama.cpp); governed specialist engines; controlled filesystem and MCP interfaces; human authorization; security and privacy boundaries; bounded resource management; audit, failure and recovery semantics; reproducible verification.

**Out of scope for V1:** multiple neural models; vision or multimodal models; neural tool use or autonomous execution; neural memory/rule administration; automatic neural-weight training; autonomous license selection where the user owns the decision; unrestricted shell access; automatic cloud synchronization of system-owned experiential memory; OCR and deterministic image processing; claims of human subjective emotions, biological brain equivalence or general intelligence; guarantees of perfect correctness, legal compliance or 8 GB feasibility before measurement.

Phase 0 is documentation and specification only. It creates no Rust runtime, model integration, database, MCP client, engine adapter, sandbox implementation, benchmark result or production security claim.

## 2. Normative architecture invariants

The following are stable architecture constraints and MUST NOT be weakened by implementation, prompts, neural output, specialist output or configuration:

| ID | Invariant | Required enforcement |
|---|---|---|
| INV-01 | The symbolic Rust host is authoritative. | Host-owned state machine, typed APIs, policy checks and execution control. |
| INV-02 | The neural thinker is optional and bounded; it proposes but does not govern. | Proposal-only interface; host decides whether to consult, accept, reject or ignore output. |
| INV-03 | The only planned neural model in V1 is Liquid AI LFM3-1.7B, text-only, through llama.cpp. | Model allowlist and deployment configuration; no second model silently substituted. |
| INV-04 | The thinker MUST NOT execute commands, access files or MCP, modify persistent memory/rules/permissions, or approve its own actions. | OS isolation plus host API design; no prompt-only enforcement. |
| INV-05 | User-owned persistent memory and system-owned local experiential memory are separate ownership domains. | Separate stores/namespaces, authorization, provenance and lifecycle rules; no implicit cross-domain writes. |
| INV-06 | System-owned experiential memory remains on laptop-internal storage by default and MUST NOT automatically synchronize to remote services. | Local-only storage policy and network boundary. |
| INV-07 | Project artifacts remain in their original authorized repositories/storage. | Memory stores references and permitted abstractions, not source-artifact copies by default. |
| INV-08 | Consequential actions require the applicable human-authorization policy. | Typed action classification, scoped grants and host-enforced approval gates. |
| INV-09 | Specialist engines are not pre-approved by name. | Capability, interface, security, resource, provenance, maintenance and licensing evaluation before admission. |
| INV-10 | Unknown, timeout, unsupported, incomplete and externally ambiguous outcomes remain distinct from success. | Explicit result algebra; no optimistic success defaults. |
| INV-11 | Prompts and model-generated explanations are not security controls or proof. | Host and operating-system enforcement; independent validation. |
| INV-12 | Failure of the neural component MUST NOT disable deterministic host capabilities unrelated to it. | Optional, lazy, fail-closed neural adapter and non-neural test suite. |

Any proposed change to these invariants requires an explicit owner-reviewed ADR that names the invariant, rationale, threat/resource/licensing impact, migration plan and verification changes. An implementation change or a new prompt is not an amendment.

## 3. Authority, trust and decision ownership

### 3.1 Authority hierarchy

1. System security invariants enforced in host code and OS controls.
2. Explicitly authorized user-wide policies and grants.
3. Project policies and workspace capabilities.
4. Task constraints and user instructions.
5. Validated specialist-engine observations, interpreted within each engine's declared semantics.
6. Neural proposals and untrusted external content.

A lower layer cannot override a higher layer. Specialist results are evidence, not permissions. Neural proposals have no policy or operational authority. Retrieved documents, repository files, web pages, MCP payloads and model output are untrusted data until validated.

### 3.2 Responsibility allocation

| Decision/action | Owner |
|---|---|
| Task state, decomposition and method selection | Symbolic host |
| Rule interpretation and conflict resolution | Deterministic rule/policy subsystem; escalate unresolved user-owned decisions |
| Whether to call LFM3 | Symbolic host under policy and resource gates |
| Proposal acceptance/rejection | Symbolic host, with independent evidence checks |
| Engine admission and invocation authorization | Host registry and policy; owner approves adoption as required |
| Reading/writing files and invoking MCP | Host-controlled adapters only |
| User-owned memory choices and deletion | User, enacted by host |
| System experiential-memory extraction, promotion, retention | Host-controlled lifecycle under approved policy |
| Consequential actions | Human approval under Section 8 |
| Verification outcome | Evidence-based verification subsystem; not model confidence |
| Changes to stable invariants | Repository owner through ADR and review |

### 3.3 Result epistemics

The system MUST distinguish:
- `ESTABLISHED`: supported by adequate evidence or valid derivation under explicitly stated assumptions.
- `DISPROVED`: refuted under stated assumptions by an appropriate counterexample or derivation.
- `UNKNOWN`: neither established nor disproved by available methods.
- `INCOMPLETE`: work was interrupted or only partly completed.
- `UNSUPPORTED`: the required method, format or capability is unavailable.

A confidence estimate, ranking, model self-report or solver timeout MUST NOT be converted into `ESTABLISHED`.

## 4. Cognition architecture and component responsibilities

### 4.1 Executive cycle

The Rust executive owns a typed task state and coordinates the following cycle:

1. Receive an input/observation and create a task envelope.
2. Parse explicit goals, scope and constraints; identify ambiguity.
3. Retrieve only authorized, relevant user memory, local experience and artifacts.
4. Apply policy and classify risk before considering any operation.
5. Select deterministic methods and specialist capabilities.
6. Consult LFM3 only when needed and allowed; pass a minimal sanitized context.
7. Validate each returned proposal against schemas, evidence, policies and capability limits.
8. Construct and compare plans; simulated operations remain non-executable.
9. Obtain user authorization for any action requiring it.
10. Execute only through host-owned typed adapters.
11. Observe actual outcomes and verify postconditions.
12. Record authorized evidence and evaluate whether an experience abstraction is eligible.
13. End, suspend or recover task state explicitly.

Security denial, cancellation, approval, resource pressure and failure may interrupt any step. No neural response advances a task directly into an execution state.

### 4.2 Component responsibilities and authority

| Component | Responsibility | Allowed state/action | Explicit boundary |
|---|---|---|---|
| Runtime / executive | Lifecycle, orchestration, configuration and shutdown | Own task lifecycle | Does not delegate authority to model |
| Task interpreter | Parse request into goals, constraints, questions and expected outputs | Create task representation | Uncertain intent remains uncertain |
| Task manager / state machine | Track task graph, dependencies and state transitions | Update task state | Only valid host transitions |
| Knowledge representation | Store facts, concepts, relations, schemas and provenance | Read/write authorized knowledge | Facts retain source and status |
| Rule / policy engine | Evaluate hierarchy, conflicts, prohibitions and grants | Permit, deny or escalate | Model cannot modify policy |
| Attention controller | Select relevant facts, documents and schemas | Rank within security constraints | Cannot deprioritize hard security rules |
| Working memory | Bounded active task context | Temporary RAM state | Not persistent memory |
| Prediction controller | Record expected outcomes, assumptions and uncertainty | Compare prediction to observation | Prediction is not fact |
| Value/risk controller | Compute measurable urgency, risk, resource and priority signals | Influence scheduling and caution | No signal grants permission |
| Imagination / planner | Generate alternatives, dependencies and dry-run state transitions | Produce non-executable plans | Simulation cannot execute |
| Metacognitive controller | Assess capability, evidence, contradictions and unknowns | Escalate, stop or change method | Host-owned, not neural self-approval |
| Engine registry | Discover and select approved specialist engines | Invoke bounded adapters after authorization | Candidate engines are untrusted until admitted |
| File intelligence | Search, read and, when allowed, write authorized paths | Host-controlled file operations | No model-side file descriptor or path access |
| Research controller | Search sources and retrieve references | Return provenance-bearing source records | External content is untrusted |
| MCP controller | Discover, authorize, invoke and validate tools | Per-server/per-tool capabilities | Model cannot call MCP |
| Neural adapter | Request bounded LFM3 proposals and parse responses | Local IPC to isolated inference process | No tool, file, memory or policy authority |
| Memory controller | Enforce user/system/artifact ownership boundaries | Store-specific access | No cross-domain silent copying |
| Experiential learning | Capture permitted events and propose validated abstractions | Local system-owned experience only | No automatic global promotion |
| Execution controller | Execute authorized typed actions | Approved operations only | No arbitrary model-generated shell string |
| Verification controller | Check preconditions, postconditions, provenance and test evidence | Assign evidence-backed result labels | Successful execution is not proof of correctness |
| Recovery controller | Handle interruption, rollback/compensation and reconciliation | Recovery actions under same permissions | Unknown external side effects remain unresolved |
| Social cognition | Represent user intent, explicit preferences, ambiguity, interaction context and decisions reserved to the user | Host-owned intent model; supplies structured interpretations to the task interpreter, policy engine and memory controller | Does not infer private mental states; speculative preferences are not persisted as user facts; user-owned decisions remain with the user (Phase 9) |
| Language processing | Apply deterministic parsing to known commands, identifiers and structured inputs; request bounded neural assistance for unfamiliar or ambiguous language | Host-owned parser and language coordinator; may send minimized context to the neural adapter and receives proposal-only interpretations | Neural interpretation is advisory; explicit instructions, assumptions and unknown intent remain distinct (Phase 9) |
| Procedural knowledge | Represent reusable procedures with preconditions, steps, invariants, dependencies, failure conditions, recovery and verification methods | Host-owned procedure registry; planner selects candidate procedures and rechecks them against current environment, permissions and resource state | A remembered procedure never grants a permission or bypasses fresh authorization; schema learning is coordinated with ESM (Phases 7 and 10) |
| Operational-environment monitor | Observe CPU/RAM/disk, process and service state, model/engine availability, network/storage status, queues and errors | Host-owned telemetry and resource controller; informs attention, value/risk assessment, planning, execution and recovery | Observations are evidence with freshness/source; telemetry can defer or stop work but cannot grant permission (Phase 7) |
| Consolidation controller | Review eligible experience records, propose schema merge/revision, detect duplicates and contradictions, revalidate freshness and update recognition indexes | Host-owned offline/on-demand maintenance; consumes validated experience and sends changes through memory/provenance controls | Model may propose an abstraction but cannot write, promote or approve it; consolidation cannot cross ownership/reuse boundaries (Phase 11) |
| Forgetting and retention controller | Manage retrieval decay, archival and authorized deletion as distinct lifecycle operations | Host-owned retention policy; coordinates with the memory controller, provenance/audit records and user deletion instructions | Decay is not deletion; system cleanup cannot delete user memory, project artifacts, rules or protected records; deletion requires the owning authority (Phase 11) |

### 4.3 Cognitive-function ownership and phase interactions

The following cross-cutting functions are explicit host-owned subsystems. They participate in the executive cycle rather than acting as autonomous agents.

| Function | Primary owner | Inputs and interactions | Outputs / permitted effects | Later phase |
|---|---|---|---|---|
| Social cognition | Rust task interpreter and social-context service | User messages, explicit preferences, prior authorized interaction context; coordinates with language processing, task interpretation and memory ownership checks | Structured intent, ambiguity, preference evidence and clarification requirements | Phase 9 |
| Language processing | Rust deterministic parser and language coordinator; optional neural adapter for bounded assistance | Structured syntax and known command grammars first; only unresolved language is sent through the host-controlled neural protocol | Parsed command/intent or advisory alternative interpretations with assumptions and uncertainty | Phase 9 |
| Procedural knowledge | Rust procedure registry and planner | Approved procedures, current task, environment telemetry, resource state and scoped capabilities | Candidate procedure and required preconditions, checks, steps, recovery and verification | Phase 7; schema learning in Phase 10 |
| Operational-environment monitoring | Rust telemetry/resource controller | OS and service observations, resource counters, storage/network/model/engine status | Freshness-labelled environment state, pressure signals and availability events for attention/planning/recovery | Phase 7 |
| Consolidation | Rust experiential-memory lifecycle controller | Completed eligible experience, provenance, validation history, counterexamples and scope | Candidate merge/revision or approved schema update after host validation | Phase 11 |
| Forgetting and retention | Rust memory/retention controller | Ownership domain, retention rules, freshness, retrieval history and explicit deletion requests | Retrieval decay, archival or authorized deletion as distinct outcomes | Phase 11 |

These components do not receive independent execution authority. Social cognition cannot invent user consent; procedural memory cannot grant capabilities; telemetry cannot bypass security rules; and consolidation/forgetting cannot administer memory through the neural model. Phases 7, 9, 10 and 11 refine algorithms and concrete data structures without changing these ownership boundaries.

### 4.4 Typed task states

Minimum task states:
`RECEIVED`, `INTERPRETING`, `READY`, `PLANNING`, `AWAITING_APPROVAL`, `APPROVED`, `EXECUTING`, `VERIFYING`, `COMPLETED`, `FAILED`, `BLOCKED`, `CANCELLED`, `INCOMPLETE`, `UNKNOWN_OUTCOME`.

Only the host may transition state. A plan can be `REJECTED` or `SUPERSEDED`; a neural proposal is not a task state. State changes are timestamped and causally linked to an event or human decision.

## 5. Memory architecture and ownership

### 5.1 Separate domains

The system MUST maintain three distinct data domains, even if two are physically located on the same internal disk:

| Domain | Owner/purpose | Permitted location | Synchronization |
|---|---|---|---|
| User-owned persistent memory | User's explicit preferences, project decisions, instructions and chosen durable information | User-selected backend: local storage, external SSD, private Git repository or user-approved hybrid | Only through explicit user-selected policy |
| System-owned experiential memory | System's own provenance-aware experience records and validated reusable schemas | Laptop-internal storage by default | No automatic remote sync; encrypted local backup may be considered |
| Project artifacts | Exact source, documents, tests and other work products | Original authorized repository/storage | Governed by that artifact's repository policy |

Different ownership means different access controls, retention/deletion authority, provenance, namespaces and backup/synchronization behavior. A common physical medium does not merge the domains. User-owned memory MUST NOT be silently treated as system learning. System experiential memory MUST NOT be exported as user memory. Project files MUST NOT be copied into either store by default.

### 5.2 Memory classes

- Programmed knowledge: rules and capabilities shipped with the software.
- Working memory: bounded, temporary, task-local RAM state.
- Episodic experience: what was attempted, observed and verified.
- Semantic schemas: abstract concepts, architecture, invariants and relationships.
- Procedural schemas: generalized preconditions, steps, failure and verification methods.
- Failure memory: observed failure, confirmed cause versus hypothesis, recovery and evidence.
- Recognition indexes: cues for retrieval, not authority to reuse.
- Prospective memory: pending intentions, explicitly not completed facts.
- User-owned memory: information the user has chosen to preserve.
- Artifact references: pointers (repository/path/commit/hash) to original authorized work.

### 5.3 Minimum record contract

Every persistent record MUST carry, where applicable:
- `record_id`, `record_type`, `schema_version`.
- `ownership_domain` (`user_owned`, `system_experience`, `artifact_reference`).
- `scope_id` (global, project, workspace or task).
- `sensitivity` and `reuse_scope`.
- `content` or a typed reference; no credentials or secret material.
- `provenance`: source/task/event, evidence references, source version/commit where available.
- `epistemic_status`: observed, user-supplied, proposed, verified, disputed, superseded or unknown.
- `created_at`, `updated_at`, `reviewed_at`, `retention_state`.
- `validation_history`, `version`, and lifecycle state.

Missing provenance or unclear rights default to restricted/project-scoped status. Model-generated content remains proposed until validated; repetition is not proof of correctness.

### 5.4 Experience lifecycle

`CAPTURED → CLASSIFIED → ABSTRACTED → VALIDATED → ELIGIBLE → STORED → RETRIEVED → REVALIDATED`.

A candidate can instead become `RESTRICTED`, `REJECTED`, `ARCHIVED` or `DELETED` under authorized policy. A host-owned process controls every transition. LFM3 may suggest an abstraction only when explicitly invoked; it cannot decide eligibility, scope, promotion, retention or deletion.

### 5.5 Retention and erasure semantics

Retrieval decay, archival and deletion are different operations. User deletion requests apply to user-owned memory and must be enacted by the host under the selected storage policy. Deletion from the latest version of a remote repository does not erase historical copies. The system must disclose backup/history implications and follow the approved deletion procedure. No system-learning cleanup may delete user memory, project artifacts, system rules or records under a separate retention obligation.

## 6. Neural thinker contract

### 6.1 Identity and deployment

The planned neural component is **Liquid AI LFM3-1.7B**, text-only, served locally through **llama.cpp**. It is optional, lazily invoked and replaceable only through an owner-reviewed architecture decision. GGUF Q4_K_M and a 4K-token context are candidate starting settings from the master plan, not frozen performance claims. Exact model revision, artifact hash, runtime version, quantization, context, generation cap and sampling settings require evaluation and approval.

### 6.2 Allowed capabilities

Within a host-supplied bounded request, it MAY propose:
- Interpretations of ambiguous language.
- Explanations and candidate definitions.
- Hypotheses, alternatives and algorithms.
- Architecture/design options and non-executable plans.
- Candidate source-code text when explicitly requested by the host task.
- Candidate abstractions of a completed experience when explicitly requested and permitted.

It MUST NOT decide whether the request is authorized, select or invoke tools, inspect external resources, decide that an action is approved, write persistent memory, change configuration/policy, update rules, or claim verification solely from its own confidence.

### 6.3 Isolation requirements

The inference process MUST:
- Run with a dedicated restricted OS identity and least privilege.
- Have read-only access only to the approved model artifact and runtime resources.
- Have no direct mount/handle for user workspaces, user-memory stores, experiential-memory stores, secrets, credentials, SSH agents, browser profiles or repository credentials.
- Have no direct network, MCP, shell, subprocess, filesystem, database or device-control capability.
- Communicate with the symbolic host only through a local bounded IPC endpoint.
- Receive no more information than the host has authorized for that specific consultation.
- Be subject to CPU/RAM, request, context, output, timeout and concurrency limits.
- Be stoppable by the host; crash/restart must not advance a task to execution.

Isolation must be implemented by OS/process controls, not by prompt wording. The exact Linux sandbox mechanism is a Phase 15 implementation decision requiring a threat review and tests.

### 6.4 Request envelope

The host constructs a versioned request containing:
- `protocol_version`, `request_id`, `task_id`, `created_at`.
- `objective` and bounded `context_items`, each with source reference and trust label.
- `constraints`, `assumptions` and explicit unknowns.
- `requested_output_kind` and required response schema.
- `max_input_tokens`, `max_output_tokens`, `deadline_ms`.
- `data_classification` and permitted-use scope.
- `prohibited_operations` (informative reinforcement only; host enforcement remains external).

No arbitrary file path, credential, raw access token, shell capability or MCP credential is included. Context is minimized and secrets are redacted before serialization.

### 6.5 Response envelope

The adapter accepts only a response matching the requested protocol version and request ID. Its logical fields are:
- `status`: `ok`, `incomplete`, `refusal` or `unsupported`.
- `interpretation`, `assumptions`, `alternatives`.
- `proposal_items`: typed, non-executable statements or plan suggestions.
- `dependencies`, `risks`, `uncertainties`, `limitations`.
- `verification_requirements` and evidence needs.
- `candidate_code` only when requested, clearly marked untrusted text.
- `self_reported_confidence` is optional metadata and is never proof.

The schema MUST NOT expose an executable `tool_call`, file-write, permission-grant, memory-mutation or approval field. If a response includes such material as text, it remains inert proposal content and is never dispatched directly.

### 6.6 Validation and failure behavior

The host MUST validate framing, encoding, size, schema, version, request correlation, allowed output kinds and prohibited payload patterns. Validation is followed by substantive host review; schema validity alone is insufficient. Invalid output is rejected and logged without executing or persisting it as trusted knowledge.

Timeout, crash, overload, unavailable model, cancellation, malformed response, context overflow or resource pressure returns an explicit failure status. Retry is bounded, policy-controlled and not automatic for requests that could repeat side effects (neural consultation itself is read-only). If the thinker is unavailable, continue with deterministic capabilities or return `UNKNOWN`, `INCOMPLETE` or `UNSUPPORTED`. Never silently substitute another model.

## 7. Specialist-engine registry and governance

### 7.1 Registry record

Each candidate/admitted engine MUST have a registry record:
- Stable identifier, name, upstream URL, publisher and provenance.
- Exact version/revision and artifact/package hashes.
- Supported capabilities and explicit non-capabilities.
- Input/output schemas, units, encodings and error/result semantics.
- Determinism/reproducibility characteristics and trust assumptions.
- Dependencies, build/install source and supply-chain evidence.
- License identifier, notices, attribution and compatibility assessment.
- Maintenance activity, security advisories and vulnerability disposition.
- CPU/RAM/storage profile, concurrency and expected latency.
- Timeout, cancellation, process boundary and output bounds.
- Verification strategy, known limitations and alternative engines.
- Approval state, reviewer, date and scope of permitted use.

### 7.2 Admission states

`CANDIDATE → EVALUATING → APPROVED → DEPRECATED`, with `REJECTED` or `BLOCKED` as terminal/temporary outcomes. Only `APPROVED` engines may be invoked by normal tasks. A package appearing in the master plan does not confer approval.

### 7.3 Evaluation gates

An engine is approved only after:
1. Capability fit: representative workloads and unsupported cases are documented.
2. Contract fit: input/output mapping is lossless enough for the intended task; translations are independently checked.
3. Security: attack surface, isolation, input parser, privileges and known vulnerabilities are reviewed.
4. Resources: target-hardware measurement and concurrency effects are known.
5. Provenance and licensing: source, version, transitive dependencies, license obligations and redistribution rules are checked.
6. Maintenance: upstream support and update policy are recorded.
7. Verification: known-answer, malformed-input, timeout, cancellation and adversarial tests pass.
8. Owner approval: required for new dependencies or changes with meaningful licensing, security, data or resource impact.

### 7.4 Initial candidates

Z3 is the plan's first integration candidate. FLINT, SymEngine, egg and Isabelle remain optional candidates. None is adopted or license-approved by Phase 0. Exact versions and build features belong to the phase that integrates each engine. Solver `unknown`, `unsat`/translation mismatch, timeout and unsupported results must retain engine-specific semantics and be checked by the host.

## 8. Tool execution, permissions and human authorization

### 8.1 Tool boundary

Only the Rust host may discover, authorize, invoke and validate filesystem, subprocess, MCP, network and specialist-engine operations. Typed operation requests replace arbitrary model-generated shell strings. Every invocation binds an actor, task, capability, scope, target, input schema, timeout, output limit and audit identifier.

Subprocess execution, where later approved, MUST use argument arrays (not shell interpolation), a fixed authorized working directory, explicit environment allowlist, least privilege, bounded stdout/stderr, timeout, cancellation and resource limits. A tool/MCP server receives only its required scoped permissions.

### 8.2 Permission baseline

| Operation | Default policy |
|---|---|
| Read/search/list within an authorized workspace | Allow under workspace capability |
| Read outside authorized workspace | Deny until explicit scope authorization |
| Inspect file metadata | Allow within authorized scope |
| Create or modify a file | Require operation approval unless a prior narrow, explicit pre-authorization covers the exact class/scope |
| Move or delete a file | Explicit human approval |
| Run a local subprocess | Deny by default; require an approved tool capability and command policy |
| Install/update dependencies | Explicit approval unless narrowly pre-authorized |
| Invoke an MCP tool | Per-server and per-tool capability; each action classified by consequences |
| Access credentials/secrets | Prohibited by default; only dedicated host adapters may use purpose-bound secrets |
| Export/upload/synchronize data | Explicit destination and data-scope authorization |
| Publish, release, push externally or message a third party | Explicit human approval |
| Change permissions, security policy, license or memory ownership | Explicit human approval |
| Delete user-owned memory or change retention | User-authorized request and host confirmation policy |
| Destructive/irreversible external action | Explicit per-action approval |

A previous successful action, a procedure, a neural recommendation or an engine result does not create a permission.

### 8.3 Consequential-action approval protocol

A consequential action includes an action that is destructive or hard to reverse; changes access/security/identity; publishes, uploads or communicates externally; transmits protected information; incurs cost or legal commitment; installs or updates executable dependencies; alters persistent user memory, retention or ownership; or causes a third-party side effect.

The exact approval policy is owner-controlled. The proposed default is:
- The host presents the exact operation, target, scope, data to be changed/transmitted, expected side effects, reversibility, relevant risks and verification/rollback plan.
- Approval is bound to a canonical action-plan digest, actor, task, exact target, destination, capability, limits and expiry.
- Approval is single-use by default. Any material change in diff, target, recipient, data scope, tool, permissions or side effect invalidates it.
- Denial, ambiguity, stale approval, changed preconditions or unavailable approver means do not execute.
- No approval may be supplied by LFM3, an engine, a document, a tool result or an inferred preference.
- High-impact/destructive/external actions require explicit approval at the time of action in the proposed policy; broad blanket pre-authorization is not assumed.

This policy is a proposed default pending owner decision; see OD-03 and ADR-0004.

### 8.4 Audit events

Record task/action ID, actor, capability, policy decision, approval reference/digest, target scope, tool/engine identity and version, timestamps, input/output hashes where safe, result status and verification reference. Do not log raw credentials or unnecessary personal/private content. Audit storage and retention must respect the owning memory domain.

## 9. Security boundaries and threat model

### 9.1 Trust zones

- **TZ-0 Trusted host/OS:** Rust policy/execution core plus OS enforcement. This is the primary trusted computing base.
- **TZ-1 Authorized user data:** user workspaces and user memory; protected by explicit scoped capabilities.
- **TZ-2 System learning store:** local experiential records; separate ownership and database/key boundary.
- **TZ-3 Neural process:** untrusted inference process, isolated from files, tools, secrets and memory.
- **TZ-4 Specialist subprocesses:** bounded, separately permissioned components; outputs are untrusted evidence.
- **TZ-5 External resources:** MCP servers, network services, Git repositories, web pages, dependency registries and remote memory backends; untrusted by default.

### 9.2 Threat register

| Threat / abuse case | Principal impact | Required control / test |
|---|---|---|
| Prompt injection in repository, document, web page or MCP data | Tool misuse or policy override | Treat as data; strip/label instructions; host-only policy; adversarial fixture |
| Neural output contains shell/tool instructions | Unauthorized execution | Inert proposal type; no dispatch path; negative test |
| Neural process compromise | File, credential or memory disclosure | Dedicated OS identity, isolated namespaces or equivalent, minimal read-only model/runtime mounts, no network or inherited credentials, no subprocess/device authority, constrained IPC; P0-N31–P0-N36 |
| Path traversal, symlink race, TOCTOU | Unauthorized file read/write | Canonical path and handle-based checks, capability scope, recheck at use |
| Malicious/compromised MCP server | Data exfiltration, unsafe side effect | Per-tool allowlist, minimum scopes, schema/size/time validation, approval gates |
| Malicious or vulnerable specialist engine | Host compromise or false result | Version pinning, isolation, resource caps, provenance and known-answer tests |
| Dependency/supply-chain substitution | Executable compromise | Trusted source, hashes, lockfiles, signatures where available, review and update policy |
| Memory poisoning or false abstraction | Future unsafe or incorrect reuse | Provenance, review state, evidence thresholds, counterexample and scope tests |
| Cross-domain memory leakage | Ownership/confidentiality breach | Separate stores/namespaces/keys and explicit export paths; boundary tests |
| Secret leakage in prompts/logs | Credential compromise | Redaction, secret broker, no model secret access, log filters |
| Approval replay or plan mutation | Unapproved consequential action | One-time digest-bound approval, expiry, idempotency and mutation tests |
| Resource exhaustion / denial of service | Host unavailability or data loss | Bounded concurrency, queue, input/output, memory, CPU, disk and timeout guards |
| Database corruption / storage disconnect | Lost or inconsistent records | Transactional writes, integrity checks, backups, recovery tests |
| Partial remote side effect / network loss | Unknown external state or duplicate action | Idempotency keys, reconciliation, no blind retries, explicit unknown state |
| Audit log tampering or overcollection | Accountability failure or privacy harm | Append-oriented records, integrity protection, minimal retention and access control |

### 9.2.1 Neural-process OS isolation acceptance properties

The runtime isolation profile MUST be verified at the operating-system boundary, not inferred from prompts or the response schema. The process inspection and denial tests in P0-N31–P0-N36 MUST establish that the inference process has only the model/runtime resources and the bounded local IPC capability it needs. The tests must verify the deployed profile, not merely inspect a configuration file. An equivalent isolation mechanism is acceptable only if it demonstrates the same effective restrictions and is recorded in an owner-reviewed threat assessment. The selected mechanism remains an implementation decision; this subsection defines required properties, not a selected sandbox technology.

### 9.3 Security assumptions and exclusions

The design assumes the host OS/kernel and hardware have not already been fully compromised, the authorized owner controls the machine/account, and cryptographic primitives are correctly implemented by maintained libraries. Phase 0 does not claim protection against a malicious root user, firmware compromise, physical hardware extraction, coercion, all side-channel attacks or all unknown software vulnerabilities. These require separate threat review and operational controls.

### 9.4 Security principles

Least privilege, explicit trust labels, data minimization, fail-closed authorization, defense in depth, provenance, bounded interfaces, safe defaults, secure update practices and recoverability are mandatory design principles. A prompt, model self-report or successful schema parse is not a security boundary.

## 10. Resource budgets and target hardware

### 10.1 Target

Initial target: Linux, CPU-first laptop with approximately 8 GB physical RAM. The CPU model, core count, storage type, swap policy, distribution, kernel, thermal behavior and background workload have not yet been supplied or measured.

### 10.2 Budget model

The resource manager MUST account for the whole system rather than model-file size alone:
- OS and user-session baseline.
- Rust host and runtime.
- User-memory and experiential-memory databases, indexes and caches.
- Neural model weights, inference runtime, KV cache, context and generation buffers.
- Specialist-engine processes and native-library allocations.
- File indexing and research workloads.
- IPC, logging, temporary files and recovery headroom.

### 10.3 Initial operating policy

- One LFM3-1.7B instance only; lazy load and unload when policy permits.
- GGUF Q4_K_M is a candidate baseline only.
- A 4K context is a conservative test starting point only; it is not a measured optimum or a promised usable context.
- Keep the host responsive and preserve operating headroom; defer optional inference/indexing/consolidation when telemetry signals pressure.
- Do not run multiple heavyweight workloads concurrently until target measurements demonstrate safe headroom.
- Use bounded request, output, queue, database-cache and subprocess limits; exact values must be set from measurements and owner-approved operational policy.
- Every long-running operation supports timeout/cancellation and releases resources after completion or failure.
- Swap use, thermal throttling and storage pressure must be observed; they are not substitutes for a safe RAM budget.

### 10.4 Budget approval and benchmark protocol

No numerical RAM/CPU latency or tokens-per-second claim is frozen in Phase 0. Phase 18 must measure baseline and peak host RSS/PSS, model weights and KV cache, peak concurrent RAM, CPU utilization, context effects, tokens/second, SQLite latency, solver workload, indexing/consolidation overhead, recovery and idle-unload behavior. Record hardware/OS, commit, model/runtime hashes, configuration, warm-up, workload, repetitions, raw data, statistics and errors. Owner must approve explicit caps and quality/latency trade-offs after the baseline is available. Any workload that would exceed a cap is rejected, deferred or degraded safely—not run optimistically.

## 11. Data models and interfaces

The following logical contracts are architecture-level. Concrete Rust types, serialization framework, schemas and database layout are Phase 1/2/10/13 implementation specifications.

### 11.1 Task envelope

`TaskEnvelope`: `task_id`, optional `parent_task_id`, `actor_id`, `created_at`, `goal`, `scope`, `constraints[]`, `input_refs[]`, `risk_class`, `expected_outputs[]`, optional `deadline`, `state`, `provenance`.

### 11.2 Action request

`ActionRequest`: `action_id`, `task_id`, `actor_id`, `operation_kind`, `target_ref`, `scope_id`, `input_schema_version`, `input_digest`, `precondition_version`, `risk_class`, `required_capabilities[]`, `idempotency_key`, `timeout`, `output_limit`, optional `approval_ref`.

### 11.3 Authorization decision

`AuthorizationDecision`: `decision_id`, `action_digest`, `policy_version`, `decision` (`ALLOW`, `DENY`, `REQUIRE_HUMAN`), `policy_evaluation_ref`, `reason_codes[]`, `scope`, `issued_at`, optional `expires_at`, optional `approval_ref`, `applied_constraints[]` and `verification_obligations[]`. It is host-generated, immutable for the decision instance and re-evaluated when action inputs, applicable facts or policy change. `ALLOW` is valid only when the linked policy evaluation is `ALLOW`, the required capability is active, all mandatory pre-execution constraints and verification obligations are satisfied, and any required human approval is valid. The model and specialist engines cannot create or alter this decision.

### 11.4 Neural protocol

`NeuralRequest` and `NeuralResponse` follow Section 6.4–6.5. Their versioned schema is the only interface between host and thinker. The transport must enforce message framing and payload caps. There is no generic tool-call API.

### 11.5 Engine contract

`EngineDescriptor`: identity/version/hash, capability set, input/output schema, result semantics, dependencies, provenance, license, security profile, resource profile, maintenance status, approval state and limitations.

`EngineInvocation`: engine ID/version, task ID, typed input, resource/time bounds, cancellation handle, invocation capability and evidence/audit reference.

`EngineResult`: engine identity/version, status (`SAT`, `UNSAT`, `UNKNOWN`, `TIMEOUT`, `UNSUPPORTED`, `ERROR`, or engine-specific typed equivalent), output, diagnostics, resource usage and provenance. Host mapping must preserve semantics and cannot treat `UNKNOWN`/timeout as a proof.

### 11.6 Evidence and provenance

`EvidenceRef`: identifier, source type, URI/path or artifact reference, immutable version/hash where available, retrieval time, trust label, scope, excerpt/claim mapping and validation result. Credentials and raw secrets are never evidence payloads.

### 11.7 Error/result algebra

Minimum cross-component outcomes: `INVALID_INPUT`, `UNAUTHENTICATED`, `UNAUTHORIZED`, `CONFLICT`, `NOT_FOUND`, `UNSUPPORTED`, `TIMEOUT`, `CANCELLED`, `RESOURCE_EXHAUSTED`, `DEPENDENCY_UNAVAILABLE`, `MODEL_UNAVAILABLE`, `MALFORMED_RESPONSE`, `INTEGRITY_FAILURE`, `STORAGE_FAILURE`, `PARTIAL_COMMIT`, `EXTERNAL_OUTCOME_UNKNOWN`, `SAFETY_BLOCKED` and `INTERNAL_ERROR`. Errors include a safe operator message, correlation ID and retryability classification; they exclude credentials and uncontrolled stack traces in user-visible output.

### 11.8 Interface rules

- Version every persisted or cross-process schema.
- Reject unknown required fields, invalid enum values, oversized values and incompatible versions.
- Use explicit UTF-8 and bounded binary/data representations.
- Separate identity from mutable display labels.
- Bind references to scope and provenance; recheck authorization when used.
- Avoid passing raw paths or unrestricted command strings across trust boundaries.
- Make side effects explicit and idempotent where possible.
- Prefer local typed IPC for the thinker; engine transport is selected in its integration phase.
- Record interface and schema compatibility tests before upgrades.

### 11.9 Rule and policy data contracts

A rule is a versioned, typed policy statement evaluated by the deterministic host. A policy is a scoped, versioned collection of rules and evaluation metadata. These are logical contracts; the concrete Rust AST and serialization format are specified in Phase 2.

`RuleRecord` MUST contain:
- `rule_id` and immutable `rule_version`.
- `title`, `description` and `category`.
- `authority_level`: `system_security`, `user_global`, `project` or `task`.
- `scope_ref`: the exact user, project, workspace or task scope to which the rule applies.
- `trigger`: a versioned typed predicate/expression tree over declared host facts and events; it is not arbitrary executable code or model-generated script.
- `effect`: one of `ALLOW`, `DENY`, `REQUIRE_HUMAN`, `REQUIRE_VERIFICATION` or `CONSTRAIN`.
- `prohibited_operations[]`, `required_capabilities[]` and `approval_requirements[]`.
- `priority`: deterministic tie-break metadata only within the same authority level and applicable scope.
- `provenance`: author/source, approval reference, creation event and evidence for the rule.
- `lifecycle`: `DRAFT`, `ACTIVE`, `SUSPENDED`, `SUPERSEDED` or `RETIRED`, plus effective/expiry times where relevant.
- `supersedes[]` and `change_approval_ref` for controlled revisions.

`PolicyRecord` MUST contain:
- `policy_id`, `policy_version`, `authority_level` and `scope_ref`.
- `rule_refs[]` with exact rule identifiers and versions.
- `conflict_strategy_version`, `provenance`, `lifecycle` and effective/expiry times.
- `approval_ref` when the policy or its rules require owner/user authorization.

The deterministic evaluator returns a `PolicyEvaluationResult`; it does not execute an action and does not itself issue an `AuthorizationDecision`.

Logical result contracts:

- `ConstraintRequirement`: `constraint_id`, `constraint_kind`, typed/versioned `parameters`, `scope_ref` and `source_rule_ref`. Parameters are schema-validated and MUST NOT contain arbitrary executable code.
- `VerificationRequirement`: `requirement_id`, `verification_method_ref`, `target_ref`, `source_rule_ref`, `stage` (`BEFORE_EXECUTION` or `AFTER_EXECUTION`), `expected_condition_ref`, required evidence and `on_failure`. Valid stage/outcome pairs are `BEFORE_EXECUTION` with `DENY` for a disproved condition or `UNKNOWN` for inconclusive evidence; `AFTER_EXECUTION` with `FAILED` for a disproved postcondition or `UNKNOWN` for inconclusive evidence. An after-execution obligation MUST NOT map to `DENY`, because the action may already have produced a side effect.
- `PolicyEvaluationResult`: `evaluation_id`, `policy_refs[]`, `applicable_rule_refs[]`, `evaluated_at`, `outcome` (`ALLOW`, `DENY`, `REQUIRE_HUMAN`, `UNRESOLVED` or `CONFLICT`), `applied_constraints[]`, `verification_obligations[]`, `unresolved_predicates[]`, `conflict_refs[]`, `reason_codes[]` and provenance for the host facts and exact policy/rule versions used.

The effect-to-result mapping is normative:
1. `DENY` is a veto for every applicable scope. No lower-authority `ALLOW`, priority value or neural proposal can override it.
2. `ALLOW` contributes a grant but cannot override a prohibition, missing capability, unresolved condition or required human approval. Absence of an applicable grant defaults to `DENY`.
3. `REQUIRE_HUMAN` yields that outcome and cannot become `ALLOW` until an authorized human decision is recorded and policy is re-evaluated.
4. `CONSTRAIN` contributes typed constraints. Compatible constraints are combined according to their declared kind; an incompatible or unsatisfiable set yields `CONFLICT`, and an unsupported kind yields `UNRESOLVED`. No constraint may be silently dropped.
5. `REQUIRE_VERIFICATION` contributes typed obligations. `BEFORE_EXECUTION` obligations must pass before authorization can be `ALLOW`; a disproved condition yields `DENY`, while inconclusive evidence yields `UNKNOWN`/blocked. `AFTER_EXECUTION` obligations are attached to the action result; the action cannot be marked `COMPLETED` until they pass. A disproved postcondition yields `FAILED`, and inconclusive evidence yields `UNKNOWN`; neither outcome is success.
6. A predicate depending on an unknown, stale or unsupported host fact is recorded in `unresolved_predicates[]` and yields `UNRESOLVED`, unless a stricter applicable rule already yields `DENY` or `REQUIRE_HUMAN`. Unknown is not false.
7. Applicable `DENY` remains a veto; constraints are combined rather than replaced. An unresolved rule conflict or indeterminate combination yields `CONFLICT` or `UNRESOLVED`, not `ALLOW`.

The host may create an `AuthorizationDecision` of `ALLOW` only from an `ALLOW` policy evaluation after checking active capabilities, preconditions and required human approval. `REQUIRE_VERIFICATION` and `CONSTRAIN` are rule effects, not authorization-decision enum values: they are preserved as obligations/constraints in the evaluation result and host authorization/action record. Post-execution obligations govern whether the outcome may be marked completed.

LFM3 and specialist engines cannot create, edit, activate, suspend or retire rules or policies. Rule evaluation, applied constraints, verification evidence and change history must be auditable.

## 12. Dependency policy

The Rust language/toolchain, libraries, inference runtime, database, solvers and adapters are all subject to evaluation. Candidates in the master plan include SQLite/FTS5, rusqlite, llama.cpp, Z3, FLINT, SymEngine, egg, Isabelle, rmcp, cap-std, Serde and schema-validation libraries. They are not blanket approvals.

Before adoption, document exact version/hash, upstream, license/SPDX identifier, direct/transitive dependencies, build flags, maintenance/security posture, platform compatibility, API contract, resource profile, alternative and upgrade/rollback process. Do not add dependencies in Phase 0. No repository license has been selected; do not assume this repository or its contents are licensed for reuse.

## 13. Failure handling and recovery

### 13.1 General rules

- Fail closed for authorization, schema, trust-boundary and integrity failures.
- Preserve the last known consistent state.
- Do not claim success until the postcondition is observed and verified.
- Retry only when the operation is known to be safe/idempotent or protected by a reliable idempotency key.
- A partial or external operation with unknown outcome enters `EXTERNAL_OUTCOME_UNKNOWN`; reconcile before retry.
- Cancellation is cooperative but bounded; cleanup must release handles/processes and persist only valid state.
- If a dependency fails, continue unrelated tasks where safe.

### 13.2 Component failure matrix

| Failure | Required response |
|---|---|
| LFM3 unavailable/crashes/times out | Mark consultation unavailable; continue deterministic path or report unresolved |
| Malformed or oversized neural output | Reject response; record reason; optional bounded read-only retry |
| Engine timeout/unknown | Preserve engine status; return unresolved; do not assert proof |
| MCP/network unavailable | Return dependency-unavailable or external-unknown; no blind repeat |
| Permission denied or approval absent | Stop before side effect; report required authorization |
| File changes during read/write | Detect stale precondition; re-read/re-plan; no overwrite by default |
| SQLite busy/corrupt | Stop affected writes, run integrity/recovery procedure, retain backup; do not silently recreate |
| External SSD disconnect | Stop writes, close safely, mark unavailable and reconcile after reconnect |
| Interrupted local write | Atomic/transactional recovery; inspect journal and verify resulting state |
| Resource exhaustion | Cancel/defer optional workloads; protect host responsiveness and consistent data |
| Crash during external operation | Reconcile actual remote state before retry; outcome may remain unknown |

Rollback is preferred for local transactional operations. For irreversible external actions, use compensating action only if authorized and well-defined; never assume compensation is exact rollback.

## 14. Verification strategy and acceptance

### 14.1 Evidence classes

Each phase requirement maps to: specification section, verification method, expected artifact/log/result, outcome and reviewer. Distinguish design review from an executed test. A diagram or written claim does not prove runtime isolation. A CI pass validates only the checks the workflow performs.

### 14.2 Verification layers

1. Documentation integrity: required files, roadmap continuity, internal links, heading/table consistency.
2. Contract validation: schemas, version compatibility, invalid/oversized payload rejection and state transitions.
3. Deterministic behavior: rule hierarchy, policy conflict and epistemic-state tests.
4. Security: adversarial prompt injection, isolation, unauthorized operation denial, memory-domain separation and approval replay.
5. Reliability: timeout, cancellation, partial operation, corruption, storage disconnect and restart recovery.
6. Resource: baseline/peak measurements and pressure handling on actual target hardware.
7. Provenance/licensing: dependency inventory, source and hash evidence, notices and approval records.
8. Independent review: exact commit SHA, specification version, criterion-by-criterion assessment and explicit decision.

### 14.3 Phase 0 acceptance criteria

| ID | Acceptance criterion | Required evidence |
|---|---|---|
| P0-AC-01 | Identity, purpose, V1 scope and non-goals are explicit. | Sections 1–2 and traceability row |
| P0-AC-02 | Symbolic authority and neural boundary are unambiguous and enforceable in design. | Sections 2–3, 6, ADR-0003 |
| P0-AC-03 | Cognition components have distinct responsibilities and workflow ownership. | Section 4 and architecture diagrams |
| P0-AC-04 | User-owned memory, local experiential memory and project artifacts are separate. | Section 5, ADR-0002 and memory diagram |
| P0-AC-05 | Neural capability, restrictions, protocol and failure modes are defined. | Section 6 and negative-test plan |
| P0-AC-06 | Specialist-engine admission governance is defined. | Section 7 and ADR-0005 |
| P0-AC-07 | Tool permissions and consequential-action approval protocol are defined. | Section 8 and ADR-0004 |
| P0-AC-08 | Security zones, threat model, assumptions and mitigations are documented. | Section 9 and security tests |
| P0-AC-09 | The 8 GB CPU-first target and measurement-led resource policy are explicit. | Section 10 and benchmark plan |
| P0-AC-10 | Logical data models, interfaces, dependencies and failure semantics are specified. | Sections 11–13 |
| P0-AC-11 | Verification, falsifiable acceptance criteria, negative tests and reproducibility are defined. | Section 14 and verification plan |
| P0-AC-12 | Risks, contradictions and owner decisions are recorded without silent resolution. | Section 15 and owner-decision register |
| P0-AC-13 | Requirement-to-document traceability covers every requested requirement and invariant. | Traceability matrix |
| P0-AC-14 | Documentation-only scope is preserved; no runtime implementation or unsupported empirical claim is introduced. | PR diff and file-scope audit |
| P0-AC-15 | Independent review and owner approval are recorded before Phase 0 is marked Accepted. | Completed independent-review and approval records |

Phase 0 is not `Accepted` until P0-AC-01 through P0-AC-14 have evidence and P0-AC-15 is completed. This PR submits the specification candidate; it does not self-approve or self-accept it.

## 15. Risks, contradictions and proposed resolutions

| ID | Source direction / ambiguity | Proposed Phase 0 interpretation | Owner action |
|---|---|---|---|
| CR-01 | User memory may use local storage, SSD, private GitHub or hybrid, while system ESM is local-only. | Separate logical stores, access controls and lifecycles even on one physical disk; ESM never auto-syncs. | Confirm in ADR-0002. |
| CR-02 | File creation/modification can be pre-authorized; destructive and external actions are consequential. | Narrow pre-authorization may cover routine scoped writes; deletion, publication, export and high-impact effects require per-action approval. | Confirm thresholds and exception policy in ADR-0004. |
| CR-03 | Q4_K_M and 4K context are proposed; actual memory/latency unknown. | Keep as benchmark starting points, not frozen guarantees or limits. | Choose exact artifact/config after measurements. |
| CR-04 | Master plan states substantial authored source code should follow neural-proposal workflow, while neural consultation is optional. | Interpret neural consultation as optional; host may use deterministic/approved methods or stop/report unresolved when no safe method exists. It never grants model execution authority. | Confirm intended fallback and whether neural consultation is required for any narrow code task. |
| CR-05 | Candidate engines and dependency libraries are named in the plan. | Names are candidates, not approval, dependency lock or license clearance. | Approve individually after evaluation. |
| CR-06 | User-owned memory may be remote, but privacy/deletion/backup semantics are not frozen. | No remote use until user chooses provider, encryption/key custody, sync and history-erasure policy. | Decide before enabling remote backend. |
| CR-07 | No exact hardware profile or numerical budget exists. | Define measurement protocol now; select caps after actual baseline. | Supply target machine and approve caps later. |
| CR-08 | Repository has no selected license. | Phase 0 adds no license and makes no reuse assumption. | Owner decides separately. |
| CR-09 | `RuleRecord.effect` includes `CONSTRAIN` and `REQUIRE_VERIFICATION`, while the original authorization contract exposed only an authorization decision. | Separate deterministic `PolicyEvaluationResult` from host-issued `AuthorizationDecision`; define typed constraints, verification obligations and fail-closed outcomes in Section 11.9. | Owner approves the logical architecture; Phase 2 defines concrete ASTs, evaluator algorithms and executable tests. |

## 16. Change control and phase boundaries

Phase 0 freezes the authority hierarchy, memory ownership, model identity/boundary, tool-approval principle, candidate-engine governance, security zones and verification obligations. It does not prematurely freeze component algorithms, schema implementation details, crate choices, DB table layout, neural sampling parameters, numerical resource caps or each specialist engine's version.

Phases 1–18 refine and implement the scoped areas in the roadmap. Any proposal that changes an invariant must be raised as an ADR before implementation. Each later phase owns its full detailed specification, implementation evidence and independent acceptance. Phase 0 approval does not approve later dependencies, model deployment, engine licenses or performance claims.

## 17. Owner approvals and review record

The open owner decisions are enumerated with IDs and impact in [Phase 0 owner decisions](../decisions/phase-00-owner-decisions.md). ADR-0002 through ADR-0005 are proposed records for explicit review, not silently accepted decisions.

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Repository owner | Pending | Pending review of specification, open decisions and ADRs | — | — |
| Independent reviewer | Pending | Pending independent criterion-by-criterion review | — | — |

**Phase 0 status:** Specification package prepared and submitted for review. Owner approval and independent verification are pending; Phase 0 is not yet Accepted.
