# API Design Guidelines

## Core Principles

1. **Consistency** — Same patterns everywhere, no surprises
2. **Clarity** — Easy to understand what a request does
3. **Safety** — Defaults are secure, errors are informative
4. **Performance** — Pagination, filtering, caching built in

---

## RESTful Conventions

### URL Structure

```
GET    /resources          # List resources (paginated)
GET    /resources/:id      # Get single resource
POST   /resources          # Create resource
PUT    /resources/:id      # Replace resource
PATCH  /resources/:id      # Partial update
DELETE /resources/:id       # Delete resource
```

### Query Parameters

| Param | Use |
|-------|-----|
| `page` | Pagination cursor |
| `limit` | Page size (max 100) |
| `sort` | Field to sort by (e.g., `-created_at`) |
| `filter[field]` | Filter by field value |
| `include` | Related resources to include |

### Response Format

```typescript
// Success
{
  "data": Resource | Resource[],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "details": [{ "field": "email", "message": "Invalid format" }]
  }
}
```

---

## Input Validation

**Never trust user input.** Every endpoint must validate:

1. **Type** — Is this a string? number? boolean?
2. **Format** — Email format, ISO date, UUID
3. **Range** — Min/max length, min/max value
4. **Enum** — Is this an allowed value?
5. **Required** — Is this field present?

**Use schema validation libraries:**
- Zod (recommended)
- Yup
- Joi
- class-validator

**Never do:**
```typescript
// BAD: No validation
const { userId } = req.body;
await db.query(`SELECT * FROM users WHERE id = ${userId}`);

// GOOD: Validated and parameterized
const { userId } = userSchema.parse(req.body);
await db.query(`SELECT * FROM users WHERE id = $1`, [userId]);
```

---

## Error Handling

### HTTP Status Codes

| Code | Use |
|------|-----|
| 200 | Success |
| 201 | Created |
| 204 | No Content (successful delete) |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict (duplicate, version mismatch) |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

### Error Response Contract

```typescript
interface ErrorResponse {
  error: {
    code: string;       // Machine-readable code
    message: string;    // Human-readable message
    details?: any[];    // Field-level errors
    requestId?: string; // For log correlation
  }
}
```

---

## Pagination

### Cursor-based (recommended for large datasets)

```typescript
// Request
GET /messages?cursor=abc123&limit=20

// Response
{
  "data": [...],
  "meta": {
    "nextCursor": "def456",
    "hasMore": true
  }
}
```

### Offset-based (simpler, less efficient at scale)

```typescript
// Request
GET /messages?page=2&limit=20

// Response
{
  "data": [...],
  "meta": {
    "page": 2,
    "limit": 20,
    "total": 500,
    "totalPages": 25
  }
}
```

---

## Rate Limiting

**Implement at multiple levels:**

1. **Global** — Per API key, per minute/hour
2. **Endpoint-specific** — Stricter limits on expensive operations
3. **User-specific** — Fairness among your users

```typescript
// Response headers
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

---

## Security Checklist

- [ ] All endpoints require authentication (except /health)
- [ ] Input validation on all fields
- [ ] SQL parameterized queries (no string concatenation)
- [ ] Rate limiting enabled
- [ ] CORS configured correctly
- [ ] Security headers (helmet.js)
- [ ] No sensitive data in logs
- [ ] Request timeout (e.g., 30s max)
- [ ] Payload size limit (e.g., 10MB max)
