# TrencherBot Research

Engineering research on low-latency Solana infrastructure: market data ingestion, DEX event decoding, transaction landing and execution-quality measurement.

This repository is a **public summary**. The implementation lives in private repositories. Nothing here contains production code, strategy logic or credentials.

## Project overview

TrencherBot is an independent engineering project studying one question:

> How early can a market event be observed *correctly*, and where in the block does a transaction that reacts to it actually land?

The work is measurement first. Claims are tied to a sample size, a method and stated limits, and negative results are kept.

| Area | What we do | Status |
| --- | --- | --- |
| Market data | Geyser gRPC and pre-execution (deshred) streams; UDP shred processing | **Measured** / research |
| Decoding | Pump.fun trade and creation events; PumpSwap research | **Implemented** (Pump.fun) / research (PumpSwap) |
| Transaction processing | Construction, pre-signing, direct-to-leader QUIC submission | **Tested** with capped mainnet probes |
| State and accounting | Single-writer ledger, durable journal, crash recovery | **Implemented**, tested offline |
| Execution quality | Landing rate, slot offset, in-block distance | **Measured** |
| Continuous production trading | | **Not released** |

Status labels are used consistently across this repository:

| Label | Meaning |
| --- | --- |
| **Implemented** | Code exists and passes its tests |
| **Tested** | Exercised against recorded data or capped live probes |
| **Measured** | A published number with sample size and method |
| **Research** | Under investigation, no claim of readiness |
| **Planned** | Not built yet |

## Architecture at a glance

```mermaid
flowchart TB
    subgraph Ingest
        G[Geyser gRPC<br/>executed transactions]
        D[Deshred stream<br/>pre-execution]
        U[UDP shreds<br/>research]
    end
    G --> N[Decode and normalise]
    D --> N
    U -.-> N
    N --> M[(Market state)]
    M --> R[Decision layer<br/>private]
    R --> S[Safety gates and<br/>capital authority]
    S --> T[Submission<br/>QUIC to leader or relay]
    T --> O[Observation and<br/>reconciliation]
    O --> M
    N --> J[(Recorded evidence)]
    O --> J
```

## Headline measurements

| Measurement | Result | Sample |
| --- | --- | --- |
| Deshred stream lead over processed Geyser, same host and clock | median **2.61 ms** (p95 6.81 ms) | 6,006 matched transactions |
| Direct QUIC submission, nearby leaders: landed | **93.7 %** | 937 of 1,000 probes |
| Same probes, send to observed in feed | median **56.5 ms** (p90 104 ms) | 937 landed probes |
| Local reaction: trigger received to send call | median **0.050 ms** | 50 probes |
| Event decode, recorded data | p50 **2.2 µs**, p99 6.2 µs | 229,135 events |
| Durable journal commit per batch, NVMe | p50 **953 µs**, p99 1.31 ms | 7,140 batches |

These come from one server, in one region, in short windows. They are not service levels. Full conditions and limits are in [Benchmarks](docs/benchmarks.md) and [Methodology](docs/methodology.md).

## Research scope and conduct

- The research described here targets **non-sandwich** backruns: reacting after a transaction, never placing orders around it to worsen its execution.
- No sandwich execution is implemented, and provider access requested for this research is not to be used for it.
- Live probes are small, capped and explicitly approved run by run.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | Pipeline, ownership rules, safety boundaries |
| [Infrastructure](docs/infrastructure.md) | Host, data paths, submission paths, observability |
| [Benchmarks](docs/benchmarks.md) | Anonymised measured results |
| [Methodology](docs/methodology.md) | How numbers are produced and what they do not show |
| [Research](docs/research.md) | Orderflow, execution quality and backrun research |
| [Roadmap](docs/roadmap.md) | Planned work and open questions |

## What we are looking for from infrastructure providers

- Earlier, correct visibility of transaction flow, with documented semantics for each stream.
- Submission paths with measurable placement, including non-sandwich backrun or bundle interfaces.
- Clear terms on rate limits, allowed use and regional availability.

No partnership, integration or endorsement by any third party is claimed.
