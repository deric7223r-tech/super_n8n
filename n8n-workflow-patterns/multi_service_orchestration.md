# Multi-Service Orchestration Pattern

**Use Case**: Coordinate work across multiple services, APIs, or systems — fan-out to process in parallel, fan-in to aggregate results.

---

## Pattern Structure

```
Fan-Out / Fan-In:
  Trigger → Split Work
              ├─ Service A ─┐
              ├─ Service B ──┤→ Merge → Aggregate → Output
              └─ Service C ─┘

Sequential Chain:
  Trigger → Service A → Enrich with B → Write to C → Notify via D

Scatter-Gather:
  Trigger → Broadcast to N services (parallel)
      → Wait for all responses
      → Compare / Merge results → Output

Saga (Distributed Transaction):
  Trigger → Step 1 (Service A) → Step 2 (Service B) → Step 3 (Service C)
      → [Step 2 Fails] → Compensate Step 1 (rollback A) → Alert
```

**Key Characteristic**: Multiple external systems participate in a single workflow — coordination, timing, and partial failure are the main challenges.

---

## Core Components

### 1. Fan-Out (Parallel Branches)

Using workflow branching to call multiple services simultaneously:

```
Trigger → [Branch 1: HTTP Request → Service A]
       → [Branch 2: HTTP Request → Service B]
       → [Branch 3: HTTP Request → Service C]
```

Each branch runs independently. n8n executes connected branches in parallel when they share the same trigger output.

```javascript
// Branch 1: Get user profile
{
  method: "GET",
  url: "https://api.crm.com/users/={{$json.userId}}",
  authentication: "predefinedCredentialType"
}

// Branch 2: Get order history
{
  method: "GET",
  url: "https://api.orders.com/users/={{$json.userId}}/orders",
  authentication: "predefinedCredentialType"
}

// Branch 3: Get support tickets
{
  method: "GET",
  url: "https://api.support.com/tickets?user_id={{$json.userId}}",
  authentication: "predefinedCredentialType"
}
```

### 2. Fan-In (Merge Results)

Combine parallel results with the Merge node:

```javascript
// Merge node: Combine by position (pairs results from each branch)
{
  mode: "combineByPosition"
  // Input 1 item 0 + Input 2 item 0 → combined item 0
}

// Merge node: Append all (stack all results)
{
  mode: "append"
  // All items from both inputs in sequence
}

// For 3+ branches: chain Merge nodes
// Merge(branch1, branch2) → Merge(result, branch3)
```

### 3. Aggregation

Combine data from multiple services into a unified response:

```javascript
// Code node: Aggregate results from multiple services
const profile = $node['Get Profile'].json;
const orders = $node['Get Orders'].json;
const tickets = $node['Get Tickets'].json;

return [{
  json: {
    userId: profile.id,
    name: profile.name,
    email: profile.email,
    orderCount: orders.data.length,
    totalSpent: orders.data.reduce((sum, o) => sum + o.amount, 0),
    openTickets: tickets.data.filter(t => t.status === 'open').length,
    lastOrderDate: orders.data[0]?.created_at || null,
    customerScore: calculateScore(profile, orders, tickets)
  }
}];

function calculateScore(profile, orders, tickets) {
  let score = 50;
  score += Math.min(orders.data.length * 5, 30); // Up to +30 for orders
  score -= tickets.data.filter(t => t.status === 'open').length * 5; // -5 per open ticket
  return Math.max(0, Math.min(100, score));
}
```

### 4. Sequential Service Chain

When services depend on each other:

```
Trigger → Service A (get user) → Service B (enrich with credit score, using user.ssn)
    → Service C (create account, using user + score) → Service D (send welcome email)
```

```javascript
// Step 1: Get user from CRM
{
  method: "GET",
  url: "https://crm.com/api/users/={{$json.userId}}"
}

// Step 2: Enrich with external data (depends on step 1)
{
  method: "POST",
  url: "https://enrichment-api.com/lookup",
  body: {
    email: "={{$json.email}}",       // From step 1
    company: "={{$json.company}}"    // From step 1
  }
}

// Step 3: Write enriched record (depends on steps 1+2)
{
  method: "POST",
  url: "https://data-warehouse.com/api/customers",
  body: {
    name: "={{$node['Get User'].json.name}}",
    email: "={{$node['Get User'].json.email}}",
    companySize: "={{$node['Enrich'].json.company_size}}",
    industry: "={{$node['Enrich'].json.industry}}"
  }
}
```

### 5. Saga Pattern (Distributed Transactions)

When you need all-or-nothing across multiple services:

```javascript
// Code node: Saga Coordinator
// Track completed steps for rollback
const sagaLog = [];

try {
  // Step 1: Reserve inventory
  // (done by previous node)
  sagaLog.push({ step: 'inventory', action: 'reserved', id: $json.reservationId });

  return [{
    json: {
      sagaLog,
      proceed: true,
      reservationId: $json.reservationId
    }
  }];
} catch (error) {
  return [{
    json: {
      sagaLog,
      proceed: false,
      error: error.message
    }
  }];
}
```

```javascript
// Code node: Saga Compensator (rollback on failure)
const sagaLog = $json.sagaLog;

// Reverse the completed steps
const compensations = sagaLog.reverse().map(step => {
  switch (step.step) {
    case 'inventory':
      return { action: 'release_inventory', id: step.id };
    case 'payment':
      return { action: 'refund_payment', id: step.id };
    case 'shipping':
      return { action: 'cancel_shipment', id: step.id };
    default:
      return { action: 'manual_review', step };
  }
});

return compensations.map(c => ({ json: c }));
```

---

## Common Use Cases

### 1. Customer 360 View
```
Webhook (get customer) → [Parallel branches]:
    ├─ CRM API (profile)
    ├─ Orders API (purchase history)
    ├─ Support API (tickets)
    └─ Analytics API (behavior data)
    → Merge All → Code (build unified profile) → Response
```

### 2. Multi-Channel Notification
```
Trigger (event) → Code (determine channels)
    ├─ Slack (post to channel)
    ├─ Email (send notification)
    ├─ SMS (Twilio, if urgent)
    └─ Discord (webhook, if applicable)
    → Merge → Log (notification sent to X channels)
```

### 3. Order Fulfillment Pipeline
```
Webhook (new order)
    → Inventory Service (check stock) → IF (in stock?)
        → [True] → Payment Service (charge)
            → IF (payment ok?)
                → [True] → Shipping Service (create label) → Email (confirmation)
                → [False] → Inventory Service (release) → Email (payment failed)
        → [False] → Email (out of stock) → Backorder Queue
```

### 4. Data Enrichment Pipeline
```
Trigger (new lead) → Clearbit (company data)
    → LinkedIn API (profile data) → FullContact (social profiles)
    → Code (merge all enrichments) → CRM (update lead record)
    → Slack (notify sales team)
```

### 5. Cross-Platform Content Publishing
```
Trigger (new blog post)
    ├─ WordPress (publish article)
    ├─ Twitter/X (post summary + link)
    ├─ LinkedIn (share post)
    ├─ Newsletter (queue for next digest)
    └─ Discord (announce in channel)
    → Merge → Google Sheets (log published)
```

### 6. Price Comparison / Aggregation
```
Schedule → Product List → Split In Batches
    ├─ Supplier A API (get price)
    ├─ Supplier B API (get price)
    └─ Supplier C API (get price)
    → Merge → Code (find best price per product)
    → IF (price changed?) → Update Database → Alert
```

### 7. Multi-Step Approval Workflow
```
Form Trigger (request) → Manager Service (get manager)
    → Slack (ask manager for approval) → Wait (for response)
    → IF (approved?)
        → [True] → Finance Service (create PO) → Vendor API (place order)
        → [False] → Email (rejected notification)
```

---

## Coordination Patterns

### Parallel with Timeout

Handle slow services that might hang:

```javascript
// Use HTTP Request with timeout
{
  method: "GET",
  url: "https://slow-service.com/api/data",
  timeout: 10000, // 10 second timeout
  options: {
    continueOnFail: true
  }
}

// After the request, check if it timed out:
// IF ($json.error?) → Use fallback/cached data
```

### Wait for Slowest

When you need ALL results before continuing:

```
Trigger → [Branch 1: Fast API (100ms)] ──────┐
       → [Branch 2: Medium API (2s)] ─────────┤→ Merge → Process
       → [Branch 3: Slow API (10s)] ──────────┘
```

The Merge node naturally waits for all inputs. Total time = slowest branch.

### First Response Wins

When you need ANY result (e.g., redundant services):

```javascript
// Code node: Race multiple results
// Use with parallel branches + Merge (append mode)
const items = $input.all();

// Take the first non-error result
const winner = items.find(item => !item.json.error);

if (winner) {
  return [{ json: { ...winner.json, source: 'fastest_responder' } }];
}

// All failed
return [{ json: { error: true, message: 'All services failed' } }];
```

### Rate-Limited Orchestration

When calling rate-limited APIs in parallel:

```javascript
// Code node: Stagger requests to respect rate limits
const items = $input.all();
const batchSize = 5;    // Max concurrent requests
const delayMs = 1000;   // Delay between batches

const batches = [];
for (let i = 0; i < items.length; i += batchSize) {
  batches.push({
    json: {
      batch: items.slice(i, i + batchSize).map(item => item.json),
      batchIndex: Math.floor(i / batchSize),
      delayMs: Math.floor(i / batchSize) * delayMs
    }
  });
}

return batches;
```

---

## Error Handling in Orchestration

### Partial Failure Handling

When some services fail but others succeed:

```javascript
// Code node: Collect results with error tracking
const results = {
  profile: null,
  orders: null,
  tickets: null,
  errors: []
};

// Check each service result
try {
  results.profile = $node['Get Profile'].json;
} catch (e) {
  results.errors.push({ service: 'profile', error: e.message });
}

try {
  results.orders = $node['Get Orders'].json;
} catch (e) {
  results.errors.push({ service: 'orders', error: e.message });
}

try {
  results.tickets = $node['Get Tickets'].json;
} catch (e) {
  results.errors.push({ service: 'tickets', error: e.message });
}

return [{
  json: {
    ...results,
    partial: results.errors.length > 0,
    availableServices: 3 - results.errors.length
  }
}];
```

### Compensating Transactions (Saga Rollback)

```
Step 1: Create Order → Step 2: Charge Payment → Step 3: Ship
    → [Step 3 Fails]
        → Compensate Step 2 (refund payment)
        → Compensate Step 1 (cancel order)
        → Alert Operations
```

```javascript
// Code node: Execute compensations in reverse order
const failedStep = $json.failedStep;
const completedSteps = $json.completedSteps; // [{step, resourceId}, ...]

// Build compensation actions in reverse
const compensations = [];
for (let i = completedSteps.length - 1; i >= 0; i--) {
  const step = completedSteps[i];
  compensations.push({
    json: {
      action: `compensate_${step.step}`,
      resourceId: step.resourceId,
      reason: `Rollback due to ${failedStep} failure`
    }
  });
}

return compensations;
// Each item routes to appropriate compensation HTTP Request
```

---

## Performance Considerations

### 1. Parallelize Independent Calls
- If Service B doesn't depend on Service A, call them in parallel
- Use separate branches from the same trigger node

### 2. Minimize Serial Dependencies
```
❌ Slow: A → B → C → D (total = A + B + C + D)
✅ Fast: A ─┬─ B ─┐
            └─ C ──┤→ D (total = A + max(B,C) + D)
```

### 3. Cache Shared Data
- If multiple branches need the same reference data, fetch it once before branching
- Use workflow static data for frequently-used lookups

```javascript
// Code node: Cache reference data
const staticData = $getWorkflowStaticData('global');
const cacheKey = 'exchangeRates';
const cacheMaxAge = 3600000; // 1 hour

if (!staticData[cacheKey] || Date.now() - staticData[`${cacheKey}_ts`] > cacheMaxAge) {
  // Cache miss or expired — will fetch fresh data
  return [{ json: { cacheMiss: true } }];
}

// Cache hit
return [{ json: { rates: staticData[cacheKey], cacheMiss: false } }];
```

### 4. Batch Calls When Possible
- Instead of N individual API calls, use batch endpoints
- Group items by service and make one call per service

### 5. Set Timeouts
- Always set HTTP Request timeouts for external services
- A hanging service shouldn't block the entire workflow

---

## Common Gotchas

### 1. Merge Node with Unequal Branches
❌ **Wrong**: Merge expects same number of items from both branches
```
Branch A → 5 items ─┐
Branch B → 3 items ──┤→ Merge (combineByPosition)
// Items 4 and 5 from Branch A are dropped!
```

✅ **Correct**: Use "append" mode or handle unequal counts
```
Merge (mode: "append") → All 8 items preserved
// Or use "combineBySql" to join on a key field
```

### 2. Branch Ordering Confusion
❌ **Wrong**: Assuming branches execute in visual top-to-bottom order
```
// n8n processes based on connections, not visual position
```

✅ **Correct**: Don't rely on branch execution order — use Merge to synchronize

### 3. Missing Data Between Branches
❌ **Wrong**: Referencing data from a parallel branch directly
```
// Branch A can't access $node['Branch B Node'].json during execution
// Branches run independently
```

✅ **Correct**: Merge branches first, then access combined data
```
Branch A → ─┐
Branch B → ──┤→ Merge → Code (now can access both results)
```

### 4. Fan-Out Without Fan-In
❌ **Wrong**: Parallel branches with no merge — workflow has multiple endpoints
```
Trigger → Branch A → Slack
       → Branch B → Email
       → Branch C → Database
// Hard to know if "everything succeeded"
```

✅ **Correct**: Merge results and report
```
Trigger → Branch A → Slack      ─┐
       → Branch B → Email       ──┤→ Merge → Report (all 3 done)
       → Branch C → Database    ─┘
```

### 5. Not Handling Partial Failures
❌ **Wrong**: If one of 3 services fails, the entire workflow fails
```
Branch A → Success ─┐
Branch B → FAIL ─────┤→ Merge → (never reached)
Branch C → Success ─┘
```

✅ **Correct**: Use `continueOnFail` on each branch + check results
```
Branch A (continueOnFail) ─┐
Branch B (continueOnFail) ──┤→ Merge → Code (check which succeeded/failed)
Branch C (continueOnFail) ─┘
```

### 6. Saga Without Compensation
❌ **Wrong**: Multi-step across services with no rollback plan
```
Create Order → Charge Card → Ship → [Ship fails]
// Order exists, card charged, but nothing ships
```

✅ **Correct**: Track completed steps and implement compensating actions
```
Create Order → Log step → Charge Card → Log step → Ship
    → [Fail] → Read log → Refund Card → Cancel Order → Alert
```

---

## Real Template Examples

**Multi-Service Integration**:
- Search: `search_templates({ query: "multi service integration" })`
- Common patterns: Webhook → multiple API calls → aggregate

**Data Enrichment**:
- Search: `search_templates({ query: "data enrichment" })`
- Common patterns: Trigger → enrich from multiple sources → store

**Cross-Platform Sync**:
- Search: `search_templates({ query: "cross platform sync" })`
- Common patterns: Source → transform → write to multiple destinations

---

## Checklist

### Planning Phase
- [ ] List all services/APIs involved
- [ ] Map dependencies between services (which depends on which)
- [ ] Identify which calls can run in parallel
- [ ] Plan the merge/aggregation strategy
- [ ] Define what happens on partial failure
- [ ] Assess rate limits for each service

### Implementation Phase
- [ ] Set up authentication/credentials for each service
- [ ] Build parallel branches for independent calls
- [ ] Build sequential chains for dependent calls
- [ ] Add Merge nodes to combine results
- [ ] Add aggregation logic (Code node)
- [ ] Enable `continueOnFail` on external service nodes
- [ ] Set HTTP Request timeouts
- [ ] Implement compensation/rollback for saga patterns

### Testing Phase
- [ ] Test with all services responding normally
- [ ] Test with one service failing
- [ ] Test with one service timing out
- [ ] Test with all services failing
- [ ] Verify merge produces correct combined output
- [ ] Test saga rollback/compensation flow
- [ ] Verify rate limiting is respected

### Deployment Phase
- [ ] Confirm all credentials are production-ready
- [ ] Set up monitoring for each external service call
- [ ] Configure Error Workflow for alerts
- [ ] Document service dependencies and data flow
- [ ] Plan for service outage scenarios

---

## Summary

**Key Points**:
1. **Parallelize independent calls** — use branches for fan-out
2. **Merge to fan-in** — choose the right merge mode for your data
3. **Handle partial failures** — `continueOnFail` + result checking
4. **Set timeouts** on all external HTTP calls
5. **Use the saga pattern** for distributed transactions — track steps, implement compensations
6. **Cache shared data** — don't fetch the same reference data in every branch
7. **Don't rely on branch order** — use Merge nodes to synchronize

**Related Files**:
- [error_handling_retry.md](error_handling_retry.md) — Error handling and retry patterns
- [http_api_integration.md](http_api_integration.md) — API call patterns
- [conditional_branching.md](conditional_branching.md) — Routing between branches
- [data_transformation_pipelines.md](data_transformation_pipelines.md) — Transform and aggregate data
- [human_in_the_loop.md](human_in_the_loop.md) — Approval steps in orchestration
