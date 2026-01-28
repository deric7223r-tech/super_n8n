# Error Handling & Retry Pattern

**Use Case**: Build resilient workflows that gracefully handle failures, retry transient errors, and alert on persistent problems.

---

## Pattern Structure

```
Main Workflow:
  Trigger → [Node A] → [Node B] → [Node C] → Output
                │           │           │
                └───────────┴───────────┘
                            │
                    [Error Trigger]
                            │
                ┌───────────┼───────────┐
                │           │           │
           [Log Error]  [Alert]   [Dead Letter]

Retry Sub-Pattern:
  Node → [Failed?] → [Wait/Backoff] → [Retry] → [Max Retries?] → [Fail]
              │                                        │
              └── [Success] ──────────────────────────→ Continue
```

**Key Characteristic**: Every failure is caught, logged, and handled — no silent failures.

---

## Core Components

### 1. Error Trigger Workflow

A **separate workflow** that catches errors from other workflows.

```
Error Trigger → Set (extract error details) → IF (severity check) → Alert
```

The Error Trigger node receives:
```javascript
{
  execution: {
    id: "12345",
    url: "https://n8n.example.com/execution/12345",
    retryOf: null,
    error: {
      message: "404 - Not Found",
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

### 2. Per-Node Error Handling (continueOnFail)

Enable `continueOnFail` on individual nodes to prevent workflow-level failure:

```javascript
// Node settings
{
  continueOnFail: true,
  // When node fails, output includes error info:
  // $json.error = true
  // $json.error.message = "Error description"
}
```

Then check downstream:
```javascript
// IF node after the risky node
{
  conditions: {
    boolean: [
      {
        value1: "={{$json.error}}",
        value2: true
      }
    ]
  }
}
```

### 3. Retry Logic with Backoff

Using a Code node + Loop to retry with exponential backoff:

```javascript
// Code node: Retry Controller
const maxRetries = 3;
const attempt = $input.first().json.attempt || 0;

if (attempt >= maxRetries) {
  // Max retries reached — send to dead letter
  return [{
    json: {
      status: 'failed',
      attempt,
      error: $input.first().json.lastError,
      originalData: $input.first().json.originalData
    }
  }];
}

// Calculate exponential backoff: 1s, 2s, 4s
const waitMs = Math.pow(2, attempt) * 1000;

return [{
  json: {
    attempt: attempt + 1,
    waitMs,
    originalData: $input.first().json.originalData || $input.first().json
  }
}];
```

### 4. Circuit Breaker

Prevent cascading failures by stopping calls to a failing service:

```javascript
// Code node: Circuit Breaker Check
const failureThreshold = 5;
const resetTimeMs = 60000; // 1 minute

// Read state from static data
const state = $getWorkflowStaticData('global');
const failures = state.circuitFailures || 0;
const lastFailure = state.lastFailureTime || 0;
const now = Date.now();

// Check if circuit should reset
if (failures >= failureThreshold) {
  if (now - lastFailure > resetTimeMs) {
    // Reset circuit — try again
    state.circuitFailures = 0;
    return [{ json: { circuitOpen: false, message: 'Circuit reset, retrying' } }];
  }
  // Circuit is open — skip the call
  return [{ json: { circuitOpen: true, message: 'Circuit open, skipping call' } }];
}

return [{ json: { circuitOpen: false, failures } }];
```

### 5. Dead Letter Queue

Store failed items for later investigation or reprocessing:

```javascript
// After max retries exhausted, write to dead letter storage
// Option A: Database table
{
  operation: "insert",
  table: "dead_letter_queue",
  columns: "workflow_id, execution_id, node_name, error_message, input_data, created_at",
  values: "={{$json.workflowId}}, ={{$json.executionId}}, ={{$json.nodeName}}, ={{$json.error}}, ={{JSON.stringify($json.originalData)}}, ={{$now.toISO()}}"
}

// Option B: Google Sheets (simpler)
{
  operation: "append",
  sheetId: "your-sheet-id",
  values: {
    timestamp: "={{$now.toISO()}}",
    workflow: "={{$json.workflowName}}",
    error: "={{$json.error}}",
    data: "={{JSON.stringify($json.originalData)}}"
  }
}
```

---

## Common Use Cases

### 1. API Call with Retry
```
Schedule → HTTP Request (continueOnFail) → IF (error?)
    → [True] → Code (retry logic) → Wait → HTTP Request (retry)
    → [False] → Process Response → Output
```

### 2. Webhook with Error Response
```
Webhook → Try Process
    → [Success] → Webhook Response (200)
    → [Fail] → Webhook Response (500, error message)
```

### 3. Batch Processing with Partial Failure
```
Trigger → Split In Batches → Process (continueOnFail)
    → IF (error?)
        → [True] → Append to error list
        → [False] → Append to success list
    → Loop → Merge results → Report (X succeeded, Y failed)
```

### 4. Multi-Step with Rollback
```
Trigger → Step 1 (create record) → Step 2 (update related) → Step 3 (notify)
    → [Step 2 fails] → Rollback Step 1 (delete record) → Alert
```

### 5. Monitoring with Alerts
```
Error Trigger → Set (format error) → Switch (severity)
    → [Critical] → Slack + Email + PagerDuty
    → [Warning] → Slack only
    → [Info] → Log only
```

### 6. Graceful Degradation
```
Trigger → HTTP Request (primary API, continueOnFail)
    → IF (error?)
        → [True] → HTTP Request (fallback API)
        → [False] → Continue with primary data
    → Transform → Output
```

### 7. Idempotent Retry
```
Trigger → Code (generate idempotency key)
    → HTTP Request (with Idempotency-Key header, continueOnFail)
    → IF (error? && retryable?)
        → [True] → Wait (backoff) → Loop back to HTTP Request
        → [False, error] → Dead Letter
        → [False, success] → Continue
```

---

## Error Types and Strategies

### Transient Errors (RETRY)

Errors that may succeed on retry:

| Error | Strategy |
|-------|----------|
| 429 Too Many Requests | Retry with backoff, respect Retry-After header |
| 500 Internal Server Error | Retry 2-3 times with exponential backoff |
| 502/503/504 Gateway errors | Retry with increasing delays |
| ECONNRESET / ETIMEDOUT | Retry after short delay |
| Rate limit exceeded | Retry after cooldown period |

```javascript
// Code node: Check if error is retryable
const error = $input.first().json;
const retryableStatuses = [429, 500, 502, 503, 504];
const retryableMessages = ['ECONNRESET', 'ETIMEDOUT', 'ECONNREFUSED', 'rate limit'];

const statusRetryable = retryableStatuses.includes(error.statusCode);
const messageRetryable = retryableMessages.some(msg =>
  (error.message || '').toLowerCase().includes(msg.toLowerCase())
);

return [{
  json: {
    retryable: statusRetryable || messageRetryable,
    ...error
  }
}];
```

### Permanent Errors (DON'T RETRY)

| Error | Strategy |
|-------|----------|
| 400 Bad Request | Fix input data, send to dead letter |
| 401 Unauthorized | Alert — credentials need refresh |
| 403 Forbidden | Alert — permissions issue |
| 404 Not Found | Log and skip, or alert |
| 422 Unprocessable | Fix data format, send to dead letter |

### Data Errors (TRANSFORM AND RETRY)

| Error | Strategy |
|-------|----------|
| Missing required field | Apply default value or skip item |
| Wrong data type | Cast/convert and retry |
| Duplicate key | Upsert instead of insert |

---

## Error Handling Patterns

### Pattern 1: Try-Catch at Workflow Level

```
Main Workflow (Production):
  Trigger → Node A → Node B → Node C → Success Output

Error Handler Workflow:
  Error Trigger → Extract Error Info → Log to DB → Slack Alert
```

**Setup**: In workflow settings, set "Error Workflow" to point to the error handler workflow.

### Pattern 2: Inline Try-Catch per Node

```
Trigger → HTTP Request (continueOnFail: true)
    → IF ($json.error exists?)
        → [True] → Handle Error (log, alert, fallback)
        → [False] → Process Success
```

**Best for**: When you need different handling per node.

### Pattern 3: Retry Loop

```
Trigger → Set (attempt=0) → HTTP Request (continueOnFail: true)
    → IF (success?)
        → [True] → Continue workflow
        → [False] → Code (increment attempt, calc backoff)
            → IF (max retries?)
                → [True] → Dead Letter / Alert
                → [False] → Wait (backoff delay) → Loop to HTTP Request
```

### Pattern 4: Fallback Chain

```
Trigger → Primary Service (continueOnFail: true)
    → IF (failed?)
        → [True] → Secondary Service (continueOnFail: true)
            → IF (failed?)
                → [True] → Tertiary/Cache (continueOnFail: true)
                    → IF (failed?)
                        → [True] → Return default/error
                        → [False] → Continue
                → [False] → Continue
        → [False] → Continue
```

---

## Wait Node for Backoff

The Wait node can introduce delays between retries:

```javascript
// Wait node configuration
{
  resume: "timeInterval",
  amount: "={{$json.waitMs / 1000}}", // Convert ms to seconds
  unit: "seconds"
}

// Or fixed intervals:
{
  resume: "timeInterval",
  amount: 5,
  unit: "seconds"
}
```

---

## Alerting Strategies

### Slack Alert on Failure

```javascript
// Set node: Format error for Slack
{
  channel: "#workflow-alerts",
  text: "",
  attachments: [
    {
      color: "danger",
      title: "Workflow Failed: ={{$json.workflow.name}}",
      fields: [
        { title: "Error", value: "={{$json.execution.error.message}}", short: false },
        { title: "Node", value: "={{$json.execution.lastNodeExecuted}}", short: true },
        { title: "Execution", value: "<={{$json.execution.url}}|View>", short: true }
      ],
      ts: "={{Math.floor(Date.now() / 1000)}}"
    }
  ]
}
```

### Email Alert with Details

```javascript
// Send Email node
{
  to: "ops-team@company.com",
  subject: "⚠️ Workflow Failed: ={{$json.workflow.name}}",
  html: `
    <h2>Workflow Execution Failed</h2>
    <p><strong>Workflow:</strong> ={{$json.workflow.name}}</p>
    <p><strong>Error:</strong> ={{$json.execution.error.message}}</p>
    <p><strong>Node:</strong> ={{$json.execution.lastNodeExecuted}}</p>
    <p><a href="={{$json.execution.url}}">View Execution</a></p>
  `
}
```

---

## Performance Considerations

### 1. Retry Budget
- Set a maximum total retry time (e.g., 5 minutes) not just max attempts
- Avoid infinite retry loops — always have a hard stop

### 2. Backoff Strategy
- **Linear**: 1s, 2s, 3s — simple but can overwhelm recovering services
- **Exponential**: 1s, 2s, 4s, 8s — preferred for API calls
- **Exponential with jitter**: Add random delay to prevent thundering herd

```javascript
// Exponential backoff with jitter
const baseDelay = 1000; // 1 second
const attempt = $json.attempt;
const exponentialDelay = Math.pow(2, attempt) * baseDelay;
const jitter = Math.random() * baseDelay;
const waitMs = exponentialDelay + jitter;
```

### 3. Selective Retry
- Only retry operations that are idempotent (safe to repeat)
- For non-idempotent operations (e.g., sending an email), use idempotency keys or skip retry

### 4. Error Aggregation
- Don't send an alert for every single failure in a batch
- Aggregate errors and send a summary:

```javascript
// Code node: Aggregate errors
const items = $input.all();
const errors = items.filter(item => item.json.error);
const successes = items.filter(item => !item.json.error);

return [{
  json: {
    totalProcessed: items.length,
    succeeded: successes.length,
    failed: errors.length,
    errors: errors.map(e => ({
      message: e.json.error.message,
      data: e.json.originalData
    }))
  }
}];
```

---

## Common Gotchas

### 1. Silent Failures with continueOnFail
❌ **Wrong**: Enable `continueOnFail` without checking for errors downstream
```
HTTP Request (continueOnFail) → Transform → Output
// Error data silently flows through as if it were real data
```

✅ **Correct**: Always add an IF check after continueOnFail nodes
```
HTTP Request (continueOnFail) → IF ($json.error?)
    → [True] → Handle Error
    → [False] → Transform → Output
```

### 2. Retry Without Backoff
❌ **Wrong**: Immediate retries hammering a failing service
```
HTTP Request → [Fail] → Retry immediately → [Fail] → Retry immediately
```

✅ **Correct**: Exponential backoff between retries
```
HTTP Request → [Fail] → Wait 1s → Retry → [Fail] → Wait 2s → Retry → [Fail] → Wait 4s → Dead Letter
```

### 3. No Maximum Retry Limit
❌ **Wrong**: Retry forever until success
```
Loop → HTTP Request → [Fail] → Loop (infinite)
```

✅ **Correct**: Set a maximum retry count
```
Loop → IF (attempt < 3?) → HTTP Request → [Fail] → Increment attempt → Loop
                         → Dead Letter Queue
```

### 4. Retrying Non-Idempotent Operations
❌ **Wrong**: Retrying a payment charge
```
Charge Customer → [Fail: timeout] → Retry → Customer charged twice!
```

✅ **Correct**: Use idempotency key
```
Generate Idempotency Key → Charge Customer (with key) → [Fail] → Retry (same key) → Only charged once
```

### 5. Error Trigger Not Configured
❌ **Wrong**: Workflow has no error workflow set — failures are silent

✅ **Correct**: Every production workflow has an Error Workflow set in Settings

### 6. Catching All Errors the Same Way
❌ **Wrong**: Same handling for 400 (bad data) and 500 (server error)

✅ **Correct**: Check status code and handle differently
```
IF (statusCode >= 500?) → Retry with backoff
IF (statusCode == 429?) → Wait for Retry-After header
IF (statusCode >= 400?) → Dead letter (data problem)
```

---

## Real Template Examples

**Error Handling Basics**:
- Search: `search_templates({ query: "error handling" })`
- Common patterns: Error Trigger → Slack notification

**Retry Workflows**:
- Search: `search_templates({ query: "retry" })`
- Common patterns: Loop + Wait + HTTP Request

**Monitoring**:
- Search: `search_templates({ query: "monitoring alert" })`
- Common patterns: Schedule → Check → Alert

---

## Checklist

### Planning Phase
- [ ] Identify which nodes can fail (external calls, database writes)
- [ ] Classify errors: transient vs permanent
- [ ] Decide retry strategy per node (retry count, backoff type)
- [ ] Plan alerting (who gets notified, how)
- [ ] Design dead letter strategy (where do failed items go)

### Implementation Phase
- [ ] Create Error Trigger workflow for production alerts
- [ ] Set Error Workflow in workflow settings
- [ ] Enable `continueOnFail` on nodes that may fail
- [ ] Add IF checks after every `continueOnFail` node
- [ ] Implement retry logic with backoff for transient errors
- [ ] Add dead letter queue for exhausted retries
- [ ] Configure alerting (Slack, email, etc.)

### Testing Phase
- [ ] Test with simulated failures (wrong URL, bad credentials)
- [ ] Verify retry logic triggers correctly
- [ ] Confirm alerts fire on failure
- [ ] Test dead letter queue receives failed items
- [ ] Test with empty/malformed input data
- [ ] Verify circuit breaker opens and resets

### Deployment Phase
- [ ] Confirm Error Workflow is active
- [ ] Verify alert channels are configured
- [ ] Monitor first executions for unexpected errors
- [ ] Document error handling strategy for the workflow

---

## Summary

**Key Points**:
1. **Every production workflow** needs an Error Workflow configured
2. **continueOnFail** requires an IF check downstream — never use it alone
3. **Retry transient errors** (5xx, timeouts) with exponential backoff
4. **Don't retry permanent errors** (4xx) — send to dead letter queue
5. **Set maximum retries** — never retry infinitely
6. **Alert the right people** — critical errors → immediate notification
7. **Aggregate batch errors** — don't flood alerts for every failed item

**Related Files**:
- [webhook_processing.md](webhook_processing.md) — Webhook error responses
- [http_api_integration.md](http_api_integration.md) — API retry and rate limiting
- [database_operations.md](database_operations.md) — Transaction rollback patterns
- [scheduled_tasks.md](scheduled_tasks.md) — Scheduled task failure monitoring
- [conditional_branching.md](conditional_branching.md) — IF/Switch for error routing
