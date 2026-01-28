# Conditional Branching Pattern

**Use Case**: Route workflow execution along different paths based on data values, conditions, or business rules.

---

## Pattern Structure

```
Binary Branching:
  Trigger → IF (condition) → [True Path] → Action A
                           → [False Path] → Action B

Multi-Path Routing:
  Trigger → Switch (value)
              ├─ [Case 1] → Action A
              ├─ [Case 2] → Action B
              ├─ [Case 3] → Action C
              └─ [Default] → Fallback

Filter Pattern:
  Trigger → IF (condition) → [True Path] → Continue
                           → [False Path] → (nothing / stop)

Rejoin Pattern:
  Trigger → IF → [True] → Transform A ─┐
              → [False] → Transform B ──┤
                                        └→ Merge → Output
```

**Key Characteristic**: Data-driven routing — the path depends on the data, not the workflow structure.

---

## Core Components

### 1. IF Node (Binary Branching)

Routes items to one of two outputs: True or False.

```javascript
// IF node configuration
{
  conditions: {
    boolean: [
      {
        value1: "={{$json.status}}",
        operation: "equal",
        value2: "active"
      }
    ]
  }
}

// Multiple conditions (AND logic — all must be true)
{
  conditions: {
    boolean: [
      {
        value1: "={{$json.amount}}",
        operation: "largerEqual",
        value2: 100
      },
      {
        value1: "={{$json.currency}}",
        operation: "equal",
        value2: "USD"
      }
    ]
  }
}
```

**Available operations**:
- `equal`, `notEqual`
- `larger`, `largerEqual`, `smaller`, `smallerEqual`
- `contains`, `notContains`
- `startsWith`, `endsWith`
- `isEmpty`, `isNotEmpty`
- `regex`
- `exists`, `notExists`

### 2. Switch Node (Multi-Path Routing)

Routes items to one of many outputs based on value matching or rules:

```javascript
// Switch node: Value-based routing
{
  mode: "rules",
  dataType: "string",
  value1: "={{$json.type}}",
  rules: [
    { value2: "order", output: 0 },
    { value2: "refund", output: 1 },
    { value2: "inquiry", output: 2 }
  ],
  fallbackOutput: 3  // Default path
}

// Switch node: Expression-based routing (multiple conditions)
{
  mode: "rules",
  dataType: "number",
  value1: "={{$json.score}}",
  rules: [
    { operation: "largerEqual", value2: 90, output: 0 },   // Excellent
    { operation: "largerEqual", value2: 70, output: 1 },   // Good
    { operation: "largerEqual", value2: 50, output: 2 },   // Average
    { operation: "smaller", value2: 50, output: 3 }        // Poor
  ]
}
```

### 3. Merge Node (Rejoin Branches)

Combine data from multiple branches back together:

```javascript
// Merge node modes:

// Append — combine all items from both inputs
{ mode: "append" }

// Combine By Position — pair items 1:1
{ mode: "combineByPosition" }

// Combine By Fields — join on a shared field (like SQL JOIN)
{
  mode: "combineBySql",
  joinMode: "inner",        // inner, left, right, outer
  propertyName1: "id",      // Field from input 1
  propertyName2: "userId"   // Field from input 2
}

// Multiplex — create all combinations (cartesian product)
{ mode: "multiplex" }

// Choose Branch — pick one input based on which arrived
{ mode: "chooseBranch", output: "input1" }
```

### 4. Filter Node

Removes items that don't match a condition (unlike IF which routes them):

```javascript
// Filter: Keep only items where amount > 0
{
  conditions: {
    number: [
      {
        value1: "={{$json.amount}}",
        operation: "larger",
        value2: 0
      }
    ]
  }
}
```

**IF vs Filter**:
- **IF**: Routes ALL items to True or False — both paths are available
- **Filter**: Removes non-matching items — only matching items continue

### 5. Code Node for Complex Logic

When IF/Switch aren't enough:

```javascript
// Code node: Complex routing logic
const items = $input.all();
const highPriority = [];
const lowPriority = [];
const needsReview = [];

for (const item of items) {
  const data = item.json;

  if (data.amount > 10000 || data.flagged) {
    needsReview.push(item);
  } else if (data.priority === 'high' || data.deadline < Date.now()) {
    highPriority.push(item);
  } else {
    lowPriority.push(item);
  }
}

// Return to 3 different outputs
return [highPriority, lowPriority, needsReview];
```

---

## Common Use Cases

### 1. Event Type Routing
```
Webhook → Switch ($json.body.event)
    → [payment.completed] → Update Order → Send Receipt
    → [payment.failed] → Log Failure → Notify Customer
    → [subscription.created] → Provision Account → Welcome Email
    → [Default] → Log Unknown Event
```

### 2. Approval Threshold
```
Form Trigger → IF (amount > 5000?)
    → [True] → Manager Approval Flow
    → [False] → Auto-Approve → Process
```

### 3. Data Quality Routing
```
Trigger → Code (validate data)
    → Switch (validationResult)
        → [valid] → Process Normally
        → [fixable] → Auto-Fix → Process
        → [invalid] → Dead Letter Queue
```

### 4. Geographic Routing
```
Trigger → Switch ($json.country)
    → [US] → US Payment Processor
    → [EU] → EU Payment Processor (SEPA)
    → [UK] → UK Payment Processor
    → [Default] → International Processor
```

### 5. A/B Testing
```
Trigger → Code (hash user ID % 100)
    → IF (hash < 50?)
        → [True] → Variant A (new flow)
        → [False] → Variant B (control)
    → Merge → Log Result
```

### 6. Priority Queue Processing
```
Schedule → Fetch Tasks → Switch (priority)
    → [critical] → Process Immediately → Alert Team
    → [high] → Process Next → Log
    → [normal] → Queue for Batch → Process in Batch
    → [low] → Queue for Off-Peak
```

### 7. Content Type Handling
```
Webhook → Switch ($json.headers['content-type'])
    → [application/json] → Parse JSON
    → [text/csv] → Parse CSV (Spreadsheet File)
    → [text/xml] → Parse XML (Code node)
    → [Default] → Reject (400 Bad Request)
```

---

## Advanced Branching Techniques

### Nested Conditions

When you need multi-level decisions:

```
Trigger → IF (user.type == 'premium'?)
    → [True] → Switch (request.type)
        → [download] → Allow (no limit)
        → [api_call] → Allow (high rate limit)
    → [False] → Switch (request.type)
        → [download] → IF (under daily limit?) → Allow / Deny
        → [api_call] → IF (under rate limit?) → Allow / Deny
```

**Tip**: If nesting gets deeper than 2 levels, use a Code node instead for clarity.

### Data-Driven Routing (Lookup Table)

Instead of hardcoding conditions, use a lookup:

```javascript
// Code node: Route based on configuration
const routingTable = {
  'signup': { output: 0, handler: 'onboarding' },
  'purchase': { output: 1, handler: 'billing' },
  'support': { output: 2, handler: 'helpdesk' },
  'feedback': { output: 3, handler: 'product' }
};

const items = $input.all();
const outputs = [[], [], [], [], []]; // 4 routes + 1 default

for (const item of items) {
  const route = routingTable[item.json.type];
  if (route) {
    outputs[route.output].push(item);
  } else {
    outputs[4].push(item); // Default
  }
}

return outputs;
```

### Conditional Field Mapping

Different transformations based on source:

```javascript
// Code node: Transform based on source system
const item = $input.first().json;

let normalized;
switch (item.source) {
  case 'shopify':
    normalized = {
      email: item.customer.email,
      name: `${item.customer.first_name} ${item.customer.last_name}`,
      total: item.total_price
    };
    break;
  case 'woocommerce':
    normalized = {
      email: item.billing.email,
      name: `${item.billing.first_name} ${item.billing.last_name}`,
      total: item.total
    };
    break;
  case 'stripe':
    normalized = {
      email: item.customer_email,
      name: item.customer_name,
      total: item.amount / 100
    };
    break;
  default:
    normalized = { email: item.email, name: item.name, total: item.amount };
}

return [{ json: normalized }];
```

---

## Merging Branches Back Together

### When to Merge

- When branches diverge but need the same downstream processing
- When you need to combine results from parallel operations
- When you need to compare results from different branches

### Merge Modes Explained

```
                    ┌─ Branch A (3 items) ─┐
Trigger → IF ──────┤                       ├─ Merge → Output
                    └─ Branch B (2 items) ─┘

Append mode:      → 5 items (all items from both branches)
Combine Position: → 2 items (paired: A1+B1, A2+B2, A3 dropped)
Choose Branch:    → Items from whichever branch has data
```

### Wait for Both Branches

If both branches always execute (parallel processing, not conditional):

```javascript
// Merge node with "Wait for Both" approach
{
  mode: "append",
  // The Merge node naturally waits for both inputs
  // before producing output
}
```

**Important**: If only ONE branch executes (because of IF), the Merge node must be configured to handle this. Use "Choose Branch" mode or set "Always Output Data" on the Merge node.

---

## Performance Considerations

### 1. Early Exit / Short Circuit
- Put the most likely condition first to skip unnecessary processing
- Use IF to bail out early for invalid data

```
Trigger → IF (data valid?)
    → [False] → Stop and Error / Return early
    → [True] → Continue expensive processing
```

### 2. Avoid Unnecessary Branches
- If only one branch does anything, use Filter instead of IF
- IF with an empty False path = Filter

### 3. Batch Routing
- Route entire batches, not individual items, when possible
- Use Code node with multiple outputs for bulk routing

### 4. Keep Branches Short
- Long parallel branches increase execution time and memory
- Consider sub-workflows for complex branch logic

---

## Common Gotchas

### 1. IF Node Passes All Items
❌ **Wrong**: Expecting IF to filter items like a database WHERE clause
```
// IF checks each item individually, but ALL items flow through
// Items matching → True output, non-matching → False output
```

✅ **Correct**: Understand that IF is a router, not a filter
```
// Use Filter node if you want to discard non-matching items
// Use IF node if you want to handle both matching and non-matching items
```

### 2. Merge Node Only Gets One Branch
❌ **Wrong**: Using Merge after IF, but only one branch has data
```
IF → [True] → Transform → Merge → ... (hangs waiting for False input)
  → [False] → (nothing)
```

✅ **Correct**: Use "Always Output Data" setting on both branches, or use "Choose Branch" merge mode
```
IF → [True] → Transform → Merge (Choose Branch mode) → ...
  → [False] → NoOp (Always Output Data: true) →┘
```

### 3. Switch Fallthrough
❌ **Wrong**: Expecting Switch to evaluate all rules (like multiple IF checks)
```
// Switch stops at the FIRST matching rule
// If you need multiple matches, use Code node with multiple outputs
```

✅ **Correct**: Order Switch rules from most specific to least specific
```
Rules: [specific match first] → [broader match] → [broadest] → [fallback]
```

### 4. Expression Type Mismatch
❌ **Wrong**: Comparing string to number in IF
```
value1: "={{$json.count}}"  // Returns string "5"
operation: "larger"
value2: 3                    // Number 3
// String "5" compared to number 3 — may behave unexpectedly
```

✅ **Correct**: Ensure types match
```
value1: "={{Number($json.count)}}"  // Explicitly convert to number
operation: "larger"
value2: 3
```

### 5. Empty Data After Branch
❌ **Wrong**: Assuming data exists after conditional processing
```
IF → [True] → Process (some items) → Continue
// But what if NO items matched? Continue receives empty data
```

✅ **Correct**: Handle empty data case
```
IF → [True] → Process → IF (has results?) → Continue
                       → [No results] → Skip/Log
```

---

## Real Template Examples

**Conditional Processing**:
- Search: `search_templates({ query: "if condition routing" })`
- Common patterns: Form data → IF validation → Process or Reject

**Multi-Path Workflows**:
- Search: `search_templates({ query: "switch routing" })`
- Common patterns: Webhook event type → Switch → Handler per type

**Data Filtering**:
- Search: `search_templates({ query: "filter data" })`
- Common patterns: Fetch data → Filter valid → Process

---

## Checklist

### Planning Phase
- [ ] Map all possible paths / outcomes
- [ ] Identify condition type: binary (IF) vs multi-path (Switch) vs filter
- [ ] Plan what happens on each branch
- [ ] Determine if branches need to rejoin (Merge)
- [ ] Handle edge cases: empty data, unexpected values, null fields

### Implementation Phase
- [ ] Choose correct node: IF, Switch, Filter, or Code
- [ ] Configure conditions with correct data types
- [ ] Add processing nodes on each branch
- [ ] Add Merge node if branches need to rejoin
- [ ] Handle "no match" / default / fallback path
- [ ] Set "Always Output Data" where needed

### Testing Phase
- [ ] Test each branch with matching data
- [ ] Test the default/fallback path
- [ ] Test with empty input data
- [ ] Test with null/undefined fields in conditions
- [ ] Verify Merge node receives data from correct branches

### Deployment Phase
- [ ] Verify all branches lead to a terminal node or merge
- [ ] Confirm no "dead end" branches that hang
- [ ] Document routing logic (use notes on IF/Switch nodes)
- [ ] Monitor execution paths to verify expected distribution

---

## Summary

**Key Points**:
1. **IF** for binary (yes/no) decisions — routes all items to True or False
2. **Switch** for multi-path routing — first matching rule wins
3. **Filter** to remove items — unlike IF, discarded items are gone
4. **Merge** to rejoin branches — choose the right mode (append, combine, choose)
5. **Code node** for complex routing logic — multiple outputs for flexible routing
6. Always handle the **default/fallback** case
7. Watch for **type mismatches** in conditions — explicitly cast when needed

**Related Files**:
- [error_handling_retry.md](error_handling_retry.md) — Error-based branching
- [webhook_processing.md](webhook_processing.md) — Webhook event type routing
- [data_transformation_pipelines.md](data_transformation_pipelines.md) — Transform + route patterns
- [human_in_the_loop.md](human_in_the_loop.md) — Approval-based branching
