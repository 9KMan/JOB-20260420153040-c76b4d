# Queue & Worker Patterns

## Core Concepts

### Why Queues?

- **Decoupling** — Producers and consumers don't need to be online simultaneously
- **Resilience** — Failed jobs retry automatically; no data loss
- **Scalability** — Workers scale independently from producers
- **Load leveling** — Smooth out traffic spikes

### Queue Architecture

```
[User Action] → [API] → [Queue] → [Worker] → [External Service]
                     ↓
              [Dead Letter Queue]
```

---

## Job Design Principles

### 1. Idempotency

Every job must be safe to execute multiple times:

```typescript
// BAD: Not idempotent
async function sendWelcomeEmail(userId: string) {
  const user = await db.users.find(userId);
  await email.send(user.email, "Welcome!");
}

// GOOD: Idempotent (uses external state check)
async function sendWelcomeEmail(userId: string) {
  const user = await db.users.find(userId);
  const alreadySent = await db.emailLogs.find({
    userId,
    type: 'welcome',
    sentAt: { $exists: true }
  });
  if (alreadySent) return;
  await email.send(user.email, "Welcome!");
  await db.emailLogs.create({ userId, type: 'welcome', sentAt: new Date() });
}
```

### 2. Deduplication

Use unique job IDs to prevent duplicates:

```typescript
// Bull: Use job ID for deduplication
await myQueue.add(
  'process-payment',
  { orderId: 'order_123' },
  { jobId: 'order_123-payment' }  // Same ID = same job, no duplicates
);
```

### 3. Chunking

Break large jobs into smaller pieces:

```typescript
// BAD: Load 1M rows at once
async function importUsers(filePath: string) {
  const users = await csvParser.parse(filePath); // 1M users in memory
  await db.users.createMany(users);
}

// GOOD: Chunk into batches
async function importUsers(filePath: string) {
  const stream = csvParser.parseStream(filePath);
  let batch = [];
  for await (const row of stream) {
    batch.push(row);
    if (batch.length >= 1000) {
      await queue.add('import-batch', batch);
      batch = [];
    }
  }
}
```

---

## Retry Strategy

### Exponential Backoff with Jitter

```typescript
const queue = new Queue('my-queue', redis, {
  defaultJobOptions: {
    attempts: 5,
    backoff: {
      type: 'exponential',
      delay: 1000, // Start at 1 second
    },
    // Add jitter to prevent thundering herd
    removeOnComplete: true,
    removeOnFail: false, // Keep failed jobs for analysis
  },
});

// In worker
worker.on('failed', (job, err) => {
  const jitter = Math.random() * 1000;
  const delay = Math.min(job.attemptsMade * 1000 + jitter, 60000);
  console.log(`Job ${job.id} failed, retrying in ${delay}ms`);
});
```

### Dead Letter Queue (DLQ)

```typescript
// Jobs that fail 5 times go to DLQ
const dlq = new Queue('my-queue-dlq', redis);

const mainQueue = new Queue('my-queue', redis, {
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 1000 },
  },
});

mainQueue.on('failed', async (job) => {
  // Move to DLQ with original job data
  await dlq.add('failed-job', {
    ...job.data,
    failedAt: new Date(),
    error: job.failedReason,
    originalJobId: job.id,
  });
});
```

---

## Worker Patterns

### Stateless Workers

Workers should never maintain in-memory state:

```typescript
// BAD: Stateful worker
let cache = {};
async function processJob(job) {
  cache[job.data.userId] = job.data;
  return cache[job.data.userId];
}

// GOOD: Stateless worker
async function processJob(job) {
  const result = await fetchFromDB(job.data.userId);
  return processResult(result);
}
```

### Graceful Shutdown

```typescript
async function main() {
  const worker = new Worker('my-queue', processor);

  // Handle shutdown signals
  const shutdown = async () => {
    console.log('Shutting down...');
    await worker.close();
    process.exit(0);
  };

  process.on('SIGTERM', shutdown);
  process.on('SIGINT', shutdown);
}

main();
```

### Concurrency Control

```typescript
// Process 10 jobs at a time
const worker = new Worker('my-queue', processor, {
  concurrency: 10,
  limiter: {
    max: 100,
    duration: 1000, // Max 100 jobs per second
  },
});
```

---

## Monitoring

### Key Metrics

| Metric | Alert Threshold | Dashboard |
|--------|------------------|-----------|
| Queue depth | > 1000 jobs | Yes |
| Job success rate | < 95% | Yes |
| Job duration p95 | > 30 seconds | Yes |
| DLQ size | > 0 | Yes |
| Worker count | < 1 | Yes |
| Connection pool usage | > 80% | Yes |

### Health Checks

```typescript
async function healthCheck() {
  const queueStats = await myQueue.getJobCounts();
  const workerStats = await myQueue.workers();

  return {
    healthy: queueStats.failed < 10 && workerStats.length > 0,
    queueDepth: queueStats.waiting + queueStats.active,
    dlqSize: queueStats.failed,
    workerCount: workerStats.length,
  };
}
```

---

## Common Pitfalls

1. **Jobs not idempotent** → Data corruption on retry
2. **No DLQ** → Lost jobs, no visibility
3. **No retry backoff** → Retry storms
4. **Long-running jobs** → Visibility timeout exceeded
5. **No chunking** → Memory exhaustion
6. **Synchronous external calls** → Blocking workers
7. **No monitoring** → No visibility into queue health
8. **Single worker** → Single point of failure
