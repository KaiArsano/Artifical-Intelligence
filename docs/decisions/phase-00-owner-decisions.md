# Phase 0 — Decisions Requiring Repository-Owner Approval

**Status:** Open — no decision below is approved by this PR  
**Date opened:** 2026-12-29  
**Purpose:** Make decisions visible rather than silently converting proposals into frozen policy.

The Phase 0 specification can be reviewed as a coherent design candidate while these decisions remain open. Phase 0 must not be marked Accepted, and affected implementation work must not treat the proposals as approved, until the owner records the decisions and any required ADR updates.

| ID | Decision required | Proposed default | Impact / latest point needed |
|---|---|---|---|
| OD-01 | Approve the Phase 0 architecture constitution and authority hierarchy (INV-01–INV-12). | Approve the symbolic-authoritative, proposal-only neural and explicit memory-domain boundaries. | Before Phase 0 acceptance and Phase 1 design baseline. |
| OD-02 | Confirm final memory ownership and backup policy in ADR-0002. | User memory follows a user-selected backend; system experience stays on internal storage and never auto-syncs; artifacts remain at source. | Before any persistent-memory backend is implemented (Phases 1/10/11/13). |
| OD-03 | Approve consequential-action categories, pre-authorization scope, expiry and revocation rules in ADR-0004. | Digest-bound, single-use approval; explicit per-action approval for destructive/external/high-impact actions. | Before any file mutation, subprocess, MCP or external-action execution is enabled. |
| OD-04 | Confirm the exact LFM3-1.7B artifact/revision, integrity hash, quantization and runtime version. | Retain LFM3-1.7B text-only through llama.cpp; evaluate GGUF Q4_K_M, no substitute. | Before model artifact is downloaded or Phase 15 implementation is accepted. |
| OD-05 | Approve neural process isolation mechanism and IPC protocol. | Dedicated least-privilege process, no network/workspace/secret/database/MCP access, bounded local IPC. | Before neural runtime is enabled (Phase 15). |
| OD-06 | Approve actual hardware profile and numeric resource caps. | Approximately 8 GB CPU-first Linux target; use benchmark-derived caps, not invented thresholds. | Before performance targets are frozen; hardware details needed for Phase 18. |
| OD-07 | Approve specialist-engine registry governance and later individual dependencies/licenses. | Candidate → evaluating → approved; evaluate Z3 first; other named engines remain candidates. | Governance before Phase 12; each engine approval before adoption. |
| OD-08 | Resolve the master-plan wording that substantial authored code should follow a neural-proposal workflow while the thinker is optional. | Neural consultation is optional; use safe deterministic paths or report unresolved when unavailable. | Before Phase 16 code-development workflow is specified. |
| OD-09 | Confirm user-memory remote storage, encryption/key custody, conflict, backup and historical deletion policy. | No remote user-memory backend until explicitly selected and policy-approved; system experience stays local. | Before enabling private Git/hybrid sync. |
| OD-10 | Confirm audit/event retention, redaction and owner-access policy. | Minimal metadata and hashes; no secrets or unnecessary private payloads; retention scoped to domain. | Before audit persistence is implemented. |
| OD-11 | Decide the repository's own license. | No license is added or presumed by this work. | Before public redistribution or reuse of repository contents. |
| OD-12 | Confirm whether any consequential category can ever be covered by standing pre-authorization. | No blanket pre-authorization; narrow reversible routine operations only, subject to scoped grant. | Before approval subsystem acceptance. |

## Decision record template

For each ID, record:
- **Decision:** Approve / Reject / Revise / Defer.
- **Owner:** repository owner.
- **Date and reference:** exact commit/ADR or signed decision.
- **Rationale:** constraints, alternatives and trade-offs.
- **Required changes:** specification/ADR/tests affected.
- **Implementation gate:** whether an affected phase may proceed.

## Current approval record

| ID | Decision | Owner / date | Evidence |
|---|---|---|---|
| OD-01–OD-12 | Pending | — | No approval recorded |
