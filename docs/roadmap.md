# Research roadmap

Items are intentions, not commitments, and carry no dates.

```mermaid
flowchart LR
    A[Measured baseline<br/>one region] --> B[Longer, repeated<br/>feed and landing studies]
    B --> C[Backrun-capable<br/>submission paths]
    C --> D[Operational hardening]
    D --> E[Additional regions]
```

| Stage | Work | Status |
| --- | --- | --- |
| Baseline | Decoding, recording, replay, first landing measurements | **Done**, single region |
| Repeatability | Multi-hour and multi-day feed and landing studies across leader schedules | **Planned** |
| Submission | Evaluate backrun or bundle interfaces and staked connectivity | **Planned** |
| Decoding | Finish the shred decoder comparison on live receive-only data | **Research** |
| Operations | Alerting, power-loss durability tests, independent security review | **Planned** |
| Regions | Expand only after the first region is accepted | **Planned** |

## Open questions

1. Which pre-execution sources are earliest *and* correct under load?
2. How much of in-block distance is feed delay, and how much is the submission path?
3. Which interfaces allow placement directly after a trigger without enabling sandwiching?
4. How stable are landing figures across leader clients and times of day?
