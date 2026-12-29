# ADR-0002: Separate Memory Ownership Domains

- **Status:** Proposed — owner approval pending
- **Date:** 2026-12-29
- **Related specification:** [Phase 0, Section 5](../specifications/phase-00-master-specification-v1.0.md#5-memory-architecture-and-ownership)
- **Related view:** [Memory ownership diagram](../architecture/phase-0-architecture.md#2-memory-ownership-boundaries)

## Context

The master plan distinguishes user-owned persistent memory, system-owned experiential learning and exact project artifacts. It permits different backends for user-owned memory but keeps system-owned experience on laptop-internal storage by default. Without explicit ownership rules, a shared disk or index could blur access, synchronization, deletion and confidentiality boundaries.

## Proposed decision

1. Maintain three logically separate domains: user-owned persistent memory; system-owned local experiential memory; and project artifacts in their original authorized repositories/storage.
2. Separate authorization, schemas/namespaces, provenance, retention/deletion authority and backup/synchronization policy. Physical co-location does not merge ownership.
3. System-owned experiential data remains on laptop-internal storage and MUST NOT automatically synchronize to GitHub, cloud services or external devices. Any encrypted local backup is separately governed.
4. User-owned memory uses only a backend explicitly selected by the user (local, external SSD, private repository or user-approved hybrid). Remote use requires explicit destination, encryption/key custody, sync/conflict and deletion/history policy.
5. Project artifacts stay in the source repository/storage. Memory may keep permitted metadata/references and authorized abstract schemas, not copies of exact artifacts by default.
6. Neural processes have no direct access to either persistent memory domain.

## Alternatives considered

- One shared undifferentiated database: rejected because ownership and retention cannot be reliably enforced.
- Treat system learning as user memory and sync it remotely: rejected because it contradicts the local-only default.
- Copy complete project artifacts into experiential memory: rejected because it duplicates source of truth and creates confidentiality/licensing risk.

## Consequences

- Requires explicit data-domain labels and access checks on every read/write/export.
- Cross-domain transfer becomes a separately authorized operation with provenance.
- Remote user-memory sync requires conflict handling and deletion/history semantics.
- Local-only experiential storage increases local backup and device-loss considerations.

## Owner approval required

Confirm this division, permitted backup semantics and user-memory backend policy. Until approved, no new storage backend or synchronization path is authorized by this ADR.

## Verification obligations

- Attempted cross-domain writes without explicit authorization are denied.
- System experience has no remote auto-sync path.
- Deleting user memory does not delete system experience or project artifacts.
- Model process cannot access any memory store.
- Physical co-location does not bypass logical ownership checks.
