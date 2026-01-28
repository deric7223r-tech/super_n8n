# Pagination & Batch Processing Configuration

**Purpose**: Configure nodes for paginated API responses, batch operations, and large dataset processing.

---

## Pagination Patterns

### 1. Built-In Pagination (HTTP Request Node)

The HTTP Request node has native pagination support:

```javascript
// HTTP Request node with pagination
{
  method: "GET",
  url: "https://api.example.com/items",
  options: {
    pagination: {
      paginationType: "offset",  // or "cursor" or "link"
      // Offset-based:
      limitParameter: "limit",
      offsetParameter: "offset",
      pageSize: 100,
      maxPages: 10,              // Safety limit
      // Response path for results:
      resultPath: "data.items"
    }
  }
}
```

### Offset-Based Pagination

```javascript
// Fetches: ?offset=0&limit=100, ?offset=100&limit=100, ...
{
  paginationType: "offset",
  limitParameter: "limit",     // Query param name for page size
  offsetParameter: "offset",   // Query param name for offset
  pageSize: 100,               // Items per page
  maxPages: 50,                // Max pages to fetch (safety)
  resultPath: "data"           // Where items are in response JSON
}
```

### Cursor-Based Pagination

```javascript
// Fetches: ?cursor=&limit=100, ?cursor=abc123&limit=100, ...
{
  paginationType: "cursor",
  limitParameter: "limit",
  pageSize: 100,
  cursorParameter: "cursor",           // Query param name
  cursorPath: "meta.next_cursor",      // Where cursor is in response
  stopCondition: "={{!$response.body.meta.has_more}}",  // When to stop
  resultPath: "data"
}
```

### Link Header Pagination

```javascript
// Follows Link: <url>; rel="next" headers
{
  paginationType: "link",
  pageSize: 100,
  resultPath: "data",
  // Automatically follows the "next" link in response headers
  maxPages: 20
}
```

### Custom Pagination (Expression-Based)

For non-standard pagination, use expressions:

```javascript
{
  paginationType: "offset",
  limitParameter: "per_page",
  offsetParameter: "page",
  pageSize: 50,
  // Custom stop condition: stop when results array is empty
  stopCondition: "={{$response.body.results.length === 0}}"
}
```

---

## Split In Batches Node

Processes items in chunks to avoid memory issues or API rate limits.

```javascript
// Split In Batches configuration
{
  batchSize: 100,   // Process 100 items at a time
  options: {
    reset: false     // Don't reset between batches (continue where left off)
  }
}
```

### Flow Pattern

```
Trigger → Fetch All Data → Split In Batches (100)
    → Process Batch → [Loop back to Split In Batches]
    → [Done] → Report Results
```

**How it works**:
1. First execution: outputs items 1-100
2. Loop back: outputs items 101-200
3. Loop back: outputs items 201-300
4. When all items processed: outputs on "done" branch

### Configuration Options

```javascript
{
  batchSize: 100,
  options: {
    reset: false   // false = continue through items; true = restart from beginning
  }
}
```

---

## Rate-Limited Batch Processing

When APIs have rate limits, combine batching with delays:

```
Split In Batches (10) → HTTP Request (per item) → Wait (1 second) → Loop
```

```javascript
// Wait node between batches
{
  resume: "timeInterval",
  amount: 1,
  unit: "seconds"
}
```

### Rate Limit Calculation

```
API limit: 60 requests/minute
Batch size: 10 items
Wait between batches: 10 seconds
→ 10 items every 10 seconds = 60 items/minute ✅
```

---

## Database Pagination

### Postgres/MySQL Offset Pagination

```javascript
// Manual pagination with LIMIT/OFFSET
{
  operation: "executeQuery",
  query: "SELECT * FROM orders WHERE status = 'pending' ORDER BY id LIMIT $1 OFFSET $2",
  parameters: "={{[$json.pageSize, $json.offset]}}"
}
```

### Cursor-Based Database Pagination

```javascript
// More efficient than OFFSET for large tables
{
  operation: "executeQuery",
  query: "SELECT * FROM orders WHERE id > $1 ORDER BY id LIMIT $2",
  parameters: "={{[$json.lastId, $json.pageSize]}}"
}
```

---

## Batch Insert/Update

### Postgres Batch Insert

```javascript
// Single insert of multiple rows
{
  operation: "executeQuery",
  query: `
    INSERT INTO customers (email, name, amount)
    VALUES ${$input.all().map((_, i) =>
      `($${i*3+1}, $${i*3+2}, $${i*3+3})`
    ).join(', ')}
  `,
  parameters: "={{$input.all().flatMap(i => [i.json.email, i.json.name, i.json.amount])}}"
}
```

### Using Split In Batches for Writes

```
Transform All Data → Split In Batches (500)
    → Postgres (bulk insert batch) → Loop
    → Report (total inserted)
```

---

## Memory Considerations

### Large Dataset Guidelines

| Dataset Size | Strategy |
|-------------|----------|
| < 1,000 items | Process all at once |
| 1,000 - 10,000 | Split In Batches (100-500) |
| 10,000 - 100,000 | Paginated extraction + Split In Batches |
| 100,000+ | Paginated extraction + batch processing + checkpoint |

### Preventing Memory Issues

```javascript
// ❌ Wrong: Fetch everything into memory
{
  query: "SELECT * FROM million_row_table"
}

// ✅ Correct: Paginate at the source
{
  query: "SELECT * FROM million_row_table WHERE id > $1 ORDER BY id LIMIT 1000",
  parameters: "={{[$json.lastProcessedId]}}"
}
```

---

## Common Gotchas

### 1. Pagination Without maxPages
❌ **Wrong**: No safety limit on pagination
```javascript
{ paginationType: "offset", pageSize: 100 }
// Could fetch thousands of pages if API returns data forever
```

✅ **Correct**: Always set maxPages
```javascript
{ paginationType: "offset", pageSize: 100, maxPages: 50 }
```

### 2. Split In Batches Reset
❌ **Wrong**: reset: true causes infinite loop
```
Split In Batches (reset: true) → Process → Loop
// Restarts from beginning every time
```

✅ **Correct**: Use reset: false for sequential processing
```
Split In Batches (reset: false) → Process → Loop → [Done]
```

### 3. Missing resultPath
❌ **Wrong**: API returns `{ data: { items: [...] } }` but resultPath not set
```javascript
{ paginationType: "offset" }
// Returns the entire response object, not just items
```

✅ **Correct**: Set resultPath to extract items
```javascript
{ paginationType: "offset", resultPath: "data.items" }
```

### 4. Offset vs Cursor for Large Datasets
❌ **Wrong**: Using OFFSET on a table with millions of rows
```sql
SELECT * FROM big_table OFFSET 999000 LIMIT 1000
-- Database must scan 999,000 rows to skip them → very slow
```

✅ **Correct**: Use cursor-based (keyset) pagination
```sql
SELECT * FROM big_table WHERE id > 999000 ORDER BY id LIMIT 1000
-- Uses index → fast regardless of offset
```

---

## Summary

1. **Use built-in pagination** on HTTP Request node when possible
2. **Choose the right pagination type**: offset (simple), cursor (efficient), link (standard)
3. **Split In Batches** for processing large in-memory datasets in chunks
4. **Add delays between batches** for rate-limited APIs
5. **Set maxPages** as a safety limit on all pagination
6. **Use cursor-based pagination** for large database tables

**Related Files**:
- [OPERATION_PATTERNS.md](OPERATION_PATTERNS.md) — HTTP Request and database patterns
- [ERROR_HANDLING_CONFIG.md](ERROR_HANDLING_CONFIG.md) — Handling failures in batch processing
