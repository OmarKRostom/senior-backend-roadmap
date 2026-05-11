# Week 2 Exercises: System Design Mastery

## Timed Design Sessions

Rules for each session:
- Set a 45-minute timer. Stop when it rings.
- First 5 min: clarify requirements (write down your questions and assumptions)
- Next 10 min: high-level design
- Next 20 min: deep dive into 2-3 critical components
- Last 10 min: scalability, failure modes, trade-offs
- Write everything down. Bullet points and ASCII diagrams are fine.

---

## Design 1: Notification System (Day 1)

**Prompt:** Design a notification system for a food delivery app.

**Scope hints (only look after you've asked your own questions):**
- Channels: push notifications, SMS, email, in-app
- Types: order updates, promotions, driver updates, system alerts
- Scale: 50M users, 5M daily orders, each order generates ~8 notifications
- Requirements: delivery guarantees vary by type (order updates = must deliver, promos = best effort)
- Personalization: user preferences, quiet hours, frequency caps

**What I'll evaluate:**
- Did you separate the notification routing from delivery?
- Did you handle idempotency (user shouldn't get duplicate "order confirmed")?
- Did you think about template management and localization?
- Did you consider priority queues (order update > promo)?
- What happens when the push notification provider is down?

---

## Design 2: Real-Time Order Tracking (Day 2)

**Prompt:** Design a real-time order tracking system showing driver location and order status.

**Scope hints:**
- Users: customer, driver, restaurant, ops team — each sees different data
- Driver location updates every 3-5 seconds
- Must show ETA that updates in real-time
- 200K concurrent active deliveries at peak
- Must work on slow mobile connections

**What I'll evaluate:**
- WebSocket vs SSE vs polling — did you pick based on constraints?
- How do you handle 200K concurrent connections?
- What's your strategy for ETA calculation? Is it a separate service?
- How do you handle driver going through a tunnel (stale location)?
- Did you think about the read vs write ratio for location data?

---

## Design 3: Dynamic Pricing Engine (Day 3)

**Prompt:** Design a dynamic pricing/surge engine for a food delivery platform.

**Scope hints:**
- Factors: demand, supply (drivers), weather, time of day, area, vendor load
- Must react within 30 seconds of demand change
- Must be explainable (customer sees "busy area surcharge: $2")
- Must be configurable by ops team (cap surge at 2x, exclude certain areas)
- Must handle price consistency within an order session

**What I'll evaluate:**
- How do you collect demand signals in real-time?
- Stream processing vs batch — which and why?
- How do you prevent price flickering (user sees $5, clicks, now it's $7)?
- How do you A/B test pricing strategies?
- Did you think about fairness and regulatory constraints?

---

## Design 4: Vendor Onboarding & Menu Management (Day 4)

**Prompt:** Design a platform for vendor onboarding and menu management.

**Scope hints:**
- 100K vendors, each with 50-500 menu items
- Menu changes must reflect in-app within 2 minutes
- Support for complex menus (variants, modifiers, combos, availability windows)
- Multi-language support
- Integration with POS systems (real-time stock sync)
- Vendor self-service portal

**What I'll evaluate:**
- How do you model a menu that supports all the complexity?
- How do you handle the POS integration (different protocols, reliability)?
- What's your strategy for menu search and discovery?
- How do you handle conflicting updates (vendor edits on portal while POS sync runs)?
- Did you separate the write model from the read model (CQRS)?

---

## RFC Template (Day 6-7)

Use this for a real improvement you'd propose at work:

```markdown
# RFC: [Title]

**Author:** [You]
**Status:** Draft
**Created:** [Date]
**Last Updated:** [Date]

## Context
[What's the current situation? Why does this matter now?]

## Problem Statement
[What specific problem are we solving? Include data if possible.]
[Who is affected? What's the business impact?]

## Goals
- [Measurable goal 1]
- [Measurable goal 2]

## Non-Goals
- [Explicitly what we're NOT doing]

## Proposed Solution

### Architecture Overview
[Diagram + description]

### Key Design Decisions
1. **[Decision]**: [Option chosen] over [alternatives] because [reasoning]
2. ...

### Data Model
[Schema changes, new tables, migration strategy]

### API Changes
[New/modified endpoints, backwards compatibility]

### Dependencies
[New services, libraries, infrastructure]

## Alternatives Considered

### Alternative 1: [Name]
- Pros: ...
- Cons: ...
- Why rejected: ...

### Alternative 2: [Name]
- Pros: ...
- Cons: ...
- Why rejected: ...

## Rollout Plan
1. [Phase 1]: [scope, timeline, success criteria]
2. [Phase 2]: ...
3. [Rollback plan]

## Observability
- Metrics to track: ...
- Alerts to add: ...
- Dashboard changes: ...

## Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|

## Open Questions
- [ ] [Question 1]
- [ ] [Question 2]

## Timeline
| Milestone | Date | Owner |
|-----------|------|-------|
```

---

## Design Review Rubric

After each design, grade yourself:

| Criteria | 1 (Weak) | 3 (Solid) | 5 (Excellent) |
|----------|----------|-----------|---------------|
| Requirements | Jumped to solution | Asked some questions | Methodically gathered constraints |
| High-level design | Missing key components | All components present | Clean, well-reasoned structure |
| Deep dive | Surface-level | Good detail on 1-2 areas | Deep on the hardest parts |
| Scalability | Not addressed | Mentioned bottlenecks | Concrete numbers and solutions |
| Trade-offs | None stated | Some identified | Explicitly chosen with reasoning |
| Data model | Vague | Reasonable schema | Optimized for access patterns |
| Failure handling | Not addressed | Basic retry/fallback | Comprehensive resilience |
| Communication | Rambling | Clear explanation | Would convince a skip-level |
