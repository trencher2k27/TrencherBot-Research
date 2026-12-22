# Research

Strategy logic, signals, models and thresholds are private and not described here.

## DEX event decoding

| Venue | Scope | Status |
| --- | --- | --- |
| Pump.fun bonding curve | Trades and creations from transaction events, reserve tracking, fee-aware curve arithmetic | **Implemented** |
| PumpSwap | Account binding and quote verification on recorded data | **Research** |

Decoded events are checked against independently reconstructed reserves and, where possible, on-chain account state.

## Orderflow analysis

- Reconstruction of per-token trade sequences in block order from recorded streams.
- Measurement of how price and activity develop in the positions and slots after an observed trade.
- Participant-level flow aggregation using public on-chain data only.

## Execution quality research

| Question | Measured by |
| --- | --- |
| Does the transaction land? | Landing rate |
| In which slot? | Slot offset |
| How far behind the trigger? | In-block distance |
| What did it cost? | Base fee, priority fee, tip, venue fees |
| What did price impact do? | Quote at decision versus state at inclusion |

A recurring finding: **simulations that assume ideal placement overstate results.** Replays are therefore evaluated at measured landing distances.

## Non-sandwich backrun research

```mermaid
flowchart LR
    T[Observed transaction] --> P[State change it causes]
    P --> Q[Can a following transaction<br/>be placed, and how close?]
    Q --> E[Cost, impact and failure analysis]
```

Boundaries:

- Reaction only after the observed transaction.
- No paired orders around a third party's trade, and no attempt to worsen another user's execution.
- Offline analysis first. Live probes are capped and approved individually.

Open problem: placing a transaction immediately behind its trigger is not achievable with ordinary submission in our measurements. Studying backrun or bundle interfaces that offer this is a main reason for provider discussions.

## Other ongoing work

- Comparison of three UDP shred decoding approaches (batch, entry-incremental, transaction-incremental). **In progress, no results published.**
