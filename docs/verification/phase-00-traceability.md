# Phase 0 Requirement-to-Document Traceability

**Specification:** [Phase 0 Master Specification v1.0.0-draft](../specifications/phase-00-master-specification-v1.0.md)  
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
| RQ-10 Data models, interfaces, dependencies, failure | §§11–13 | Architecture Views §5 | P0-AC-10; contract/recovery tests |
| RQ-11 Verification, acceptance, negative tests, reproducibility | §14 | Phase 0 Verification Plan | P0-AC-11; independent review record |
| RQ-12 Risks, contradictions and owner decisions | §§15–17 | Owner Decision Register; ADR-0002–0005 | P0-AC-12; owner-decision audit |
| RQ-13 Every user-mandated architecture constraint | §§2, 5–10 | ADRs 0001–0005 and diagrams | Constraint-by-constraint diff/spec audit |
| RQ-14 Documentation-only scope | §1.4; §14.3 | PR changed-file list | P0-AC-14 file-scope audit |
| RQ-15 Independent review and approval before acceptance | §17 | independent-review-template.md | P0-AC-15 signed review/approval evidence |

## Constraint-level traceability

| Constraint | Normative anchor | How enforced in design | Test or evidence |
|---|---|---|---|
| Rust symbolic host is authoritative | INV-01; §§3–4 | Host owns task state, policy, adapters and execution | Neural isolation and action-dispatch tests |
| Neural thinker is optional and bounded | INV-02; §6 | Host chooses consultation and validates proposals | Host-without-model test |
| Only LFM3-1.7B text-only through llama.cpp | INV-03; §6.1 | Single-model allowlist; changes require ADR | Deployment artifact/config audit |
| Neural has no direct tool/file/MCP/memory/rule/approval authority | INV-04; §6.3–6.6 | OS isolation and protocol without action endpoints | Negative access tests and process inspection |
| User memory distinct from system experience | INV-05; §5 | Separate domain, access, retention and provenance | Cross-domain access/write/delete tests |
| ESM local-only by default | INV-06; §5.1 | No remote-sync connector for ESM | Configuration/API/network tests |
| Consequential actions require human authorization | INV-08; §8 | Digest-bound host approval | Approval denial/replay/change tests |
| Specialist engines evaluated before adoption | INV-09; §7 | Registry admission state machine | Unapproved-engine denial and license evidence |
| 8 GB CPU-first Linux target | §10 | Measurement-led admission and load gating | Reproducible target-hardware benchmark |
| Unknown is not success | INV-10; §§3.3, 11.7, 13 | Explicit result algebra | Timeout/unknown/partial-outcome tests |

## Coverage notes

- A requirement is **specified** when a normative section exists. This is not proof that the runtime requirement has been implemented.
- A test is **planned** until a test harness and actual execution evidence exist.
- Approval rows remain pending until the owner records an explicit decision.
- The PR's documentation workflow checks repository structure and roadmap continuity only; it is not an independent architecture acceptance test.
