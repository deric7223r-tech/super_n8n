# Performance Guide for Code Nodes

**Purpose**: Handle large datasets, optimize memory, and write efficient code in n8n Code nodes.

---

## Memory Management

### Understanding n8n's Data Model

Every item in n8n is held in memory. A workflow processing 100K items with 10 fields each can consume significant RAM.

```javascript
// Each item is a JS object in memory:
// { json: { field1: "...", field2: "...", ... }, binary: {...} }
// 100K items × ~1KB each ≈ 100MB in memory
```

### Reduce Item Count Early

Filter unnecessary items as early as possible:

```javascript
// ✅ Good: Filter first, then process
const items = $input.all();
const relevant = items.filter(item => item.json.status === 'active');
// Process only relevant items (may be 10% of total)

// ❌ Bad: Process everything, then filter
const items = $input.all();
const processed = items.map(item => expensiveTransform(item));
const relevant = processed.filter(item => item.json.status === 'active');
```

### Reduce Item Size

Remove unnecessary fields:

```javascript
// ✅ Good: Keep only needed fields
return $input.all().map(item => ({
  json: {
    id: item.json.id,
    email: item.json.email,
    name: item.json.name
    // Don't carry forward 50 other fields you don't need
  }
}));
```

---

## Processing Large Datasets

### Chunking Pattern

Process items in smaller groups to avoid memory spikes:

```javascript
const items = $input.all();
const chunkSize = 1000;
const results = [];

for (let i = 0; i < items.length; i += chunkSize) {
  const chunk = items.slice(i, i + chunkSize);
  const processed = chunk.map(item => ({
    json: transformItem(item.json)
  }));
  results.push(...processed);
}

return results;
```

### Streaming Aggregation

When you only need summary data, aggregate without storing all items:

```javascript
// ✅ Good: Aggregate in a single pass
const items = $input.all();
let total = 0;
let count = 0;
let maxAmount = -Infinity;
const categories = {};

for (const item of items) {
  total += item.json.amount || 0;
  count++;
  maxAmount = Math.max(maxAmount, item.json.amount || 0);
  const cat = item.json.category || 'unknown';
  categories[cat] = (categories[cat] || 0) + 1;
}

return [{
  json: {
    totalAmount: total,
    count,
    average: total / count,
    maxAmount,
    categoryBreakdown: categories
  }
}];
// Returns 1 item instead of 100K
```

---

## Efficient Data Structures

### Use Maps for Lookups

```javascript
// ❌ Bad: Array.find() is O(n) per lookup
const users = $node['Get Users'].json;
for (const order of orders) {
  const user = users.find(u => u.id === order.userId); // Slow for large arrays
}

// ✅ Good: Map lookup is O(1)
const userMap = new Map();
for (const user of $node['Get Users'].json) {
  userMap.set(user.id, user);
}
for (const order of orders) {
  const user = userMap.get(order.userId); // Fast regardless of size
}
```

### Use Sets for Membership Tests

```javascript
// ❌ Bad: Array.includes() is O(n)
const blacklist = ['bad@example.com', 'spam@example.com', /* ...thousands */];
items.filter(item => !blacklist.includes(item.json.email));

// ✅ Good: Set.has() is O(1)
const blacklistSet = new Set(blacklist);
items.filter(item => !blacklistSet.has(item.json.email));
```

---

## Avoiding Common Performance Pitfalls

### 1. String Concatenation in Loops

```javascript
// ❌ Bad: String concatenation creates new string each iteration
let csv = '';
for (const item of items) {
  csv += item.json.name + ',' + item.json.email + '\n';
}

// ✅ Good: Array.join() — builds string once
const rows = items.map(item => `${item.json.name},${item.json.email}`);
const csv = rows.join('\n');
```

### 2. Nested Loops

```javascript
// ❌ Bad: O(n²) — 10K × 10K = 100M comparisons
for (const order of orders) {
  for (const product of products) {
    if (order.productId === product.id) { /* ... */ }
  }
}

// ✅ Good: O(n) — build map first
const productMap = new Map(products.map(p => [p.id, p]));
for (const order of orders) {
  const product = productMap.get(order.productId);
}
```

### 3. Unnecessary JSON.parse/stringify

```javascript
// ❌ Bad: Deep clone via JSON round-trip in a loop
for (const item of items) {
  const copy = JSON.parse(JSON.stringify(item.json)); // Expensive!
  copy.processed = true;
}

// ✅ Good: Spread operator for shallow clone
for (const item of items) {
  const copy = { ...item.json, processed: true }; // Fast
}
```

### 4. Excessive Console.log

```javascript
// ❌ Bad: Logging every item
for (const item of items) {
  console.log('Processing:', JSON.stringify(item.json)); // I/O overhead × 100K
}

// ✅ Good: Log summary only
console.log(`Processing ${items.length} items`);
// ... process ...
console.log(`Done. ${successCount} succeeded, ${errorCount} failed`);
```

---

## When to Use Code Node vs Other Nodes

| Task | Best Choice | Why |
|------|-------------|-----|
| Simple field mapping | Set node | No code overhead |
| Filter items | Filter/IF node | Optimized for filtering |
| HTTP call per item | HTTP Request node | Built-in batching/pagination |
| Complex transformation | Code node | Full JS power |
| Aggregation | Code node | Single-pass efficiency |
| Multi-step data pipeline | Code node | Avoid multiple node hops |

**Rule of thumb**: If you can do it with a built-in node in one step, use the built-in node. Use Code nodes for logic that would require 3+ nodes to express.

---

## Benchmarking Tips

```javascript
// Measure execution time
const start = Date.now();

// ... your processing code ...

const elapsed = Date.now() - start;
console.log(`Processing took ${elapsed}ms for ${items.length} items`);
console.log(`Average: ${(elapsed / items.length).toFixed(2)}ms per item`);
```

---

## Summary

1. **Filter early** — remove unnecessary items before processing
2. **Trim fields** — only carry forward data you need
3. **Use Map/Set** for lookups instead of Array.find/includes
4. **Avoid nested loops** — pre-build lookup maps
5. **Aggregate in one pass** — don't store intermediate results unnecessarily
6. **Use built-in nodes** for simple operations — Code nodes for complex logic
7. **Chunk large datasets** to avoid memory spikes
