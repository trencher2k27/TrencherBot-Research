# Architecture

This describes the logical design, not a finished system. What exists today is listed under [Component status](#component-status).

## Pipeline

```mermaid
flowchart TD
    A[Read-only feed adapters] --> B[Evidence normalisation]
    B --> C[Canonical market state]
    C --> D[Quotes, fees, risk]
    D --> E[Decision interface<br/>private]
    E --> F[Position and capital authority]
    F --> G[Execution coordination and safety guard]
    G --> H[Submission adapters]
    H --> I[Receipt and settlement reconciliation]
    I --> F
    I --> K[(Append-only evidence)]
    B --> K
```

## Design rules

| Rule | Reason |
| --- | --- |
| One logical owner per state version, position ledger and capital reservation | Regional readers must not create a second authority |
| Observation, availability, execution and finality are distinct facts | An acknowledgement is not a fill |
| Duplicate observations are merged without losing their source | Arrival order is not chain order |
| Unknown or stale evidence fails closed | A missing value is never treated as zero |
| Bounded queues, explicit back-pressure | Overload must be visible, not silent |
| Performance work may not reduce output or durability | Faster by doing less is not a result |

## Transaction processing

```mermaid
sequenceDiagram
    participant Feed
    participant Engine
    participant Guard as Safety gate
    participant Leader
    Feed->>Engine: transaction observed
    Engine->>Engine: decode and update state
    Engine->>Guard: proposed transaction
    Guard-->>Engine: accept or reject
    Engine->>Leader: submit over QUIC
    Leader-->>Feed: included in a block
    Feed->>Engine: own transaction observed
    Engine->>Engine: reconcile fees and position
```

Steps that can be prepared in advance (account resolution, instruction layout, signing where the inputs allow it) are moved off the reaction path.

## Component status

| Component | Status |
| --- | --- |
| Rust workspace: engine, market core, paper ledger | **Implemented**, offline tests |
| Pump.fun event decoding and curve arithmetic | **Implemented** |
| Deshred wire parsing | **Implemented**, replay tested |
| UDP shred reconstruction with FEC | **Research** prototype, replay tested |
| Single-writer paper ledger with recovery | **Implemented**, offline tests |
| On-chain safety guard | **Research** prototype, not released |
| Multi-region operation | **Planned** |
| Unattended live execution | **Not released** |
