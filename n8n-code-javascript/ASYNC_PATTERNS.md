# Async Patterns in n8n Code Nodes

**Purpose**: Async/await patterns for making HTTP requests, parallel operations, and error handling in async contexts.

---

## Async Basics in n8n Code Nodes

n8n Code nodes support `async/await` natively. The top-level code runs in an async context.

```javascript
// You can use await at the top level
const response = await $helpers.httpRequest({
  method: 'GET',
  url: 'https://api.example.com/data'
});

return [{ json: response }];
```

---

## $helpers.httpRequest — The Primary Async Tool

### GET Request

```javascript
const data = await $helpers.httpRequest({
  method: 'GET',
  url: 'https://api.example.com/users',
  headers: {
    'Authorization': 'Bearer ' + $json.token
  },
  qs: {  // Query string parameters
    page: 1,
    limit: 100
  }
});

return [{ json: { users: data } }];
```

### POST Request

```javascript
const result = await $helpers.httpRequest({
  method: 'POST',
  url: 'https://api.example.com/users',
  body: {
    name: $json.name,
    email: $json.email
  },
  headers: {
    'Content-Type': 'application/json'
  }
});

return [{ json: result }];
```

### Full Response (Status Code + Headers)

```javascript
const response = await $helpers.httpRequest({
  method: 'GET',
  url: 'https://api.example.com/data',
  returnFullResponse: true
});

return [{
  json: {
    statusCode: response.statusCode,
    headers: response.headers,
    body: response.body
  }
}];
```

### Error Handling

```javascript
try {
  const data = await $helpers.httpRequest({
    method: 'GET',
    url: 'https://api.example.com/data'
  });
  return [{ json: { success: true, data } }];
} catch (error) {
  return [{
    json: {
      success: false,
      error: error.message,
      statusCode: error.httpCode || error.statusCode || 'unknown'
    }
  }];
}
```

---

## Parallel Requests with Promise.all

When you need data from multiple independent sources:

```javascript
// Fetch from 3 APIs simultaneously
const [users, orders, products] = await Promise.all([
  $helpers.httpRequest({
    method: 'GET',
    url: 'https://api.example.com/users'
  }),
  $helpers.httpRequest({
    method: 'GET',
    url: 'https://api.example.com/orders'
  }),
  $helpers.httpRequest({
    method: 'GET',
    url: 'https://api.example.com/products'
  })
]);

return [{
  json: {
    userCount: users.length,
    orderCount: orders.length,
    productCount: products.length
  }
}];
```

### Parallel with Error Tolerance (Promise.allSettled)

When some requests may fail and you still want the rest:

```javascript
const results = await Promise.allSettled([
  $helpers.httpRequest({ method: 'GET', url: 'https://api1.example.com/data' }),
  $helpers.httpRequest({ method: 'GET', url: 'https://api2.example.com/data' }),
  $helpers.httpRequest({ method: 'GET', url: 'https://api3.example.com/data' })
]);

const successes = results
  .filter(r => r.status === 'fulfilled')
  .map(r => r.value);

const failures = results
  .filter(r => r.status === 'rejected')
  .map(r => r.reason.message);

return [{
  json: {
    data: successes,
    errors: failures,
    successRate: `${successes.length}/${results.length}`
  }
}];
```

---

## Sequential Requests

When each request depends on the previous one:

```javascript
// Step 1: Get user
const user = await $helpers.httpRequest({
  method: 'GET',
  url: `https://api.example.com/users/${$json.userId}`
});

// Step 2: Get user's orders (depends on user.id)
const orders = await $helpers.httpRequest({
  method: 'GET',
  url: `https://api.example.com/orders?userId=${user.id}`
});

// Step 3: Get details for first order (depends on orders)
const orderDetail = orders.length > 0
  ? await $helpers.httpRequest({
      method: 'GET',
      url: `https://api.example.com/orders/${orders[0].id}`
    })
  : null;

return [{
  json: { user, orders, latestOrder: orderDetail }
}];
```

---

## Batch Async Processing

Process an array of items with controlled concurrency:

```javascript
// Process items in batches of 5
const items = $input.all();
const batchSize = 5;
const results = [];

for (let i = 0; i < items.length; i += batchSize) {
  const batch = items.slice(i, i + batchSize);

  const batchResults = await Promise.all(
    batch.map(item =>
      $helpers.httpRequest({
        method: 'POST',
        url: 'https://api.example.com/process',
        body: item.json
      }).catch(err => ({ error: err.message, input: item.json }))
    )
  );

  results.push(...batchResults);
}

return results.map(r => ({ json: r }));
```

### With Rate Limiting Delay

```javascript
const items = $input.all();
const results = [];

for (const item of items) {
  try {
    const result = await $helpers.httpRequest({
      method: 'POST',
      url: 'https://api.example.com/process',
      body: item.json
    });
    results.push({ json: { ...result, success: true } });
  } catch (error) {
    results.push({ json: { error: error.message, success: false, input: item.json } });
  }

  // Wait 200ms between requests (rate limiting)
  await new Promise(resolve => setTimeout(resolve, 200));
}

return results;
```

---

## Retry Logic in Code

```javascript
async function fetchWithRetry(url, maxRetries = 3) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await $helpers.httpRequest({ method: 'GET', url });
    } catch (error) {
      if (attempt === maxRetries - 1) throw error;

      // Exponential backoff
      const delay = Math.pow(2, attempt) * 1000;
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}

try {
  const data = await fetchWithRetry('https://api.example.com/data');
  return [{ json: { success: true, data } }];
} catch (error) {
  return [{ json: { success: false, error: error.message } }];
}
```

---

## Paginated API Fetching

```javascript
const allItems = [];
let page = 1;
let hasMore = true;

while (hasMore) {
  const response = await $helpers.httpRequest({
    method: 'GET',
    url: 'https://api.example.com/items',
    qs: { page, per_page: 100 }
  });

  allItems.push(...response.data);

  hasMore = response.data.length === 100; // More pages if full page
  page++;

  if (page > 50) break; // Safety limit
}

return allItems.map(item => ({ json: item }));
```

---

## Common Gotchas

### 1. Forgetting await
❌ **Wrong**: Missing await returns a Promise object, not data
```javascript
const data = $helpers.httpRequest({ method: 'GET', url: '...' });
return [{ json: data }]; // Returns Promise object, not actual data
```

✅ **Correct**: Always await async calls
```javascript
const data = await $helpers.httpRequest({ method: 'GET', url: '...' });
return [{ json: data }];
```

### 2. await in forEach
❌ **Wrong**: forEach doesn't handle async correctly
```javascript
items.forEach(async (item) => {
  await $helpers.httpRequest({ ... }); // These run uncontrolled
});
```

✅ **Correct**: Use for...of loop
```javascript
for (const item of items) {
  await $helpers.httpRequest({ ... }); // Sequential, controlled
}
```

### 3. Unhandled Promise Rejection
❌ **Wrong**: No error handling on async call
```javascript
const data = await $helpers.httpRequest({ url: 'https://bad-url.com' });
// Throws and crashes the Code node
```

✅ **Correct**: Wrap in try/catch
```javascript
try {
  const data = await $helpers.httpRequest({ url: 'https://bad-url.com' });
  return [{ json: data }];
} catch (error) {
  return [{ json: { error: error.message } }];
}
```

---

## Summary

1. **$helpers.httpRequest** is the primary async tool — always await it
2. **Promise.all** for parallel independent requests (fastest)
3. **Promise.allSettled** when some requests can fail (most resilient)
4. **for...of** for sequential dependent requests (safest)
5. **Batch processing** with controlled concurrency for large item sets
6. Always **try/catch** async operations
7. Never use **forEach** with async — use for...of instead
