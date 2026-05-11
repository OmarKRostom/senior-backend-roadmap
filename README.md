# Senior Backend Engineer Growth Roadmap
## 30-Day Intensive Plan — May 2026

### Philosophy
This isn't a reading list. Every week ends with something you **built, wrote, or decided**.
The goal: sharpen your ability to make high-quality architectural decisions under real constraints, communicate them clearly, and ship systems that survive production.

---

## Self-Assessment (Do This First)

Rate yourself 1-5 on each. Be honest — this calibrates the entire plan.

### Distributed Systems Fundamentals
- [ ] Consensus protocols (Raft, Paxos) — can you explain trade-offs without Wikipedia?
- [ ] Distributed transactions (2PC, Saga, outbox pattern) — have you built one?
- [ ] Consistency models (linearizability, eventual, causal) — can you pick the right one for a feature?
- [ ] Failure modes (partial failures, split brain, cascading) — can you design for them upfront?
- [ ] Clock synchronization & ordering (vector clocks, Lamport timestamps, HLC)

### System Design & Architecture
- [ ] Can you design a system end-to-end in 45 minutes with clear trade-offs?
- [ ] API design (REST, gRPC, GraphQL) — do you choose based on constraints, not preference?
- [ ] Data modeling for scale — do you think about access patterns first?
- [ ] Caching strategies (write-through, write-behind, cache-aside) — do you know when each fails?
- [ ] Event-driven architecture — can you explain exactly-once delivery challenges?

### Production Engineering
- [ ] Observability (metrics, logs, traces) — can you debug a latency spike in production?
- [ ] Load balancing, rate limiting, circuit breaking — have you configured these?
- [ ] Database internals (indexing strategies, query plans, replication lag)
- [ ] Capacity planning — can you estimate infra needs from product requirements?
- [ ] Incident management — can you lead a post-mortem and extract systemic fixes?

### Product & Leadership
- [ ] Translating business requirements into technical architecture
- [ ] Writing RFCs/design docs that non-engineers can follow
- [ ] Making "good enough" decisions under incomplete information
- [ ] Identifying when to build vs buy vs adopt
- [ ] Mentoring junior engineers on design thinking

---

## Week 1 (May 1-7): Distributed Systems Deep Dive

### Theme: "What breaks and why"

**Study (2 hrs/day):**
- Read: "Designing Data-Intensive Applications" Ch. 5-9 (Replication, Partitioning, Transactions, Consistency)
- Paper: "Time, Clocks, and the Ordering of Events" — Lamport (1978)
- Paper: "In Search of an Understandable Consensus Protocol" — Raft (Ongaro & Ousterhout)

**Daily Practice (1 hr/day):**
- Day 1-2: Map out every distributed system at Talabat. Draw the dependency graph. Identify single points of failure.
- Day 3-4: Pick one critical path (e.g., order placement). Trace what happens if each component fails. Document failure modes.
- Day 5: Write a failure mode analysis document for that critical path. Include blast radius and mitigation for each failure.
- Day 6-7: Design exercise — "Design a distributed rate limiter for a multi-region food delivery platform"

**Assessment — Deliverable:**
> Write a 2-page architectural analysis: "Top 3 Distributed Systems Risks in [your domain] and How to Mitigate Them"
> I will review it and challenge your assumptions.

---

## Week 2 (May 8-14): System Design Mastery

### Theme: "Decisions, not diagrams"

**Study (2 hrs/day):**
- Read: "A Philosophy of Software Design" — John Ousterhout (full book, it's short)
- Read: "Building Microservices" Ch. 4-6 (Integration, Splitting, Deployment)
- Blog: "How to do a system design interview" — by various staff engineers (compare approaches)

**Daily Practice (1 hr/day):**
- Day 1: Design "Notification system for a food delivery app" (push, SMS, email, in-app) — 45 min timed
- Day 2: Design "Real-time order tracking system" — 45 min timed
- Day 3: Design "Dynamic pricing engine" — 45 min timed
- Day 4: Design "Vendor onboarding & menu management platform" — 45 min timed
- Day 5: Pick your weakest design from Days 1-4. Redo it with improvements.
- Day 6-7: Write an RFC for a real improvement you'd make at work. Full format: context, goals, non-goals, proposed solution, alternatives considered, rollout plan.

**Assessment — Deliverable:**
> Complete 2 mock system design interviews with me. I'll play interviewer, give you a problem, and grade your approach on:
> - Requirements gathering (did you ask the right questions?)
> - High-level design clarity
> - Deep dive quality (did you go deep where it matters?)
> - Trade-off articulation
> - Scalability and failure handling

---

## Week 3 (May 15-21): Production Engineering & Resilience

### Theme: "Systems that survive contact with reality"

**Study (2 hrs/day):**
- Read: "Site Reliability Engineering" — Google (Ch. 1-4, 10-12, 17-18)
- Read: "Release It!" — Michael Nygard (Ch. on Stability Patterns)
- Paper: "The Tail at Scale" — Dean & Barroso (Google)

**Daily Practice (1 hr/day):**
- Day 1-2: Audit observability of a service you own. Can you answer: What's the p99 latency? What's the error rate by endpoint? Where are the slow queries?
- Day 3: Design a chaos engineering experiment for a critical service. What would you break? What do you expect to happen? What would you learn?
- Day 4: Write a capacity planning document. Given 2x traffic growth, what breaks first? What's the cost to handle it?
- Day 5: Create an incident response playbook for your most critical service.
- Day 6-7: Design exercise — "Design a multi-region failover strategy for a food delivery platform"

**Assessment — Deliverable:**
> Production readiness review: Take a service and write a complete production readiness checklist.
> Include: SLOs, alerting, runbooks, capacity limits, failure modes, dependencies, rollback procedures.
> I will challenge each item.

---

## Week 4 (May 22-28): Product-Minded Architecture & Synthesis

### Theme: "The right system for the right problem"

**Study (2 hrs/day):**
- Read: "Team Topologies" — Skelton & Pais (understand how org structure shapes architecture)
- Read: "Accelerate" — Forsgren, Humble, Kim (understand what actually drives delivery performance)
- Blog: "Choose Boring Technology" — Dan McKinley
- Blog: "Write code that is easy to delete, not easy to extend" — tef

**Daily Practice (1 hr/day):**
- Day 1-2: Take a product feature request. Write two competing architecture proposals with different trade-offs. Present the business impact of each.
- Day 3: Review a past architectural decision. With hindsight, what would you change? Write a retrospective.
- Day 4: Mentor exercise — explain a complex system to a junior engineer (write it down as if teaching).
- Day 5-6: Capstone design — "Design a complete food delivery platform from scratch." Full system design, 2 hours, covering every major subsystem.
- Day 7: Retrospective on the month. Update your self-assessment. Identify the top 3 areas for continued growth.

**Assessment — Deliverable:**
> Capstone: Full system design document for the food delivery platform.
> I will conduct a 60-minute design review, asking probing questions on every subsystem.

---

## Final Days (May 29-30): Synthesis & Roadmap Forward

- Compile all deliverables into a personal portfolio
- Write a "Lessons Learned" document
- Build a 3-month continuation plan based on gaps identified
- I'll provide a final comprehensive review and next steps

---

## How to Use This With Me (Claude)

For each week, you can:
1. **Ask me to quiz you** on concepts — I'll ask progressively harder questions
2. **Share your designs** — I'll critique them like a staff engineer would
3. **Do mock interviews** — I'll simulate a real system design interview
4. **Review your documents** — I'll challenge assumptions and find gaps
5. **Discuss papers** — I'll help you extract practical insights from academic papers
6. **Debug your thinking** — Share your reasoning, I'll stress-test it

### Commands you can use:
- "Quiz me on [topic]" — adaptive difficulty quiz
- "Mock interview: [problem]" — full system design interview simulation
- "Review my design: [paste]" — detailed architectural review
- "Explain [concept] like I'm implementing it tomorrow" — practical deep dive
- "Challenge my RFC" — adversarial review of your design document
- "What would break if..." — failure mode analysis

---

## Reading List (Prioritized)

### Must-Read (This Month)
1. **Designing Data-Intensive Applications** — Martin Kleppmann (THE book)
2. **A Philosophy of Software Design** — John Ousterhout
3. **Release It!** — Michael Nygard (stability patterns)

### Should-Read (Next 3 Months)
4. **Building Microservices** — Sam Newman
5. **Site Reliability Engineering** — Google
6. **Team Topologies** — Skelton & Pais
7. **Accelerate** — Forsgren, Humble, Kim

### Papers (Read One Per Week)
1. "Time, Clocks, and the Ordering of Events" — Lamport
2. "In Search of an Understandable Consensus Protocol" — Raft
3. "The Tail at Scale" — Dean & Barroso
4. "Dynamo: Amazon's Highly Available Key-Value Store"
5. "MapReduce: Simplified Data Processing on Large Clusters"
6. "The Google File System"
7. "Bigtable: A Distributed Storage System for Structured Data"
8. "Kafka: A Distributed Messaging System for Log Processing"

### Blogs & Articles
- Martin Fowler's architecture guides (martinfowler.com)
- The Morning Paper (blog) — summaries of CS papers
- High Scalability (highscalability.com) — real-world architecture case studies
- Staff Engineer archetypes — Will Larson
