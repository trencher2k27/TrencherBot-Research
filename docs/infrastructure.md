# Infrastructure

## Host

| Item | Value |
| --- | --- |
| Type | Bare metal, single server |
| CPU | AMD Ryzen 9 9950X, 16 cores, one thread per core |
| Memory | about 186 GiB |
| Storage | NVMe |
| OS | Linux 6.8 |
| Region | Frankfurt |
| Clock | NTP-disciplined (chrony), measured error bound 330–373 µs |

One region is in operation. Additional regions are planned only after the first is technically accepted.

## Real-time market data

| Source | What it delivers | Use here |
| --- | --- | --- |
| Geyser gRPC, processed | Executed transactions with results | Primary source of truth for observation |
| Deshred gRPC | Transaction intent before execution | Earlier signal, no execution result |
| Raw UDP shreds | Fragments to reconstruct locally | Decoder research |
| RPC | Snapshots and confirmation | Reconciliation, not the hot path |

Provider names, endpoints and credentials are intentionally not published.

## Submission paths

| Path | Status |
| --- | --- |
| QUIC directly to the current leader's TPU, unstaked | **Tested** and measured |
| Third-party transaction relays | **Tested** and measured |
| Bundle or backrun auction interfaces | **Research**, no production integration claimed |
| Staked connection | **Planned** |

## Monitoring and observability

| Capability | Status |
| --- | --- |
| Raw stream recording with local wall-clock and monotonic timestamps | **Implemented** |
| Append-only decision and execution journals | **Implemented** |
| Independent reconstruction of ledger state from the journal | **Implemented**, offline |
| Offline replay with parity checks between live and batch paths | **Implemented** |
| Static HTML result dashboards | **Implemented** |
| Production alerting and on-call | **Planned** |
