# Phase 0 Architecture Views

These diagrams are logical architecture views. They define boundaries and responsibility, not implemented processes or verified isolation.

## 1. System context and authority

```mermaid
flowchart TB
    U[Authorized user] -->|request / approval / policy| H
    subgraph HOST["Trusted symbolic host — Rust"]
      H[Executive and task state machine]
      P[Policy and authorization]
      C[Cognition services]
      K[Knowledge and working state]
      M[Memory controller]
      X[Execution controller]
      V[Verification and recovery]
      ER[Specialist engine registry]
      NA[Neural adapter]
      H --> P
      H --> C
      C <--> K
      C <--> M
      H --> ER
      H --> NA
      P --> X
      X --> V
      V --> H
    end
    ER -->|bounded typed invocation| SE[Approved specialist process]
    SE -->|untrusted result + provenance| H
    NA -->|bounded text request / proposal| N[LFM3-1.7B via llama.cpp]
    N -->|proposal only| NA
    X -->|host-authorized operation| T[Filesystem / subprocess / MCP adapters]
    T -->|observations| V
    T --> R[External resources]
    U <-->|status / clarification / approval gate| H
    style N stroke-dasharray: 5 5
```

**Interpretation:** Only the host has the capability to invoke tools and transition task state. Neural and engine outputs return as untrusted data. Human approvals return to host policy; they are never delegated to the thinker.

## 2. Memory ownership boundaries

```mermaid
flowchart LR
    H[Symbolic host memory controller] --> UM
    H --> EM
    H --> AR
    subgraph USER["User-owned memory domain"]
      UM[User-selected backend
local / SSD / private Git / approved hybrid]
      UK[User-authorized encryption keys
and deletion policy]
      UM --- UK
    end
    subgraph SYSTEM["System-owned experiential domain"]
      EM[Local laptop-internal experience store]
      EL[Provenance / scope / eligibility lifecycle]
      EM --- EL
    end
    subgraph ARTIFACTS["Project artifact domain"]
      AR[Original authorized repositories
and file stores]
      REF[Permitted references / hashes / commit IDs]
      AR --- REF
    end
    UM -. no implicit transfer .-> EM
    EM -. no automatic remote sync .-> CLOUD[Remote services]
    AR -. no default content copying .-> EM
    AR -. no default content copying .-> UM
    style UM stroke-width: 2px
    style EM stroke-width: 2px
    style AR stroke-width: 2px
```

**Interpretation:** Ownership and policy remain separate even when stores share a disk. The arrows from the host mean controlled access, not unrestricted access. Cross-domain transfer requires explicit authorization, provenance and an applicable policy.

## 3. Neural consultation sequence

```mermaid
sequenceDiagram
    participant U as User
    participant H as Rust host
    participant P as Policy / risk gate
    participant N as Neural adapter
    participant L as LFM3 via llama.cpp
    participant V as Proposal validator
    participant X as Host executor
    U->>H: Task request
    H->>P: Check policy, need and data scope
    P-->>H: Allow bounded consultation / deny / no need
    alt Consultation allowed
      H->>N: Minimal sanitized request
      N->>L: Versioned text envelope
      L-->>N: Untrusted proposal
      N->>V: Parsed bounded response
      V->>P: Re-check constraints and authority
      P-->>V: Validation and policy result
      V-->>H: Accepted-for-consideration or rejected
    else No consultation
      H->>H: Use deterministic path or report unresolved
    end
    Note over L,X: No direct path from LFM3 to tools, files, memory or executor
    H->>P: Classify any proposed consequential operation
    P-->>H: Require user approval when policy says so
    opt Human approval required
      H->>U: Exact operation, scope, diff/data, side effects and risk
      U-->>H: Approve or deny
    end
    H->>X: Typed authorized operation only
    X-->>H: Observed result / explicit unknown
```

## 4. Tool authorization state machine

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Classified: host creates typed action
    Classified --> Denied: prohibited / scope invalid
    Classified --> Ready: pre-authorized and non-consequential
    Classified --> AwaitingHuman: consequential or no applicable grant
    AwaitingHuman --> Denied: denied / expired / ambiguous
    AwaitingHuman --> Ready: exact action digest approved
    Ready --> Revalidated: preconditions and grant rechecked
    Revalidated --> Denied: material change / stale grant
    Revalidated --> Executing: host executor
    Executing --> Verifying: side effect returned
    Executing --> Unknown: external result ambiguous
    Verifying --> Completed: postcondition verified
    Verifying --> Failed: postcondition disproved
    Verifying --> Unknown: verification inconclusive
    Unknown --> Reconciliation: inspect actual state
    Reconciliation --> Completed: effect confirmed
    Reconciliation --> Failed: no effect / compensated
    Reconciliation --> Unknown: cannot establish outcome
```

## 5. Interface boundary summary

| Boundary | Initiator | Data crossing | Prohibited authority |
|---|---|---|---|
| User ↔ host | User / host | Instructions, questions, approval decisions, status | User-facing model text cannot itself authorize |
| Host ↔ LFM3 | Host adapter | Sanitized, bounded text request and proposal response | No files, MCP, execution, memory or policy control |
| Host ↔ specialist engine | Approved adapter | Typed bounded input/result and provenance | No host policy or arbitrary data access |
| Host ↔ filesystem | Host file adapter | Capability-scoped paths/handles and results | No direct model access |
| Host ↔ MCP | Host MCP adapter | Per-tool authenticated request/result | No model-initiated invocation |
| Host ↔ user memory | Memory controller | User-owned records under user-selected backend | No silent write by ESM or model |
| Host ↔ experiential memory | Memory controller | Local records and validated schemas | No remote auto-sync or user-memory ownership |
| Host ↔ project artifacts | Authorized file/repo adapter | Original artifact references and permitted contents | No default copying into memory |

**Status:** Design-only. Implemented process isolation, access controls, sequence behavior and operational measurements remain phase-specific verification work.
