# Methodology

## Principles

| Principle | Practice |
| --- | --- |
| Same clock for comparisons | Arrival times are taken on one host with a monotonic clock |
| Match by identity | Observations are paired on signature and slot |
| Keep the denominator | Missing, late and conflicting observations are counted |
| Report distributions | p50, p95 and p99 with sample size, not averages alone |
| Separate populations | Replay, synthetic and live numbers are never pooled |
| Separate build from review | Important changes are checked by a reviewer who did not write them |
| Test on data not used for fitting | Rules are chosen on some periods and checked on others |

## Latency definitions

```mermaid
flowchart LR
    A[Event in a block] --> B[Feed delivers it] --> C[Local decode and decision] --> D[Submit] --> E[Leader includes ours] --> F[Feed delivers ours]
```

| Name | From | To |
| --- | --- | --- |
| Local reaction | Trigger received | Send call |
| Send to feed | Send call | Own transaction received from the feed |
| In-block distance | Trigger position | Own position, in transactions |
| Feed lead | Arrival on stream X | Arrival on stream Y, same transaction |

A relay acknowledgement is recorded separately and never counted as inclusion.

## What these measurements do not show

- One host and one region. Nothing is known about other locations.
- Windows of seconds to hours. Network conditions, leader schedule and load vary.
- Probes were restricted to nearby leaders where stated, which flatters landing figures.
- Block positions are not units of time.
- A landed probe does not mean a trade would have been profitable or even executable.
