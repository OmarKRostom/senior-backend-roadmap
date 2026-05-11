# Week 4 Exercises: Product-Minded Architecture & Synthesis

## Exercise 1: Competing Proposals (Day 1-2)

Pick a real feature request or technical initiative. Write two proposals:

```markdown
# Feature: [Name]

## Business Context
[What does the product team want? Why now?]

## Proposal A: [Name — e.g., "Event-Driven Approach"]

### Architecture
[Diagram + description]

### Pros
- ...

### Cons
- ...

### Timeline
[Rough estimate]

### Operational Cost
[Infrastructure, maintenance burden, on-call impact]

### Business Trade-offs
[What product compromises does this require?]
[What does this enable that Proposal B doesn't?]

---

## Proposal B: [Name — e.g., "Synchronous with Cache"]

### Architecture
[Diagram + description]

### Pros
- ...

### Cons
- ...

### Timeline
[Rough estimate]

### Operational Cost
[Infrastructure, maintenance burden, on-call impact]

### Business Trade-offs
[What product compromises does this require?]
[What does this enable that Proposal A doesn't?]

---

## Recommendation
[Which do you recommend and why?]
[Frame in terms of: speed to market, operational cost, extensibility, risk]
[Be explicit about what you're optimizing for and what you're sacrificing]
```

---

## Exercise 2: Architectural Retrospective (Day 3)

Pick a past decision that didn't age well:

```markdown
# Architectural Retrospective: [Decision Name]

## The Original Decision
- **When:** [Date]
- **Context:** [What was happening? What constraints existed?]
- **Decision:** [What was decided]
- **Reasoning:** [Why it seemed right at the time]

## What Actually Happened
- [Outcome 1 — what went well]
- [Outcome 2 — what went poorly]
- [Outcome 3 — unexpected consequences]

## What We Know Now
- [Information we didn't have then]
- [Assumptions that turned out to be wrong]
- [Scale/requirements that changed]

## What I'd Do Differently
- [Specific alternative with reasoning]
- [What signals should have triggered a re-evaluation earlier?]

## Lessons for Future Decisions
1. [General principle extracted from this experience]
2. [Specific checklist item to add to design reviews]
```

---

## Exercise 3: Teaching Document (Day 4)

Explain a complex system to a junior engineer. Write it as a document:

Rules:
- No jargon without definition
- Use analogies from everyday life
- Include "why" for every "what"
- Add diagrams
- Include common mistakes and how to avoid them
- End with exercises they can try

Template:
```markdown
# Understanding [System Name]: A Guide

## What Is It? (The Analogy)
[Explain the core concept using a real-world analogy]

## Why Do We Need It?
[The problem it solves, with a concrete example from your system]

## How It Works (The Simple Version)
[High-level flow, maybe 3-5 steps]

## How It Works (The Real Version)
[Add the complexity: edge cases, failure handling, performance]

## Common Mistakes
1. [Mistake] → [What to do instead]
2. ...

## How to Debug It
[Step-by-step guide for common issues]

## Try It Yourself
1. [Exercise 1 — easy]
2. [Exercise 2 — medium]
3. [Exercise 3 — hard]
```

---

## Exercise 4: Capstone — Full Platform Design (Day 5-6)

### Design a Food Delivery Platform from Scratch

**Time budget: 2 hours**

You must cover ALL of these subsystems:
1. **Customer app backend** — browsing, search, cart, checkout
2. **Order management** — state machine, assignment, tracking
3. **Driver/courier system** — matching, routing, location tracking
4. **Vendor/restaurant system** — menu management, order acceptance, prep time
5. **Payment system** — processing, refunds, vendor payouts
6. **Notification system** — multi-channel, real-time
7. **Search & discovery** — ranking, personalization, filters
8. **Pricing & promotions** — dynamic pricing, vouchers, surge
9. **Analytics & reporting** — real-time dashboards, business metrics

**For each subsystem, cover:**
- Key components and their responsibilities
- Data stores and why you chose them
- Communication patterns (sync/async)
- Scalability strategy
- Key failure modes

**Cross-cutting concerns:**
- Authentication & authorization
- Rate limiting
- Observability
- Data consistency across services
- Multi-region strategy
- CI/CD and deployment

**Format:**
- Start with a high-level architecture diagram showing all subsystems
- Then go subsystem by subsystem
- End with: "If I had to build this with a team of 8, here's the order I'd build things and why"

---

## Exercise 5: Month Retrospective (Day 7)

```markdown
# 30-Day Growth Retrospective

## Self-Assessment Delta
[Compare your Week 1 ratings to now. Where did you improve most?]

## Top 3 Things I Learned
1. [Insight that changed how I think]
2. [Skill I can now apply at work]
3. [Concept I finally deeply understand]

## Top 3 Remaining Gaps
1. [Still weak here — plan to address]
2. [Need more practice here]
3. [Haven't touched this yet]

## What I Built/Wrote
- [List all deliverables]

## What I'll Do Differently Next Month
- [Behavioral change]
- [Study approach change]
- [Practice format change]

## 90-Day Continuation Plan
### Month 2: [Theme]
- Focus areas: ...
- Key deliverables: ...

### Month 3: [Theme]
- Focus areas: ...
- Key deliverables: ...
```
