# ADR-0003: Bounded Neural Thinker and Host-Owned Authority

- **Status:** Proposed — owner approval pending
- **Date:** 2026-12-29
- **Related specification:** [Phase 0, Section 6](../specifications/phase-00-master-specification-v1.0.md#6-neural-thinker-contract)
- **Related view:** [Neural consultation sequence](../architecture/phase-0-architecture.md#3-neural-consultation-sequence)

## Context

The master plan requires one optional neural thinker and assigns all operational authority to the Rust host. The model is not a tool-using agent. A prompt-only restriction would be insufficient against prompt injection, malformed output or a compromised inference process.

## Proposed decision

1. The V1 neural identity is Liquid AI LFM3-1.7B, text-only, served through llama.cpp. A different model/runtime requires an owner-reviewed ADR.
2. The host may consult it for bounded proposals only. Consultation is optional and the host owns task state before, during and after consultation.
3. The sole application boundary is a versioned, bounded local text protocol with strict request/response schemas.
4. No tool-call, filesystem, MCP, subprocess, permission-grant, persistent-memory mutation, rules mutation or self-approval capability exists in that protocol.
5. The inference process runs with a least-privilege OS identity, approved model artifact access only, no direct network/filesystem/workspace/secret/database/MCP access and bounded local IPC.
6. The host validates both schema and substance. Model confidence and explanations are not verification.
7. Timeout, crash, malformed output or unavailable model is an explicit failure; use deterministic methods where possible or report unresolved. Never silently substitute another model.

## Alternatives considered

- Model-led agent with tools: rejected because it transfers operational authority to the neural component.
- Multiple models or a vision model: outside V1 and incompatible with the single text-only model constraint.
- Prompt-only prohibitions: rejected because prompts cannot enforce OS or API permissions.
- Let model manage experience memory: rejected because memory ownership and eligibility are host-governed.

## Consequences

- Requires host-side schemas, an isolated model process, bounded IPC, cancellation, resource controls and negative tests.
- Q4_K_M and 4K context remain candidate settings pending actual measurement.
- Neural failure cannot disable deterministic system operation.
- Exact sandbox mechanism and model artifact hash must be approved during implementation/evaluation.

## Owner approval required

Confirm model/runtime identity and the no-authority interface; later approve model revision, artifact hash, inference configuration and isolation mechanism based on security/resource evidence.

## Verification obligations

Attempt tool/MCP/file/memory/rule access through prompt content and malformed protocol payloads; all must be rejected or remain inert. P0-N31–P0-N36 additionally verify OS-level network, mount/workspace, credential, process-execution, device and process-identity/capability boundaries. Prove the process has no direct capability using deployed OS-level isolation tests. Verify the host remains functional with the model absent, unavailable, crashed or timed out.
