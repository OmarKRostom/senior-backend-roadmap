# Self-Assessment Results — April 30, 2026

## Score Summary

| Area | Score | Notes |
|------|-------|-------|
| **Distributed Systems** | | |
| Consensus (Raft/Paxos) | 1 | Never heard of them |
| Distributed Transactions | 1 | Heard of it only |
| Consistency Models | 1 | Heard of it only |
| Failure Modes | 1 | Heard of it only |
| Message Queues | 2 | Basic publish/consume |
| **System Design** | | |
| End-to-end design | 3 | Decent, can go deep in 1-2 areas |
| API Design | 3 | Deliberate choices |
| Data Modeling | 2 | Doesn't consider sharding upfront |
| Caching | 2 | Knows patterns, not at-scale experience |
| Event-Driven | 2 | Basic async usage only |
| **Production Engineering** | | |
| Observability | **4** | **Strongest area** |
| Database Internals | 2 | EXPLAIN plans only |
| Resilience Patterns | 2 | Basic ALB only |
| Capacity Planning | 3 | Can do napkin math |
| Incident Management | 3 | Has led some |
| **Product & Leadership** | | |
| Biz → Architecture | 3 | Proactive |
| RFC Writing | 3 | Regular practice |
| Mentoring | 3 | Active |

## Key Insights

### Biggest Gap: Distributed Systems Fundamentals
Scores of 1 across consensus, transactions, consistency, and failure modes.
This is the highest-ROI area to invest in — it's the foundation everything else builds on.

### Strength to Leverage: Observability
Score of 4 — this is rare and valuable. Use this as an anchor to understand
distributed systems (you can observe the problems even if you don't yet know the theory).

### Pattern: Theory Gap, Practice Strength
Strong in areas that require doing (observability, incidents, mentoring, design).
Weak in areas that require studying (consensus, consistency models, DB internals).
The plan should be heavy on theory + immediate application.

## Calibrated Priority

1. **Week 1 (CRITICAL):** Distributed systems fundamentals — fill the 1s
2. **Week 2 (HIGH):** System design depth — turn 3s into 4s
3. **Week 3 (HIGH):** Resilience patterns + DB internals — fill the 2s
4. **Week 4 (MEDIUM):** Synthesis — capstone design bringing it all together
