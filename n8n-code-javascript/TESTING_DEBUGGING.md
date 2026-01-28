# Testing & Debugging Code Nodes

**Purpose**: Strategies for debugging, testing, and troubleshooting n8n Code nodes.

---

## Debugging Techniques

### 1. console.log

The primary debugging tool. Output appears in n8n's execution log:

```javascript
// Log input data
console.log('Input items:', $input.all().length);
console.log('First item:', JSON.stringify($input.first().json, null, 2));

// Log intermediate values
const filtered = items.filter(i => i.json.active);
console.log('After filter:', filtered.length, 'of', items.length);

// Log before return
console.log('Returning:', results.length, 'items');
return results;
```

### 2. Structured Debug Output

Add debug info to the output without breaking the workflow:

```javascript
const items = $input.all();
const debugInfo = {
  inputCount: items.length,
  firstItem: items[0]?.json,
  timestamp: new Date().toISOString(),
  mode: $execution.mode
};

// Process normally
const results = items.map(item => ({
  json: { ...transformItem(item.json), _debug: debugInfo }
}));

return results;
```

### 3. Conditional Debug Mode

Enable verbose logging only during manual testing:

```javascript
const DEBUG = $execution.mode === 'manual';

function debugLog(...args) {
  if (DEBUG) console.log('[DEBUG]', ...args);
}

debugLog('Starting processing');
debugLog('Input:', JSON.stringify($input.first().json));

// ... processing code ...

debugLog('Result:', results.length, 'items');
return results;
```

---

## Common Error Investigation

### "Cannot read property 'X' of undefined"

```javascript
// Problem: Accessing a nested property that doesn't exist
const name = $json.user.profile.name; // user or profile is undefined

// Fix 1: Optional chaining
const name = $json.user?.profile?.name || 'Unknown';

// Fix 2: Check existence
const name = ($json.user && $json.user.profile && $json.user.profile.name) || 'Unknown';

// Debug: Log the structure
console.log('json keys:', Object.keys($json));
console.log('user:', JSON.stringify($json.user));
```

### "item.json is not iterable" or wrong data shape

```javascript
// Debug: Check what you actually received
console.log('Type:', typeof $input.first().json);
console.log('Is array?:', Array.isArray($input.first().json));
console.log('Keys:', Object.keys($input.first().json));
console.log('Value:', JSON.stringify($input.first().json, null, 2));
```

### "Return value is not valid"

```javascript
// Must return array of objects with json property

// ❌ Wrong returns:
return { name: 'John' };           // Not an array
return [{ name: 'John' }];         // Missing json wrapper
return 'hello';                     // Not an array of objects

// ✅ Correct:
return [{ json: { name: 'John' } }];
return $input.all().map(item => ({ json: { ...item.json } }));
```

---

## Mock Data for Testing

### Create Test Data in Code Node

```javascript
// Generate mock data for testing downstream nodes
const mockOrders = Array.from({ length: 10 }, (_, i) => ({
  json: {
    id: i + 1,
    customer: `customer-${i + 1}@example.com`,
    amount: Math.round(Math.random() * 10000) / 100,
    status: ['pending', 'completed', 'failed'][i % 3],
    createdAt: new Date(Date.now() - i * 86400000).toISOString()
  }
}));

return mockOrders;
```

### Guard Against Missing Upstream Data

```javascript
// Use fallback data when upstream node hasn't run
const items = $input.all();

if (items.length === 0 || !items[0].json.id) {
  console.log('No input data — using test data');
  return [{
    json: {
      id: 1,
      name: 'Test User',
      email: 'test@example.com',
      _isTestData: true
    }
  }];
}

// Normal processing
return items.map(item => ({
  json: { ...item.json, processed: true }
}));
```

---

## Step-by-Step Debugging Process

### When a Code Node Fails

1. **Read the error message** — it usually points to the exact line
2. **Log the input** — `console.log(JSON.stringify($input.first().json))`
3. **Simplify the code** — comment out everything except the basics
4. **Add logging at each step** — find where it breaks
5. **Check data types** — `typeof`, `Array.isArray()`, `Object.keys()`
6. **Test with hardcoded data** — isolate code logic from data issues

```javascript
// Step-by-step debugging template
try {
  console.log('Step 1: Reading input');
  const input = $input.first().json;
  console.log('Input keys:', Object.keys(input));

  console.log('Step 2: Transforming');
  const result = {
    name: input.name,
    email: input.email
  };
  console.log('Result:', JSON.stringify(result));

  console.log('Step 3: Returning');
  return [{ json: result }];
} catch (error) {
  console.log('ERROR at:', error.message);
  console.log('Stack:', error.stack);
  return [{ json: { error: error.message, input: $input.first().json } }];
}
```

---

## Validation Helpers

```javascript
// Reusable validation function
function validateItem(item, requiredFields) {
  const errors = [];
  for (const field of requiredFields) {
    if (item[field] === undefined || item[field] === null || item[field] === '') {
      errors.push(`Missing required field: ${field}`);
    }
  }
  return errors;
}

// Usage
const items = $input.all();
const valid = [];
const invalid = [];

for (const item of items) {
  const errors = validateItem(item.json, ['email', 'name', 'amount']);
  if (errors.length === 0) {
    valid.push({ json: item.json });
  } else {
    invalid.push({ json: { ...item.json, _errors: errors } });
  }
}

console.log(`Valid: ${valid.length}, Invalid: ${invalid.length}`);
return [valid, invalid]; // Two outputs
```

---

## Error Boundary Pattern

Wrap risky code to prevent total failure:

```javascript
const items = $input.all();
const results = [];

for (const item of items) {
  try {
    const processed = riskyTransform(item.json);
    results.push({ json: { ...processed, _status: 'success' } });
  } catch (error) {
    results.push({
      json: {
        ...item.json,
        _status: 'error',
        _error: error.message
      }
    });
  }
}

const successCount = results.filter(r => r.json._status === 'success').length;
console.log(`Processed: ${successCount}/${results.length} succeeded`);

return results;
```

---

## Summary

1. **console.log** is your primary debug tool — use it liberally during development
2. **Conditional debugging** — enable verbose logging only in manual mode
3. **Check data shapes** — typeof, Array.isArray, Object.keys before accessing
4. **Optional chaining** (`?.`) prevents "cannot read property of undefined"
5. **Try/catch per item** for batch processing — don't let one bad item crash everything
6. **Mock data** for testing downstream nodes without real API calls
7. Always return `[{ json: {...} }]` format — most "return not valid" errors are format issues
