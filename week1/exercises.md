# Week 1 Exercises: Distributed Systems Deep Dive

## Exercise 1: Dependency Graph (Day 1-2)

Map the distributed systems in your domain. For each service:

```
Service: _______________
- Upstream dependencies: [list]
- Downstream dependents: [list]
- Data store(s): [list]
- Communication pattern: [sync/async/both]
- Failure impact: [what breaks if this dies?]
- Recovery mechanism: [retry? circuit breaker? fallback?]
- SLO: [if known]
```

Draw the full graph. Circle single points of failure in red.

**Questions to answer:**
1. Which service failure would cause the most customer impact?
2. Which failures are silent (no alert, just degraded experience)?
3. Where are you making synchronous calls that could be async?

---

## Exercise 2: Failure Mode Analysis (Day 3-4)

Pick your most critical user journey (e.g., placing an order). For each step:

| Step | Service(s) | What can fail? | Probability | Blast Radius | Detection Time | Recovery Time | Mitigation |
|------|-----------|----------------|-------------|--------------|----------------|---------------|------------|
| 1 | | | | | | | |
| 2 | | | | | | | |

**Think about:**
- Network partitions between services
- Database becomes read-only (disk full, replication lag)
- Third-party service returns 500s
- Message queue backs up
- Cache stampede after restart
- DNS resolution failure
- Certificate expiry
- Memory leak causing OOM after 6 hours

---

## Exercise 3: Write the Analysis (Day 5)

Template:

```markdown
# Distributed Systems Risk Analysis: [Domain]

## Executive Summary
[2-3 sentences. What are we most at risk for and what should we prioritize?]

## Risk 1: [Name]
- **Description**: What could happen
- **Likelihood**: Low/Medium/High (with reasoning)
- **Impact**: What breaks, who is affected, estimated blast radius
- **Current Mitigation**: What we have today
- **Gap**: What's missing
- **Recommendation**: Specific action to take
- **Effort**: S/M/L

## Risk 2: [Name]
[same structure]

## Risk 3: [Name]
[same structure]

## Priority Matrix
| Risk | Likelihood | Impact | Current Coverage | Priority |
|------|-----------|--------|-----------------|----------|

## Next Steps
[Concrete actions with owners and timelines]
```

---

## Exercise 4: Design Challenge (Day 6-7)

### Design a Distributed Rate Limiter

**Requirements:**
- Multi-region food delivery platform (5 regions)
- Must support per-user, per-API, and per-vendor rate limits
- Must handle 100K requests/second globally
- Limits must be enforced within 10% accuracy
- Must not add more than 5ms p99 latency
- Must survive the failure of any single region
- Must support dynamic limit changes (e.g., during flash sales)

**Your design should cover:**
1. Algorithm choice (token bucket, sliding window, etc.) and why
2. Storage: where do counters live? How are they synchronized?
3. Consistency: what happens during a network partition?
4. Hot keys: how do you handle a viral vendor getting 10x traffic?
5. Observability: how do you know rates are being enforced correctly?
6. Deployment: how do you roll this out without breaking existing traffic?

**Format:**
- High-level architecture diagram (ASCII is fine)
- Component descriptions
- Data flow for a single request
- Failure scenarios and handling
- Trade-offs you explicitly chose

**Time limit: 90 minutes. Set a timer.**

---

## Concept Quick-Checks

After your study sessions, answer these without looking anything up:

### Replication
1. What's the difference between synchronous and asynchronous replication?
2. When would you choose multi-leader over single-leader replication?
3. What is split-brain and how do you prevent it?

### Partitioning
1. Hash partitioning vs range partitioning — when would you pick each?
2. What happens to joins when data is partitioned across nodes?
3. What is a hot spot and how do you mitigate it?

### Transactions
1. What guarantees does 2PC provide? What does it sacrifice?
2. Describe the Saga pattern. When is it better than 2PC?
3. What is the outbox pattern and what problem does it solve?

### Consistency
1. Explain the difference between linearizability and serializability.
2. When is eventual consistency actually fine? Give a real example.
3. What does the CAP theorem actually say? (hint: it's more nuanced than most people think)

*If you can't answer these clearly, re-read the relevant DDIA chapter before moving on.*
