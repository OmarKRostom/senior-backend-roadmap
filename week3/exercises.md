# Week 3 Exercises: Production Engineering & Resilience

## Exercise 1: Observability Audit (Day 1-2)

Pick a service you own. Answer every question:

### Metrics
- [ ] What's the p50/p95/p99 latency right now?
- [ ] What's the error rate by endpoint?
- [ ] What's the request rate? Is it normal for this time?
- [ ] What's the CPU/memory utilization?
- [ ] Are there any saturated resources (thread pools, connection pools, disk)?
- [ ] Do you have business metrics (orders/min, successful checkouts)?

### Logs
- [ ] Can you find logs for a specific request ID?
- [ ] Can you correlate logs across services for one user journey?
- [ ] Are log levels used correctly (not everything is INFO)?
- [ ] Are sensitive fields redacted?

### Traces
- [ ] Can you trace a request end-to-end across services?
- [ ] Can you identify which service is the bottleneck?
- [ ] Do spans include relevant metadata (user ID, order ID)?

### Alerts
- [ ] Do alerts fire before customers notice?
- [ ] Is there a runbook for every alert?
- [ ] When was the last false positive? (if never, alerts might be too loose)
- [ ] Are there SLO-based alerts (burn rate)?

**Deliverable:** Write up gaps and a prioritized improvement plan.

---

## Exercise 2: Chaos Experiment Design (Day 3)

Design (don't run!) a chaos experiment:

```markdown
# Chaos Experiment: [Name]

## Hypothesis
"We believe that when [failure condition], [system] will [expected behavior]
because [mechanism]. Customer impact will be [none/degraded/outage] for [duration]."

## Steady State
[What does "normal" look like? What metrics confirm the system is healthy?]

## Method
[Exact steps to inject failure]
- Tool: [Chaos Monkey, Litmus, manual, etc.]
- Target: [specific service/component]
- Blast radius: [what's affected]
- Duration: [how long]

## Abort Conditions
[When do you stop the experiment immediately?]
- Metric X exceeds Y
- Customer-facing errors above Z%
- On-call is paged

## Expected Results
[What should happen?]
- Traffic reroutes to [backup]
- Circuit breaker opens within [N] seconds
- Fallback response served
- Alert fires within [N] seconds

## What We'd Learn
- If hypothesis confirmed: [conclusion]
- If hypothesis rejected: [what we need to fix]

## Prerequisites
- [ ] Team is aware
- [ ] Runbook exists for manual recovery
- [ ] Monitoring dashboards are open
- [ ] This is NOT during peak hours
```

---

## Exercise 3: Capacity Planning (Day 4)

```markdown
# Capacity Plan: [Service Name]

## Current State
- Traffic: [req/sec current, peak]
- Compute: [instances, CPU%, memory%]
- Storage: [current usage, growth rate]
- Database: [connections used/available, IOPS]

## Growth Projection
- Expected traffic in 6 months: [based on what data?]
- Expected traffic in 12 months: [based on what data?]

## Bottleneck Analysis
| Resource | Current | At 2x Traffic | At 5x Traffic | Breaks At |
|----------|---------|---------------|---------------|-----------|
| CPU | | | | |
| Memory | | | | |
| DB Connections | | | | |
| DB IOPS | | | | |
| Network | | | | |
| Storage | | | | |
| External API limits | | | | |

## What Breaks First?
[The single resource that will fail first under growth. This is your priority.]

## Recommendations
| Action | Impact | Cost | Priority | Timeline |
|--------|--------|------|----------|----------|

## Cost Analysis
- Current monthly cost: $___
- Cost at 2x: $___
- Cost per optimization: $___
- Optimization ROI: ___
```

---

## Exercise 4: Incident Response Playbook (Day 5)

```markdown
# Incident Playbook: [Service Name]

## Service Overview
- What it does: [1 sentence]
- Who depends on it: [list]
- Business impact of outage: [orders lost, revenue/min]

## Common Incidents

### Incident Type 1: [e.g., "High Error Rate"]

**Detection:** [Which alert fires? What does the dashboard show?]

**Triage Checklist (first 5 minutes):**
1. [ ] Check: was there a recent deployment? → rollback
2. [ ] Check: is a downstream dependency down? → [how to check]
3. [ ] Check: is there a traffic spike? → [how to check]
4. [ ] Check: database health → [specific queries/dashboards]
5. [ ] Check: resource utilization → [what to look at]

**Mitigation (stop the bleeding):**
- Option A: Rollback deployment → [exact command]
- Option B: Scale up → [exact command]
- Option C: Enable fallback → [feature flag / config change]
- Option D: Rate limit traffic → [how]

**Communication:**
- Internal: Post in #incidents with [template]
- External: [who decides on customer-facing comms?]

**Post-Incident:**
- [ ] Timeline written within 24h
- [ ] Root cause identified
- [ ] Action items created with owners
- [ ] Post-mortem meeting scheduled

### Incident Type 2: [e.g., "Database Connection Exhaustion"]
[same structure]

### Incident Type 3: [e.g., "Kafka Consumer Lag"]
[same structure]
```

---

## Exercise 5: Multi-Region Failover Design (Day 6-7)

**Prompt:** Design a multi-region failover strategy for your platform.

**Consider:**
1. **Data replication:** What data needs to be in every region? What can be regional?
2. **Traffic routing:** DNS-based? Load balancer? Application-level?
3. **Failover trigger:** Automatic or manual? What signals indicate a region is unhealthy?
4. **Failover time:** How fast can you switch? What's the data loss window?
5. **Failback:** How do you return to the primary region without data loss?
6. **Testing:** How do you test failover without actually failing a region?
7. **Cost:** Active-active vs active-passive. What's the cost difference?

**Your design should address:**
- Stateless services: how are they deployed multi-region?
- Stateful services: how is state replicated?
- Databases: multi-region replication strategy
- Caches: warm standby or cold start?
- Queues: what happens to in-flight messages?
- Third-party dependencies: are they region-aware?

---

## SRE Concept Quick-Checks

### SLOs
1. What's the difference between SLI, SLO, and SLA?
2. How do you set an SLO for a service with no historical data?
3. What's an error budget and how does it inform development velocity?

### Resilience Patterns
1. Explain the circuit breaker pattern. What are the three states?
2. What's the difference between retry with backoff and retry with jitter? Why does jitter matter?
3. What's a bulkhead and when would you use one?

### Incident Management
1. What's the difference between MTTR and MTTD? Which is more important to reduce?
2. Describe a blameless post-mortem. Why "blameless"?
3. What's the difference between a hotfix and a rollback? When do you choose each?
