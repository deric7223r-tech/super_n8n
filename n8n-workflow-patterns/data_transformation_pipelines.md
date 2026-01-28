# Data Transformation Pipelines Pattern

**Use Case**: Extract data from sources, transform/clean/enrich it, and load it into destination systems (ETL/ELT workflows).

---

## Pattern Structure

```
Simple ETL:
  Source → Extract → Transform → Load → Verify

Multi-Source ETL:
  Source A → Extract ─┐
  Source B → Extract ──┤→ Merge → Transform → Load → Verify
  Source C → Extract ─┘

Incremental Sync:
  Schedule → Read Checkpoint → Extract (since checkpoint)
      → Transform → Load → Update Checkpoint

Streaming Transform:
  Trigger → Split In Batches → Transform Batch → Load Batch
      → Loop → Report (total processed)
```

**Key Characteristic**: Data flows in one direction — extract, clean, enrich, then write to the destination.

---

## Core Components

### 1. Extract (Data Sources)

Pull data from various sources:

```javascript
// HTTP Request: REST API extraction
{
  method: "GET",
  url: "https://api.example.com/data",
  authentication: "predefinedCredentialType",
  queryParameters: {
    since: "={{$json.lastCheckpoint}}",
    limit: 100
  }
}

// Postgres: Database extraction
{
  operation: "executeQuery",
  query: "SELECT * FROM orders WHERE updated_at > $1 ORDER BY updated_at LIMIT 1000",
  parameters: "={{$json.lastSync}}"
}

// Google Sheets: Spreadsheet extraction
{
  operation: "getAll",
  sheetId: "your-sheet-id",
  range: "Sheet1!A:Z"
}

// Read Binary File: CSV/Excel extraction
{
  operation: "read",
  filePath: "/data/import.csv"
}
```

### 2. Transform (Data Processing)

#### Set Node — Field Mapping

```javascript
// Set node: Map fields from source to destination schema
{
  values: {
    string: [
      { name: "customer_email", value: "={{$json.email.toLowerCase().trim()}}" },
      { name: "full_name", value: "={{$json.first_name}} {{$json.last_name}}" }
    ],
    number: [
      { name: "total_cents", value: "={{Math.round($json.total * 100)}}" }
    ],
    boolean: [
      { name: "is_active", value: "={{$json.status === 'active'}}" }
    ]
  },
  options: {
    dotNotation: true
  }
}
```

#### Code Node — Complex Transformations

```javascript
// Code node: Normalize, clean, and enrich data
const items = $input.all();
const results = [];

for (const item of items) {
  const raw = item.json;

  // Skip invalid records
  if (!raw.email || !raw.email.includes('@')) continue;

  // Normalize
  const normalized = {
    email: raw.email.toLowerCase().trim(),
    firstName: (raw.first_name || raw.firstName || '').trim(),
    lastName: (raw.last_name || raw.lastName || '').trim(),
    phone: raw.phone ? raw.phone.replace(/[^0-9+]/g, '') : null,
    amount: typeof raw.amount === 'string' ? parseFloat(raw.amount) : raw.amount,
    currency: (raw.currency || 'USD').toUpperCase(),
    createdAt: raw.created_at || raw.createdAt || new Date().toISOString(),
    source: 'import_pipeline'
  };

  // Derive computed fields
  normalized.fullName = `${normalized.firstName} ${normalized.lastName}`.trim();
  normalized.amountUSD = normalized.currency === 'USD'
    ? normalized.amount
    : null; // Would need exchange rate lookup

  results.push({ json: normalized });
}

return results;
```

### 3. Data Quality & Validation

```javascript
// Code node: Validate data before loading
const items = $input.all();
const valid = [];
const invalid = [];

const requiredFields = ['email', 'firstName', 'amount'];

for (const item of items) {
  const errors = [];

  // Check required fields
  for (const field of requiredFields) {
    if (!item.json[field] && item.json[field] !== 0) {
      errors.push(`Missing required field: ${field}`);
    }
  }

  // Type validation
  if (item.json.amount && typeof item.json.amount !== 'number') {
    errors.push(`Invalid amount type: ${typeof item.json.amount}`);
  }

  // Format validation
  if (item.json.email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(item.json.email)) {
    errors.push(`Invalid email format: ${item.json.email}`);
  }

  if (errors.length > 0) {
    invalid.push({ json: { ...item.json, validationErrors: errors } });
  } else {
    valid.push(item);
  }
}

// Output 0: valid items, Output 1: invalid items
return [valid, invalid];
```

### 4. Deduplication

```javascript
// Code node: Remove duplicates by key
const items = $input.all();
const seen = new Set();
const unique = [];
const duplicates = [];

for (const item of items) {
  const key = item.json.email.toLowerCase(); // Deduplicate by email

  if (seen.has(key)) {
    duplicates.push(item);
  } else {
    seen.add(key);
    unique.push(item);
  }
}

// Output 0: unique items, Output 1: duplicates
return [unique, duplicates];
```

### 5. Load (Destination)

```javascript
// Postgres: Upsert (insert or update)
{
  operation: "executeQuery",
  query: `
    INSERT INTO customers (email, full_name, phone, amount, updated_at)
    VALUES ($1, $2, $3, $4, NOW())
    ON CONFLICT (email)
    DO UPDATE SET full_name = $2, phone = $3, amount = $4, updated_at = NOW()
  `,
  parameters: "={{[$json.email, $json.fullName, $json.phone, $json.amount]}}"
}

// Google Sheets: Append rows
{
  operation: "append",
  sheetId: "destination-sheet-id",
  values: {
    Email: "={{$json.email}}",
    Name: "={{$json.fullName}}",
    Amount: "={{$json.amount}}"
  }
}

// HTTP Request: POST to destination API
{
  method: "POST",
  url: "https://destination-api.com/import",
  body: {
    records: "={{$json}}"
  }
}
```

---

## Common Use Cases

### 1. CSV to Database Import
```
Manual Trigger → Read CSV File → Spreadsheet File (parse CSV)
    → Code (validate & transform) → Split In Batches (100)
    → Postgres (upsert) → Loop → Set (count results) → Slack (report)
```

### 2. API to API Sync
```
Schedule (hourly) → Read Checkpoint → HTTP Request (source API, since=checkpoint)
    → Code (transform schema) → HTTP Request (destination API, POST)
    → Update Checkpoint → Log Results
```

### 3. Multi-Source Data Merge
```
Schedule → HTTP Request (CRM data) ────────────┐
         → Postgres (order data) ────────────────┤
         → Google Sheets (manual overrides) ──────┤
              └→ Merge (combine by email) → Code (resolve conflicts)
                  → Postgres (write unified record)
```

### 4. Data Warehouse Loading
```
Schedule (nightly) → Postgres (extract new records)
    → Code (transform to warehouse schema)
    → Split In Batches (500) → HTTP Request (warehouse API, bulk insert)
    → Loop → Log (rows loaded) → Slack (ETL complete)
```

### 5. Spreadsheet Cleanup & Standardization
```
Google Sheets (read all) → Code (normalize: trim, lowercase, fix dates)
    → Code (deduplicate by email) → Code (validate)
    → [Valid] → Google Sheets (write to clean sheet)
    → [Invalid] → Google Sheets (write to errors sheet)
```

### 6. Event Stream Processing
```
Webhook → Code (parse event, extract fields)
    → Switch (event type)
        → [user.created] → Transform → Insert DB + Welcome Email
        → [order.placed] → Transform → Insert DB + Notify Warehouse
        → [Default] → Log Unknown Event
```

### 7. Incremental Data Sync with Deduplication
```
Schedule (every 15 min)
    → Code (read last sync timestamp from static data)
    → HTTP Request (GET /records?since=timestamp)
    → Code (deduplicate against existing keys)
    → IF (new records exist?)
        → [True] → Postgres (upsert) → Code (update sync timestamp)
        → [False] → NoOp (skip)
```

---

## Data Format Conversions

### JSON to CSV
```javascript
// Code node: Convert JSON array to CSV
const items = $input.all();
if (items.length === 0) return [];

const headers = Object.keys(items[0].json);
const csvRows = [headers.join(',')];

for (const item of items) {
  const values = headers.map(h => {
    const val = item.json[h];
    // Escape commas and quotes in values
    if (typeof val === 'string' && (val.includes(',') || val.includes('"'))) {
      return `"${val.replace(/"/g, '""')}"`;
    }
    return val ?? '';
  });
  csvRows.push(values.join(','));
}

return [{ json: { csv: csvRows.join('\n') } }];
```

### Flatten Nested Objects
```javascript
// Code node: Flatten nested JSON
function flatten(obj, prefix = '') {
  const result = {};
  for (const [key, value] of Object.entries(obj)) {
    const newKey = prefix ? `${prefix}_${key}` : key;
    if (value && typeof value === 'object' && !Array.isArray(value)) {
      Object.assign(result, flatten(value, newKey));
    } else {
      result[newKey] = value;
    }
  }
  return result;
}

return $input.all().map(item => ({
  json: flatten(item.json)
}));
```

### Aggregate / Group By
```javascript
// Code node: Group items by a field and aggregate
const items = $input.all();
const groups = {};

for (const item of items) {
  const key = item.json.category;
  if (!groups[key]) {
    groups[key] = { category: key, count: 0, totalAmount: 0, items: [] };
  }
  groups[key].count++;
  groups[key].totalAmount += item.json.amount || 0;
  groups[key].items.push(item.json);
}

return Object.values(groups).map(group => ({ json: group }));
```

### Pivot / Unpivot
```javascript
// Code node: Unpivot (columns to rows)
// Input: { name: "John", jan: 100, feb: 200, mar: 150 }
// Output: [{ name: "John", month: "jan", value: 100 }, ...]
const items = $input.all();
const results = [];
const valueColumns = ['jan', 'feb', 'mar', 'apr', 'may', 'jun',
                      'jul', 'aug', 'sep', 'oct', 'nov', 'dec'];

for (const item of items) {
  for (const col of valueColumns) {
    if (item.json[col] !== undefined) {
      results.push({
        json: {
          name: item.json.name,
          month: col,
          value: item.json[col]
        }
      });
    }
  }
}

return results;
```

---

## Incremental / Delta Processing

### Checkpoint Pattern

Track what's been processed to avoid reprocessing:

```javascript
// Code node: Read checkpoint from workflow static data
const staticData = $getWorkflowStaticData('global');
const lastProcessedId = staticData.lastProcessedId || 0;
const lastProcessedDate = staticData.lastProcessedDate || '2000-01-01T00:00:00Z';

return [{
  json: { lastProcessedId, lastProcessedDate }
}];
```

```javascript
// Code node: Update checkpoint after successful load
const staticData = $getWorkflowStaticData('global');
const items = $input.all();

if (items.length > 0) {
  const lastItem = items[items.length - 1].json;
  staticData.lastProcessedId = lastItem.id;
  staticData.lastProcessedDate = lastItem.updatedAt;
}

return [{ json: { checkpointUpdated: true, itemsProcessed: items.length } }];
```

### Change Detection

```javascript
// Code node: Compare current data with previous snapshot
const currentItems = $input.all();
const staticData = $getWorkflowStaticData('global');
const previousHashes = staticData.hashes || {};

const newOrChanged = [];
const newHashes = {};

for (const item of currentItems) {
  const key = item.json.id;
  const hash = JSON.stringify(item.json);
  newHashes[key] = hash;

  if (previousHashes[key] !== hash) {
    newOrChanged.push(item); // New or modified
  }
}

staticData.hashes = newHashes;

return newOrChanged;
```

---

## Batch Processing

### Split In Batches Node

For large datasets, process in chunks:

```
Trigger → Fetch All Records → Split In Batches (batchSize: 100)
    → Transform Batch → Load Batch (bulk insert)
    → Loop (back to Split In Batches until done)
    → Report Total
```

```javascript
// Split In Batches configuration
{
  batchSize: 100,
  options: {
    reset: false  // Don't reset on loop — continue from where we left off
  }
}
```

### Memory-Efficient Processing

```javascript
// Code node: Process without loading everything into memory
// Use pagination at the source level
const page = $json.currentPage || 1;
const pageSize = 100;

return [{
  json: {
    url: `https://api.example.com/data?page=${page}&per_page=${pageSize}`,
    currentPage: page,
    pageSize
  }
}];

// After HTTP Request, check if more pages exist:
// IF ($json.data.length === pageSize) → increment page → loop
// ELSE → done
```

---

## Error Handling Patterns

### Pattern 1: Validate Before Load
```
Extract → Code (validate) → [Valid output] → Load
                           → [Invalid output] → Log Errors → Alert
```

### Pattern 2: Batch with Partial Failure
```
Split In Batches → Load (continueOnFail) → IF (error?)
    → [True] → Append to failed items list
    → [False] → Append to success list
    → Loop → Report (X loaded, Y failed)
```

### Pattern 3: Transactional Load
```
Extract → Transform → BEGIN Transaction
    → Load Step 1 → Load Step 2 → COMMIT
    → [On Error] → ROLLBACK → Alert
```

### Pattern 4: Dead Letter for Bad Records
```
Extract → Transform → Validate
    → [Valid] → Load → Success Count++
    → [Invalid] → Dead Letter Table → Error Count++
    → Merge Counts → Report
```

---

## Performance Considerations

### 1. Extract Efficiently
- Use `LIMIT` and pagination — don't fetch entire tables
- Use `WHERE updated_at > $checkpoint` for incremental sync
- Request only needed fields (`SELECT a, b` not `SELECT *`)

### 2. Transform in Batches
- Process in chunks of 100-500 items
- Avoid loading entire datasets into Code node memory
- Use streaming patterns for very large datasets

### 3. Load in Bulk
- Use bulk insert/upsert instead of individual inserts
- Batch API calls (many APIs support batch endpoints)
- Use `ON CONFLICT ... DO UPDATE` for upserts

### 4. Minimize API Calls
- Combine multiple lookups into a single query
- Cache reference data in workflow static data
- Use batch/bulk API endpoints when available

### 5. Schedule During Off-Peak
- Run heavy ETL jobs during off-peak hours
- Use cron expressions: `0 3 * * *` (3 AM daily)
- Monitor execution time trends

---

## Common Gotchas

### 1. Not Handling Empty Extracts
❌ **Wrong**: Assuming extract always returns data
```
Extract → Transform → Load
// If extract returns 0 items, Transform may fail
```

✅ **Correct**: Check for empty data before processing
```
Extract → IF (items.length > 0?) → Transform → Load
                                 → Log ("No new data") → End
```

### 2. Type Mismatches on Load
❌ **Wrong**: Loading string "100" into a numeric column
```
// Source returns amount: "100.50" (string)
// Database expects numeric — fails or truncates
```

✅ **Correct**: Explicitly cast types during transform
```javascript
amount: parseFloat(raw.amount) || 0
date: new Date(raw.date_string).toISOString()
```

### 3. Missing Deduplication
❌ **Wrong**: Running full extract + load without dedup
```
// Same records get inserted multiple times on each run
```

✅ **Correct**: Use upsert or deduplicate before loading
```sql
INSERT INTO ... ON CONFLICT (unique_key) DO UPDATE SET ...
```

### 4. No Checkpoint / Re-processing Everything
❌ **Wrong**: Extract ALL records every run
```
SELECT * FROM orders  -- Gets bigger every run
```

✅ **Correct**: Track a checkpoint and extract incrementally
```sql
SELECT * FROM orders WHERE updated_at > $lastCheckpoint LIMIT 1000
```

### 5. Silent Data Loss
❌ **Wrong**: Filtering out invalid records without logging
```
Code (validate) → [Valid only] → Load
// Invalid records silently disappear
```

✅ **Correct**: Log or store invalid records for review
```
Code (validate) → [Valid] → Load
               → [Invalid] → Dead Letter Table + Alert
```

---

## Real Template Examples

**ETL Workflows**:
- Search: `search_templates({ query: "ETL data pipeline" })`
- Common patterns: Schedule → Extract → Transform → Load

**Data Sync**:
- Search: `search_templates({ query: "data sync" })`
- Common patterns: Incremental sync between services

**CSV Import**:
- Search: `search_templates({ query: "CSV import" })`
- Common patterns: File upload → Parse → Validate → Insert

---

## Checklist

### Planning Phase
- [ ] Identify data source(s) and format
- [ ] Define destination schema
- [ ] Map source fields to destination fields
- [ ] Plan transformation logic (types, normalization, enrichment)
- [ ] Decide: full sync vs incremental sync
- [ ] Estimate data volume and batch size
- [ ] Plan deduplication strategy

### Implementation Phase
- [ ] Build extract nodes with pagination/limits
- [ ] Add data validation and quality checks
- [ ] Implement transformation logic (Set/Code nodes)
- [ ] Add deduplication step
- [ ] Configure load nodes (upsert preferred over insert)
- [ ] Implement checkpoint tracking for incremental sync
- [ ] Add error handling for failed loads
- [ ] Add dead letter queue for invalid records

### Testing Phase
- [ ] Test with sample data (small batch)
- [ ] Test with empty source data
- [ ] Test with invalid/malformed data
- [ ] Test deduplication (run twice, verify no duplicates)
- [ ] Test incremental sync (verify checkpoint works)
- [ ] Verify data types match destination schema
- [ ] Test batch processing with large dataset

### Deployment Phase
- [ ] Schedule during appropriate time window
- [ ] Set execution timeout for large jobs
- [ ] Configure error workflow for alerts
- [ ] Monitor first full run
- [ ] Verify row counts match (source vs destination)
- [ ] Document field mapping and transformation rules

---

## Summary

**Key Points**:
1. **Extract incrementally** — use checkpoints, don't reprocess everything
2. **Validate before loading** — catch bad data early, send to dead letter
3. **Deduplicate** — use upserts or explicit dedup logic
4. **Batch processing** — Split In Batches for large datasets
5. **Type safety** — explicitly cast types during transformation
6. **Handle empty data** — check for zero results before processing
7. **Log everything** — track items processed, failed, and skipped

**Related Files**:
- [database_operations.md](database_operations.md) — Database read/write patterns
- [http_api_integration.md](http_api_integration.md) — API extraction patterns
- [scheduled_tasks.md](scheduled_tasks.md) — Scheduling ETL jobs
- [error_handling_retry.md](error_handling_retry.md) — Handling load failures
- [conditional_branching.md](conditional_branching.md) — Data routing and filtering
