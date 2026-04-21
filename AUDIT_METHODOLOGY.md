# Audit Methodology

## My Approach to Architecture Audits

### Guiding Principles

1. **Honest, critical feedback** — I tell you what's actually wrong, not what you want to hear
2. **Trade-off analysis** — Every recommendation comes with pros/cons and context
3. **Actionable output** — You leave with a prioritized list, not academic observations
4. **Evidence-based** — I show you the data (query plans, metrics, logs) that led to conclusions

---

## The Audit Process

### Phase 1: Discovery (async)

Before our first call, I review:
- Any provided documentation
- GitHub repo structure and commit history
- Existing architecture diagrams
- Known pain points from your team

**Deliverable:** List of clarifying questions

### Phase 2: Deep Dive (2–4 hours of working sessions)

I spend focused time in:
- Codebase traversal (not every file, but representative paths)
- Database schema analysis
- Queue/worker code review
- Infrastructure configuration review
- Log and metrics analysis (if available)

**Deliverable:** Detailed notes with screenshots/evidence

### Phase 3: Synthesis (1–2 hours)

I identify:
- Root causes (not just symptoms)
- Quick wins vs. fundamental issues
- Risks that are "acceptable" vs. "unacceptable"
- Opportunities for simplification

**Deliverable:** Draft findings shared for validation

### Phase 4: Reporting (1–2 hours)

I produce:
- Executive summary (1 page)
- Detailed findings (per section)
- Prioritized recommendations
- Estimated effort for each fix

**Deliverable:** Final written report + 30-min walkthrough call

---

## What I Look For

### Code Quality Signals

```
✅ GOOD indicators:
- TypeScript strict mode enabled
- Unit test coverage > 70%
- Consistent error handling
- Structured logging
- CI/CD with automated tests

❌ BAD indicators:
- Any `any` types in TypeScript
- No tests or < 30% coverage
- console.log for debugging
- Global mutable state
- No input validation
```

### Database Health Signals

```
✅ GOOD indicators:
- All slow queries have indexes
- Connection pooling configured
- Schema migrations are backward-compatible
- Point-in-time recovery enabled

❌ BAD indicators:
- N+1 query patterns in ORM
- Missing foreign key indexes
- No connection pool (or pool size = 1)
- Schema changes without migrations
```

### Queue/Worker Health Signals

```
✅ GOOD indicators:
- Jobs are idempotent
- DLQ configured with alerting
- Visibility timeout > max job duration
- Metrics on job success rate

❌ BAD indicators:
- Jobs are not idempotent
- No DLQ (messages lost on failure)
- Visibility timeout too short
- No monitoring on queue depth
```

---

## Scope Negotiation

### In Scope (included in base audit)
- Backend API layer
- Database design and queries
- Queue and worker architecture
- AWS EC2 configuration
- Basic security review

### Out of Scope (available as add-on)
- Frontend code review
- Mobile app review
- Third-party vendor audits
- Penetration testing
- Implementation work

### What I Won't Do
- Tell you to rewrite everything from scratch (unless truly necessary)
- Recommend solutions that don't fit your team size/complexity
- Promise impossible timelines

---

## Engagement Terms

### Initial Audit
- **Duration:** 5–10 hours
- **Rate:** $60–90/hr (depends on complexity)
- **Deliverable:** Written audit report + 30-min debrief
- **Format:** Remote (async + video calls)

### Potential Follow-On
- Implementation guidance (advisory, not hands-on keyboard)
- Architecture decision support (Slack/email)
- Code review sessions
- Contract-to-hire for longer engagement

---

## Why This Matters

I've seen too many teams:
- Scale to thousands of users before discovering N+1 query problems
- Lose data because queues have no DLQ
- Crash under load because connection pools weren't sized correctly
- Waste months on features while the foundation rots

An audit catches these early — before they become outages, before they lose data, before they sink the product.

---

*Ready to start? Let's schedule a discovery call to map out your system and agree on focus areas.*
