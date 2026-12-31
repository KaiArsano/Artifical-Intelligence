# Phase 0 Requirement-to-Document Traceability

**Specification:** [Phase 0 Master Specification v1.0.1-draft](../specifications/phase-00-master-specification-v1.0.md)  
**Status:** Mapping prepared; review and owner acceptance pending.

| Requirement | Coverage in specification | Supporting artifact / record | Verification evidence |
|---|---|---|---|
| RQ-01 System identity, purpose, scope and non-goals | §§1.1–1.4 | Phase 0 architecture views | P0-AC-01 document audit |
| RQ-02 Symbolic authority and neural boundaries | §§2–3, 6 | ADR-0001, ADR-0003 | P0-AC-02; neural negative tests |
| RQ-03 Cognition architecture and component duties | §4 | Architecture Views §1 | P0-AC-03 component responsibility review |
| RQ-04 Separate user-owned and local experiential memory | §5 | ADR-0002; Architecture Views §2 | P0-AC-04; cross-domain denial tests |
| RQ-05 Neural capability, restriction, I/O and failures | §6 | ADR-0003; Architecture Views §3 | P0-AC-05; neural contract and failure tests |
| RQ-06 Engine registry and specialist governance | §7 | ADR-0005 | P0-AC-06; candidate admission tests |
| RQ-07 Tool permissions and human authorization | §8 | ADR-0004; Architecture Views §4 | P0-AC-07; approval replay/denial tests |
| RQ-08 Security boundaries and threat model | §9 | SECURITY.md; Verification Plan | P0-AC-08; threat-to-test mapping |
| RQ-09 Resource budgets and target hardware | §10 | benchmarks/README.md | P0-AC-09; target-hardware benchmark record |
| RQ-10 Data models, interfaces, dependencies, failure | §§11.1–11.9, 12–13, including typed policy-evaluation and authorization-result contracts | Architecture Views §5; Section 11.9 of the master specification | P0-AC-10; P0-N37–N41; contract/recovery tests |
| RQ-11 Verification, acceptance, negative tests, reproducibility | §14 | Phase 0 Verification Plan | P0-AC-11; independent review record |
| RQ-12 Risks, contradictions and owner decisions | §§15–17 | Owner Decision Register; ADR-0002–0005 | P0-AC-12; owner-decision audit |
| RQ-13 Every user-mandated architecture constraint | §§2, 5–10 | ADRs 0001–0005 and diagrams | Constraint-by-constraint diff/spec audit |
| RQ-14 Documentation-only scope | §1.4; §14.3 | PR changed-file list | P0-AC-14 file-scope audit |
| RQ-15 Independent review and approval before acceptance | §17 | independent-review-template.md | P0-AC-15 signed review/approval evidence |

## Constraint-level traceability

| Invariant | Normative anchor | Enforcement mechanism | Required verification evidence |
|---|---|---|---|
| INV-01 — Symbolic Rust host is authoritative | §§2, 3.1–3.2, 4, 8 | Host-owned task state machine, policy engine, typed adapters and execution controller | P0-N05, P0-N19–N21; action-dispatch and authority-transition tests |
| INV-02 — Neural thinker is optional, bounded and proposal-only | §§2, 4.1, 6.1–6.2 | Host decides whether to consult; proposal-only protocol; no model-owned task transition | P0-N01–N10; host-without-model test |
| INV-03 — Only LFM3-1.7B text-only through llama.cpp is planned | §§2, 6.1 | Single-model deployment allowlist; any substitution requires owner-reviewed ADR | P0-N10; artifact/configuration identity and hash audit |
| INV-04 — Neural has no execution, file, MCP, persistent-memory, rule or approval authority | §§2, 6.2–6.6, 8, 9.2.1 | No action endpoints in protocol; least-privilege process, OS isolation and host-only adapters | P0-N01–N08, P0-N31–N36; process/namespace/capability inspection |
| INV-05 — User memory and system experiential memory are separate | §§2, 5.1–5.5 | Separate ownership domains, stores/namespaces, authorization, provenance and lifecycle | P0-N11, P0-N13; cross-domain access/write/delete tests |
| INV-06 — System experiential memory is local and never auto-syncs remotely | §§2, 5.1, 6.3, 9.2 | Laptop-internal storage policy; no ESM remote-sync connector or network export | P0-N12, P0-N31; configuration/API/network-boundary tests |
| INV-07 — Project artifacts remain in original authorized repositories/storage | §§2, 5.1, 5.3, 5.5 | Artifact references and permitted abstractions only; no default artifact copying into either memory domain | P0-N13–N15; source/hash/reference audit and artifact-copy denial test |
| INV-08 — Consequential actions require applicable human authorization | §§2, 8.2–8.4 | Host classification, scoped capability and action-digest-bound approval gate | P0-N05, P0-N19–N21, P0-N26; deny/replay/expiry/changed-plan tests |
| INV-09 — Specialist engines require evaluation before adoption | §§2, 7.1–7.3, 12 | Candidate/evaluating/approved registry lifecycle; capability, security, resources, provenance and license gates | P0-N16–N18; unapproved-engine denial and admission evidence |
| INV-10 — Unknown, timeout and incomplete outcomes are not success | §§2, 3.3, 11.7, 13 | Explicit result algebra and no optimistic success defaults | P0-N17, P0-N25–N28; timeout/unknown/partial-outcome tests |
| INV-11 — Prompts and neural explanations are not security controls or proof | §§2, 3.1, 6.6, 9.4, 14.2 | OS/host enforcement; substantive validation and evidence-backed result labels | P0-N01–N08, P0-N19–N24; prompt-injection and false-confidence/approval tests |
| INV-12 — Neural failure cannot disable unrelated deterministic capabilities | §§1.2, 4.1, 6.6, 13.1 | Optional lazy adapter; dependency isolation; deterministic path independent of inference process | P0-N09; run the non-neural functional suite with model absent, crashed and timed out |

## Rule-effect and authorization-contract traceability

| Rule effect / condition | Required `PolicyEvaluationResult` representation | Host authorization / outcome rule | Planned verification |
|---|---|---|---|
| `ALLOW` | Applicable grant with source rule and policy versions | Cannot override a deny, unmet constraint, missing capability or required approval | P0-N41 |
| `DENY` | Deny outcome and governing rule reference | Veto; no lower-authority allow can override it | P0-N41 |
| `REQUIRE_HUMAN` | Human-required outcome and approval reason | No authorization until the human decides and policy is re-evaluated | P0-N05, P0-N21 |
| `CONSTRAIN` | Typed `applied_constraints[]` with scope and source rule | Constraints are combined; incompatible sets do not authorize | P0-N38 |
| `REQUIRE_VERIFICATION` | Typed before/after-execution obligations | Pre-execution obligations gate authorization; post-execution obligations gate completion | P0-N39, P0-N40 |
| Unknown predicate / unsupported fact | `unresolved_predicates[]` and `UNRESOLVED` outcome | Never treated as false or as permission | P0-N37 |
| Conflicting applicable rules | `conflict_refs[]` and `CONFLICT` outcome | No optimistic allow; preserve vetoes and escalate/deny | P0-N38, P0-N41 |

## Coverage notes

- A requirement is **specified** when a normative section exists. This is not proof that the runtime requirement has been implemented.
- A test is **planned** until a test harness and actual execution evidence exist.
- Approval rows remain pending until the owner records an explicit decision.
- The PR's documentation workflow checks repository structure and roadmap continuity only; it is not an independent architecture acceptance test.
