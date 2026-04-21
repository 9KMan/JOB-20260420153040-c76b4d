# Architecture Assessment Framework

## Purpose

This document outlines my structured approach to conducting architecture audits and production-readiness reviews for Node.js/TypeScript systems. Use this as a guide for what to expect during an engagement.

---

## 1. Initial Discovery (1–2 hours)

### 1.1 Architecture Overview

**Questions to answer:**
- What is the system supposed to do end-to-end?
- What are the core business workflows?
- What external systems does it integrate with?
- What is the current deployment topology?

**Red flags to identify:**
- Monolithic services that should be decomposed
- Tight coupling between components
- Missing abstraction layers
- Unclear data ownership

### 1.2 Tech Stack Assessment

| Component | Evaluation Criteria |
|-----------|---------------------|
| Node.js/TypeScript | TS strictness, typing coverage, dependency age |
| Supabase/PostgreSQL | Schema design, indexing strategy, connection pooling |
| AWS EC2 | Instance types, auto-scaling configuration, multi-AZ |
| Queue/Workers | Message ordering guarantees, DLQ strategy, retry backoff |
| Playwright | Browser instance management, resource cleanup |

### 1.3 Documentation Review

**Check for:**
- README with setup instructions
- Architecture decision records (ADRs)
- API documentation
- Runbook / operational procedures
- Incident response plans

---

## 2. Backend Architecture Review (2–3 hours)

### 2.1 API Design

**Evaluate:**
- RESTful compliance vs. pragmatic design
- Input validation (schema validation, type checking)
- Error handling consistency
- Rate limiting and throttling
- Authentication/authorization patterns

**Common issues found:**
- No request validation (raw SQL injection vectors)
- Over-exposed internal errors to clients
- Missing pagination on list endpoints
- N+1 query patterns
- No circuit breakers for external calls

### 2.2 Database Design (PostgreSQL/Supabase)

**Schema review:**
- Primary/foreign key strategy
- Index coverage for common queries
- NULL handling and default values
- Migration strategy (migration safety)
- Soft deletes vs. hard deletes

**Query analysis:**
- EXPLAIN ANALYZE for slow queries
- Connection pool sizing (Supabase: default 10 connections)
- Connection pooling strategy (PgBouncer, RDS Proxy)
- Batch operations vs. row-by-row processing

**Data consistency:**
- Transaction scope (are they too wide or too narrow?)
- Row-level locking vs. advisory locks
- Read-after-write consistency patterns

### 2.3 Error Handling & Resilience

**Patterns to evaluate:**
```
GOOD patterns:
- Retry with exponential backoff + jitter
- Dead letter queues for failed messages
- Graceful degradation (circuit breakers)
- Structured logging with correlation IDs

BAD patterns:
- Swallowed errors (catch {} that does nothing)
- Retry storms (no backoff)
- No DLQ → messages lost forever
- Unstructured logs (console.log debugging)
```

---

## 3. Queue & Worker Architecture (1–2 hours)

### 3.1 Queue Design

**Evaluate:**
- Message format (JSON schema, versioning)
- Queue topology (fan-out, priority queues, scheduled messages)
- Delivery guarantees (at-least-once vs. exactly-once)
- Visibility timeout tuning

### 3.2 Worker Patterns

**Common issues:**
- Workers doing too much (god workers)
- No idempotency (message replay = double processing)
- Memory leaks (event listeners not cleaned up)
- Zombie jobs (stuck in-flight)

**Checklist:**
- [ ] Jobs have unique IDs for deduplication
- [ ] Workers are stateless
- [ ] Jobs are broken into reasonable chunk sizes
- [ ] DLQ receives failed jobs after max retries
- [ ] Metrics on job duration, failure rate, queue depth

### 3.3 Playwright Integration Points

**Special considerations:**
- Browser instance lifecycle management
- Resource cleanup after each test/scrape
- Proxy rotation for scraping workloads
- Headless vs. headed mode trade-offs
- Stale element handling in dynamic SPAs

---

## 4. Infrastructure & Operations (1–2 hours)

### 4.1 AWS EC2 Assessment

**Key questions:**
- Instance sizing (over/under provisioned)
- Auto-scaling triggers and cooldown periods
- Multi-AZ deployment for stateless services
- EBS volume types (gp3 vs. gp2, io1/io2 for DB)
- Security groups (principle of least privilege)

### 4.2 Observability

**Must-have logs:**
- Structured JSON logs (not console.log)
- Request ID propagation across services
- Log levels: ERROR, WARN, INFO, DEBUG
- Sensitive data redaction

**Must-have metrics:**
- Request latency (p50, p95, p99)
- Error rate by endpoint
- Queue depth over time
- Worker job duration
- Database connection pool utilization

**Must-have traces:**
- Distributed tracing for async workflows
- Correlation IDs across queue messages
- Span context propagation

### 4.3 Deployment & CI/CD

**Evaluate:**
- Deployment strategy (blue-green, rolling, canary)
- Database migrations in CI (backward compatibility)
- Rollback procedures
- Feature flags for gradual rollouts
- Environment parity (dev vs staging vs prod)

---

## 5. Production-Readiness Gap Analysis

### 5.1 Risk Matrix

| Risk | Likelihood | Impact | Priority |
|------|------------|--------|----------|
| Data loss on queue failure | High/Medium | Critical | P0 |
| Memory leaks in workers | Medium | High | P1 |
| Connection pool exhaustion | High | High | P1 |
| Unbounded queue growth | Medium | High | P1 |
| Single point of failure | High | Critical | P0 |

### 5.2 Scaling Bottlenecks

**Typical bottlenecks:**
1. Database connections (Supabase: 10-100 connection limit)
2. Single-threaded JS event loop (CPU-bound work)
3. Synchronous external API calls
4. Large payload processing (images, videos)
5. Unsharded PostgreSQL writes

### 5.3 Security Gaps

- No rate limiting → DDoS vector
- SQL injection (parameterized queries used?)
- Credential storage (env vars vs. secrets manager)
- CORS misconfiguration
- Missing security headers

---

## 6. Trade-off Analysis Framework

### Example: Supabase vs. Raw PostgreSQL

**Supabase advantages:**
- Built-in auth, real-time subscriptions
- Auto-generated APIs
- Managed infrastructure
- Lower operational burden

**Supabase disadvantages:**
- Less control over database tuning
- Connection limits on free tier
- Vendor lock-in for real-time features
- Latency for non-supported regions

**Recommendation framework:**
1. Early-stage / MVPs: Supabase is fine
2. High-scale (>100k DAU): Evaluate raw PostgreSQL
3. Complex business logic: Lean toward raw PostgreSQL

### Example: Bull vs. SQS

**Bull advantages:**
- Redis-based (already in stack)
- Rich job management UI
- Delayed jobs, priorities, repeatable jobs
- Automatic retries with backoff

**Bull disadvantages:**
- Redis = single point of failure (needs cluster)
- Not great for cross-region
- Scales to ~10k jobs/sec on good hardware

**SQS advantages:**
- Fully managed, infinite scale
- Cross-region replication
- Native AWS integration
- Pay-per-use pricing

**SQS disadvantages:**
- No native delayed jobs (need to use DelaySeconds)
- Polling overhead
- Limited message visibility controls

---

## 7. Deliverable Structure

A typical audit report includes:

1. **Executive Summary** (1 page)
   - Top 3 risks
   - Quick wins
   - Recommended next steps

2. **Technical Findings** (detailed)
   - Finding description
   - Current state
   - Risk/implications
   - Recommended action
   - Effort estimate

3. **Architecture Diagram** (current state)
   - Component map
   - Data flow
   - Failure points highlighted

4. **Prioritized Roadmap**
   - Phase 1: Quick wins (1–2 weeks)
   - Phase 2: Medium effort (1–2 months)
   - Phase 3: Long-term improvements

---

## 8. Estimated Timeline

| Phase | Hours | Deliverable |
|-------|-------|-------------|
| Discovery & Documentation Review | 1–2 | Questions answered, repo access granted |
| Backend & API Review | 2–3 | Finding list with severity |
| Database & Query Analysis | 1–2 | Slow query report, schema issues |
| Queue/Worker Assessment | 1–2 | Architecture gaps, reliability risks |
| Infrastructure & Ops Review | 1 | Observability gaps, scaling bottlenecks |
| Report Writing & Presentation | 1–2 | Final report, executive summary |
| **Total** | **5–10** | **Complete audit package** |

---

*This framework is based on real-world experience auditing systems from early-stage MVPs to systems processing millions of requests per day.*
