# Error Handling Configuration

**Purpose**: Configure per-node error handling, retry behavior, and error output branches.

---

## Error Handling Options

Every n8n node has these error handling settings:

```
Node Settings
├─ continueOnFail (boolean) — Continue workflow even if this node fails
├─ retryOnFail (boolean) — Automatically retry on failure
│   ├─ maxTries (number) — Maximum retry attempts (1-5)
│   └─ waitBetweenTries (number) — Milliseconds between retries
└─ onError ("stopWorkflow" | "continueRegularOutput" | "continueErrorOutput")
```

---

## continueOnFail

When enabled, the node won't stop the workflow on failure. Instead, it outputs error information.

```javascript
// Node settings
{
  continueOnFail: true
}

// On failure, the output item contains:
{
  error: {
    message: "404 - Not Found",
    name: "NodeApiError",
    description: "The resource was not found",
    httpCode: "404"
  }
  // Plus any data that was being processed
}
```

### When to Use

| Scenario | Use continueOnFail? |
|----------|---------------------|
| HTTP Request that may 404 | Yes — handle missing resources |
| Batch processing (some items may fail) | Yes — process what you can |
| Optional enrichment step | Yes — continue without enrichment |
| Critical data write | No — stop and alert |
| Payment processing | No — stop on any failure |

### Checking for Errors Downstream

After a `continueOnFail` node, always check for errors:

```javascript
// IF node: Check if previous node errored
{
  conditions: {
    boolean: [{
      value1: "={{$json.error !== undefined}}",
      value2: true
    }]
  }
}

// Code node: Separate successes from failures
const items = $input.all();
const successes = items.filter(i => !i.json.error);
const failures = items.filter(i => i.json.error);

return [successes, failures]; // Two outputs
```

---

## retryOnFail

Automatically retries a failed node before giving up.

```javascript
// Node settings
{
  retryOnFail: true,
  maxTries: 3,              // Retry up to 3 times (default: 3)
  waitBetweenTries: 1000    // Wait 1 second between retries (ms)
}
```

### Configuration Guidelines

| Scenario | maxTries | waitBetweenTries |
|----------|----------|------------------|
| Flaky API (occasional timeouts) | 3 | 1000 |
| Rate-limited API | 2 | 5000 |
| Database connection issues | 3 | 2000 |
| External webhook delivery | 2 | 3000 |

### Limitations

- **Fixed delay**: `waitBetweenTries` is constant (no exponential backoff)
- **Max 5 retries**: maxTries caps at 5
- **All-or-nothing**: Retries the entire node execution, not individual items
- For exponential backoff, use a Code node retry loop instead (see workflow patterns)

---

## onError Setting

Controls what happens when a node fails (n8n v1+):

### stopWorkflow (Default)

```javascript
{ onError: "stopWorkflow" }
// Node fails → Workflow stops → Error Trigger fires (if configured)
```

### continueRegularOutput

```javascript
{ onError: "continueRegularOutput" }
// Node fails → Error data sent to regular output → Workflow continues
// Same behavior as continueOnFail: true
```

### continueErrorOutput

```javascript
{ onError: "continueErrorOutput" }
// Node fails → Error data sent to ERROR output (separate branch)
// Node has a second output (red) for error items
```

This is the most powerful option — it gives you a dedicated error branch:

```
HTTP Request
  ├─ [Output 0: Success] → Process normally
  └─ [Output 1: Error] → Log error → Alert → Fallback
```

---

## Error Output Branch Pattern

When using `continueErrorOutput`, the error output receives:

```javascript
// Error output item structure
{
  error: {
    message: "Request failed with status code 500",
    name: "NodeApiError",
    httpCode: "500"
  },
  // Original input data is preserved
  ...originalInputData
}
```

### Configuration Example

```
HTTP Request (onError: "continueErrorOutput")
  ├─ [Success Output] → Transform → Database
  └─ [Error Output] → Set (format error) → Slack Alert → Dead Letter DB
```

### When to Use Each Mode

```
Need to stop everything on failure?
└─ Yes → stopWorkflow

Need to handle errors but keep the same flow?
└─ Yes → continueRegularOutput (+ IF check downstream)

Need a separate error processing path?
└─ Yes → continueErrorOutput (dedicated error branch)
```

---

## Workflow-Level Error Handling

### Error Workflow Setting

In workflow settings, specify a separate workflow to handle errors:

```javascript
// Workflow settings
{
  errorWorkflow: "error-handler-workflow-id"
}
```

The error workflow receives:
```javascript
{
  execution: {
    id: "12345",
    url: "https://n8n.example.com/execution/12345",
    error: {
      message: "Error description",
      name: "NodeApiError"
    },
    lastNodeExecuted: "HTTP Request",
    mode: "trigger"
  },
  workflow: {
    id: "100",
    name: "My Workflow"
  }
}
```

### Error Workflow Best Practices

- Create ONE shared error workflow for all production workflows
- Include: Log to DB + Slack alert + Email for critical workflows
- Set the error workflow on every production workflow

---

## Timeout Configuration

### Per-Node Timeout

HTTP Request and some other nodes support timeout:

```javascript
// HTTP Request node
{
  timeout: 10000,  // 10 seconds (ms)
  // If no response within timeout → node fails
}
```

### Workflow Execution Timeout

In workflow settings:
```javascript
{
  executionTimeout: 300 // 5 minutes (seconds)
  // If workflow runs longer → execution is cancelled
}
```

---

## Combining Error Handling Options

### Resilient API Call

```javascript
// HTTP Request node settings
{
  retryOnFail: true,
  maxTries: 3,
  waitBetweenTries: 2000,
  onError: "continueErrorOutput",
  timeout: 15000
}
// Retries 3 times → If still fails → Routes to error output
```

### Batch Processing with Partial Failure

```javascript
// Split In Batches → Process Node settings
{
  onError: "continueRegularOutput"
  // Each batch item that fails gets error info
  // Downstream IF separates successes from failures
}
```

### Critical Operation (Fail Fast)

```javascript
// Payment Node settings
{
  onError: "stopWorkflow",
  retryOnFail: false
  // Any failure immediately stops — no retry on payments
}
```

---

## Common Gotchas

### 1. continueOnFail Without Error Check
❌ **Wrong**: Error data flows through as if it's real data
```
HTTP Request (continueOnFail) → Transform → Database
// Error object gets written to database as a record
```

✅ **Correct**: Always check for errors
```
HTTP Request (continueOnFail) → IF (error?) → Handle Error / Continue
```

### 2. retryOnFail on Non-Idempotent Operations
❌ **Wrong**: Retry on a node that creates records
```
Create Order (retryOnFail: true)
// Timeout → Retry → Order may be created twice
```

✅ **Correct**: Only retry idempotent operations or use idempotency keys

### 3. No Error Workflow Set
❌ **Wrong**: Production workflow with no error workflow
```
// Failures are silent — nobody knows
```

✅ **Correct**: Always set errorWorkflow in production workflow settings

### 4. Too Many Retries on Rate-Limited APIs
❌ **Wrong**: maxTries: 5, waitBetweenTries: 100
```
// Hammers the API 5 times in 500ms — makes rate limiting worse
```

✅ **Correct**: Match retry timing to API rate limits
```
{ maxTries: 2, waitBetweenTries: 5000 }
```

---

## Summary

1. **continueOnFail** — node errors don't stop the workflow; always add IF check downstream
2. **retryOnFail** — automatic retries with fixed delay; max 5 tries
3. **onError: continueErrorOutput** — dedicated error branch (most powerful option)
4. **Error Workflow** — separate workflow for production error alerting
5. **Timeouts** — set per-node and per-workflow to prevent hanging
6. Combine retry + error output for maximum resilience

**Related Files**:
- [OPERATION_PATTERNS.md](OPERATION_PATTERNS.md) — Node configurations using error handling
- [CREDENTIAL_PATTERNS.md](CREDENTIAL_PATTERNS.md) — Auth failures and credential issues
- [DEPENDENCIES.md](DEPENDENCIES.md) — How error settings interact with other properties
