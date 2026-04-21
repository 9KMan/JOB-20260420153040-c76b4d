# Scaling Checklist

## Horizontal vs. Vertical Scaling

### When to Scale Horizontally (add more machines)

- Stateless services (no local memory state)
- Session data stored in Redis/DB
- Workers that process independent jobs
- API servers behind load balancer

### When to Scale Vertically (bigger machines)

- Database (moving to larger RDS instance)
- Single-threaded JS event loop (more CPU cores help)
- Memory-intensive workloads (image processing, etc.)

---

## Pre-Scaling Checklist

### Application Layer

- [ ] Application is stateless (no local cache of user data)
- [ ] Session data moved to Redis
- [ ] Static assets served from CDN (not app servers)
- [ ] API responses include cache headers
- [ ] Endpoints are paginated (no unbounded responses)

### Database Layer

- [ ] Connection pooling configured (PgBouncer or RDS Proxy)
- [ ] Slow queries identified and optimized (indexes added)
- [ ] Read replicas for read-heavy workloads
- [ ] Connection pool size appropriate for instance size
- [ ] Long-running queries have timeouts

### Queue/Worker Layer

- [ ] Workers are stateless and horizontally scalable
- [ ] Queue depth is monitored
- [ ] DLQ configured and alerting on size > 0
- [ ] Job durations have p95/p99 tracked
- [ ] Workers auto-scale based on queue depth

### Infrastructure

- [ ] Load balancer health checks configured
- [ ] Auto-scaling policies defined (CPU > 70%, memory > 80%)
- [ ] Multi-AZ deployment for critical services
- [ ] CDN configured for static content
- [ ] Database in VPC with appropriate security groups

---

## Scaling Metrics

### Traffic-Based Scaling

| Metric | Threshold | Action |
|--------|-----------|--------|
| CPU | > 70% for 5 min | Scale up |
| Memory | > 80% for 5 min | Scale up |
| Request count | > 10k/min | Scale up |
| Latency p99 | > 2s | Investigate |

### Database Scaling Triggers

| Metric | Threshold | Action |
|--------|-----------|--------|
| Connection pool | > 70% utilized | Tune pool or scale |
| Slow queries | > 100/min | Add indexes, optimize |
| Disk I/O | > 80% | Move to better storage |
| Replication lag | > 1s | Check replica health |

---

## Cost Optimization

### Right-Sizing

- [ ] Monitor actual resource usage (not just "default" sizes)
- [ ] Use spot instances for non-critical workers
- [ ] Consider reserved instances for baseline capacity
- [ ] Delete unused resources (old instances, volumes, IPs)

### Scaling Efficiency

- [ ] Scale down during off-peak (automated schedule)
- [ ] Use serverless for sporadic workloads
- [ ] Batch processing for non-real-time work
- [ ] Cache aggressively (Redis, CDN, HTTP cache)

---

## Emergency Procedures

### Scaling Emergency

1. **Check current metrics** — What's the bottleneck?
2. **Scale up immediately** — Don't wait for auto-scaling
3. **Identify root cause** — Is this expected traffic or an issue?
4. **Scale down after** — Don't overpay

### Graceful Degradation

When scaling limits are reached:

- [ ] Rate limiting returns 503 Service Unavailable
- [ ] Non-critical features can be disabled
- [ ] Queue workers can be paused
- [ ] Traffic can be redirected to static cached pages

---

## Load Testing

### Tools

- **k6** — Best for API load testing
- **Locust** — Python-based, distributed
- **Artillery** — Node.js, simple config

### What to Test

1. **Baseline** — Normal expected traffic
2. **Peak** — 2-3x normal traffic
3. **Spike** — Sudden 10x traffic increase
4. **Sustained** — Hours at high load

### Key Metrics to Capture

- Request latency (p50, p95, p99)
- Error rate (4xx, 5xx)
- Throughput (requests/sec)
- Resource utilization (CPU, memory, connections)
- Queue depth over time
