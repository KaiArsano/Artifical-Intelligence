# Phase 0 — Decisions Requiring Repository-Owner Approval

**Status:** Open — proposals below are not approvals.  
**Date opened:** 2026-12-29  
**Updated:** 2026-12-31  
**Baseline:** Phase 0 Master Specification v1.0.1-draft

This register distinguishes decisions that freeze the Phase 0 architecture from choices that belong to later implementation. Deferral does not authorize the affected feature.

## 1. Decisions required for Phase 0 acceptance

The following confirm architectural principles only. They do not approve an implementation, dependency, runtime capability or empirical claim.

| ID | Decision to confirm | Proposed Phase 0 baseline | Details deliberately deferred |
|---|---|---|---|
| OD-01 | Architecture constitution and authority hierarchy, including INV-01–INV-12 | Rust host authoritative; neural output and external content untrusted; invariant changes require owner-reviewed ADR | Concrete code and enforcement tests belong to owning phases |
| OD-02 | Three memory ownership domains and local-only-by-default system experience | Separate user memory, system experience and project artifacts by ownership, access, provenance and lifecycle; no automatic remote sync for system experience | User-memory backend, backup, encryption/key custody, conflict and historical deletion policy before those features are enabled |
| OD-03 | Host-enforced authorization and human approval for consequential actions | Models, tools and remembered procedures cannot grant permission or supply approval; authorization is scoped to the exact action | Exact risk classes, routine grants, expiry/revocation parameters and approval UX before execution is enabled |
| OD-04 | V1 neural identity and optional/proposal-only role | At most one planned thinker: Liquid AI LFM3-1.7B, text-only, through llama.cpp; host controls consultation and authority | Artifact hash/revision, quantization, runtime version, context/generation settings and suitability before Phase 15 deployment |
| OD-05 | Required neural isolation properties | Dedicated least-privilege process; no direct network, workspace, credentials, memory, MCP, shell/subprocess or device-control authority; bounded local IPC | Concrete Linux sandbox, namespace/seccomp profile and IPC implementation in Phase 15 |
| OD-06 | Intended target environment class | CPU-first Linux laptop, approximately 8 GB physical RAM, as a design target rather than a feasibility claim | Exact hardware profile and measured numeric caps before Phase 18 acceptance |
| OD-07 | Specialist-engine admission governance | Candidate → evaluating → approved; no engine is approved just because it is named in the plan | Individual engine versions, capability fit, isolation, resource profile, maintenance and licensing during integration (principally Phase 12) |

**Phase 0 acceptance rule:** OD-01 through OD-07 require explicit owner decisions before P0-AC-15 can pass. Approval freezes the baseline principles only; it does not approve deferred implementation details or claim that controls are implemented.

## 2. Decisions deferred to later phases or feature gates

| ID | Deferred decision | Interim rule until decided | Required decision point |
|---|---|---|---|
| OD-08 | Resolve master-plan wording about neural proposals for substantial source-code work while consultation is optional | Consultation remains optional; host uses a safe deterministic path or stops/reports unresolved. The model never gains execution authority. | Before Phase 16 code-development workflow specification |
| OD-09 | Select any remote user-memory backend and its encryption/key custody, sync/conflict, backup and historical deletion semantics | No remote backend or synchronization until the user explicitly selects and approves it | Before enabling private-repository or hybrid remote memory |
| OD-10 | Set audit/event retention periods, access, redaction and deletion policy | Record only necessary metadata; exclude credentials and unnecessary private payloads; align audit ownership with the affected domain | Before persistent audit storage and retention jobs |
| OD-11 | Select the repository's own license | No license is added or presumed; no reuse/redistribution permission is implied | Before public redistribution, publication or reuse of repository contents |
| OD-12 | Decide exact categories and scope of standing pre-authorization, including categories that always require per-action approval | No blanket pre-authorization; any routine grant must be narrow, scoped, revocable and subordinate to hard prohibitions | Before pre-authorized operation classes are enabled |

A phase MUST NOT enable a feature whose decision gate remains unresolved. Deferred items do not block Phase 0 merely because their future implementation details are not yet selected.

## 3. Decision-record requirements

For each decision, record:
- **Decision:** Approve / Reject / Revise / Defer.
- **Owner:** repository owner.
- **Date and reference:** exact commit, ADR or signed decision.
- **Rationale:** constraints, alternatives and trade-offs.
- **Required changes:** affected specification, ADR and verification records.
- **Implementation gate:** phases/features permitted or blocked.

## 4. Current approval record

| ID | Classification | Decision | Owner / date | Evidence |
|---|---|---|---|---|
| OD-01–OD-07 | Phase 0 acceptance gates | Pending | — | No approval recorded |
| OD-08–OD-12 | Later phase / feature gates | Deferred; no Phase 0 approval implied | — | See decision points above |

**Phase 0 remains unaccepted until OD-01–OD-07 are explicitly decided, applicable acceptance evidence is reviewed, and the independent-review/owner-approval record is completed.**
