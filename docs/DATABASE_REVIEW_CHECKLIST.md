# Database Review Checklist

## Schema Design

### Fundamentals
- [ ] Primary keys on all tables (use UUIDs or bigints, not strings)
- [ ] Foreign keys with indexes (unless deliberately denormalized)
- [ ] No tables without indexes on foreign keys used in WHERE/JOIN
- [ ] Consistent naming convention (snake_case)
- [ ] Timestamps on all tables (`created_at`, `updated_at`)
- [ ] Soft deletes where needed (`deleted_at`)

### Indexing Strategy
- [ ] Indexes on columns used in WHERE clauses
- [ ] Composite indexes for multi-column filters (order matters!)
- [ ] Partial indexes for filtered queries
- [ ] No unused indexes (they slow down writes)
- [ ] No indexes on low-cardinality columns (booleans)

### Data Types
- [ ] Use appropriate integer sizes (bigint for IDs, int for counts)
- [ ] Use JSON/JSONB appropriately (not for structured data)
- [ ] Use ARRAY type when appropriate
- [ ] Timestamps with timezone (TIMESTAMPTZ)
- [ ] VARCHAR with explicit length limits

---

## Query Analysis

### Slow Query Identification

```sql
-- Find slow queries in logs
SELECT query, calls, mean_time, total_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 20;

-- Find missing indexes
SELECT
  relname,
  seq_scan,
  idx_scan,
  seq_scan::float / GREATEST(idx_scan, 1) AS seq_scan_ratio
FROM pg_stat_user_tables
WHERE seq_scan::float / GREATEST(idx_scan, 1) > 100
ORDER BY seq_scan_ratio DESC;
```

### Common Issues

**N+1 Queries:**
```sql
-- BAD: N+1 pattern
SELECT * FROM orders;
-- Then for each order:
SELECT * FROM customers WHERE id = order.customer_id;

-- GOOD: Single JOIN
SELECT o.*, c.* FROM orders o
JOIN customers c ON c.id = o.customer_id;
```

**Missing Index:**
```sql
-- Slow: Sequential scan on 1M rows
SELECT * FROM events WHERE user_id = 12345;

-- Fast: Index seek
CREATE INDEX idx_events_user_id ON events(user_id);
```

---

## Connection Management

### Pool Sizing

```
Pool size = (number of CPU cores * 2) + effective_spindle_count

For Supabase:
- Free tier: 60 max connections
- Pro tier: 100-500 max connections
- Use PgBouncer in transaction mode for higher concurrency
```

### Connection Monitoring

```sql
-- Current connections
SELECT count(*) FROM pg_stat_activity;

-- Idle connections
SELECT count(*) FROM pg_stat_activity
WHERE state = 'idle';

-- Long-running queries
SELECT pid, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state != 'idle'
AND now() - query_start > interval '1 minute';
```

---

## Migrations

### Safety Rules

1. **Never** drop columns in the same migration as adding them
2. **Always** add nullable columns first, backfill, then add constraints
3. **Always** have a rollback path
4. **Never** rename columns directly — add new, migrate, drop old
5. **Never** change column types directly — add new column, backfill, switch, drop old

### Migration Order

```sql
-- Step 1: Add new column (nullable, no constraints)
ALTER TABLE users ADD COLUMN display_name VARCHAR(100);

-- Step 2: Backfill existing rows
UPDATE users SET display_name = email WHERE display_name IS NULL;

-- Step 3: Add NOT NULL constraint (once all rows are backfilled)
ALTER TABLE users ALTER COLUMN display_name SET NOT NULL;

-- Step 4: Add index
CREATE INDEX idx_users_display_name ON users(display_name);
```

---

## Data Consistency

### Transaction Boundaries

- Keep transactions short (ms, not seconds)
- Avoid user interaction inside transactions
- Use SELECT FOR UPDATE for row-level locking when needed
- Consider advisory locks for application-level locking

### Replication & Backups

- [ ] Point-in-time recovery enabled
- [ ] Backup retention policy defined (30 days minimum)
- [ ] Read replicas for read-heavy workloads
- [ ] Failover configured for HA requirements

---

## Security

- [ ] No credentials in schema comments
- [ ] Row-level security enabled (Supabase RLS)
- [ ] Least-privilege access policies
- [ ] No direct production access from local machines
- [ ] Audit logging on sensitive tables
