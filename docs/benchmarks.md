# Benchmarks

All values were measured on the host in [Infrastructure](infrastructure.md) in December 2026. Providers are anonymised. Percentiles are over the stated sample only.

## 1. Feed timing

Deshred stream against processed Geyser, same filter, same host clock, one window of about 25 seconds.

| Metric | Value |
| --- | --- |
| Matched transactions | 6,006 |
| Share where deshred arrived first | 99.7 % |
| Lead p5 / p25 / p50 | 0.48 / 1.46 / 2.61 ms |
| Lead p75 / p95 / p99 | 4.18 / 6.81 / 10.48 ms |

The two streams carry different things (intent versus execution result), so this is not a like-for-like provider ranking.

## 2. Transaction landing

### 2.1 Direct-to-leader probes

Minimal transactions carrying an on-chain condition that could not be met, so each was **rejected by design** after inclusion. Sent over QUIC, unstaked, no tip, only when a nearby leader was scheduled.

| Metric | Value |
| --- | --- |
| Sent / landed | 1,000 / 937 (93.7 %) |
| Send to observed in feed, p25 / p50 / p75 / p90 | 38.3 / 56.5 / 79.6 / 104.2 ms |
| Included in the slot current at arming / one slot later / later | 578 / 330 / 29 |

The tail is long (p99 about 12.9 s), driven by the few probes included many slots later. A separate run of 100 plain probes, without the condition, paced at 20 ms intervals, landed 100 of 100.

### 2.2 Reactive probes through a relay

A memo transaction sent in response to an observed DEX transaction. Distance is the number of block positions between the trigger and our transaction.

| Metric | Value |
| --- | --- |
| Sent / landed | 50 / 50 |
| Same slot / next slot | 22 / 28 |
| Distance min / p25 / p50 / p75 | 27 / 82 / 116 / 257 transactions |
| Local reaction p50 / p99 | 0.050 / 0.18 ms |
| Relay acknowledgement p50 | 0.24 ms |

The local share of the delay is small. Placement is dominated by how late the trigger is seen and by the path to the leader.

### 2.3 Concurrent route comparison

Ten triggers, one probe per route at the same moment, nearby leaders only. **Small sample: indicative only.**

| Route | Landed | Same slot | Median distance |
| --- | --- | --- | --- |
| Relay, low priority fee | 10/10 | 8 | 137.5 |
| Relay, about 125x priority fee | 10/10 | 8 | 131 |
| Direct QUIC to leader | 10/10 | 9 | 106 |

## 3. Processing latency (recorded data)

Local processing time only, on one recorded window and its offline replay. No network time is included. These are research-harness figures, not an optimised production path.

| Stage | n | p50 | p95 | p99 |
| --- | --- | --- | --- | --- |
| Executed-transaction event decode | 229,135 | 2.2 µs | 3.9 µs | 6.2 µs |
| Pre-execution wire parse | 229,135 | 3.9 µs | 5.6 µs | 6.9 µs |
| In-memory index query | 38,029 | 0.29 µs | 0.37 µs | 0.41 µs |
| In-memory state update | 456,348 | 2.1 µs | 9.6 µs | 14.7 µs |
| Durable journal commit per batch (NVMe) | 7,140 | 953 µs | 1,170 µs | 1,314 µs |

## 4. Capacity and recovery (archive replay)

| Test | Result |
| --- | --- |
| Paced load, 456,348 events | Completed in 72.1 s with full verification |
| Unpaced verified throughput, this pipeline | about 43,000 to 46,000 events/s |
| Same with one competing process on the core | about 28,000 events/s |
| Offered 84,509 events/s | **Not sustained**: backlog grew to 1.6 s |
| Process killed before and after a commit | Recovered in 820–853 ms from the verified archive |

Power-loss durability has not been tested.

## 5. Shred decoding correctness

| Check | Result |
| --- | --- |
| Block footers parsed after a decoder fix, two recorded windows | 62 of 62 |
| Decoded transactions compared byte for byte with the reference client | 19,399 matched |
| Footer recovery with the direct footer shreds removed (FEC) | 62 of 62 |

This is structural compatibility on recorded data. It says nothing about finality or execution success.
