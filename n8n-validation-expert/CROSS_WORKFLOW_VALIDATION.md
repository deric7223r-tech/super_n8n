# Cross-Workflow Validation

**Purpose**: Validate Execute Workflow nodes, sub-workflow references, inter-workflow data passing, and cross-workflow dependency management.

---

## Execute Workflow Node

The Execute Workflow node allows workflows to call other workflows as sub-workflows.

```javascript
{
  type: "n8n-nodes-base.executeWorkflow",
  typeVersion: 1,
  parameters: {
    source: "database",
    workflowId: "abc123",
    // or
    source: "parameter",
    workflowJson: { ... }  // Embedded workflow JSON
  }
}
```

---

## Common Cross-Workflow Errors

### 1. Workflow Not Found

**Error**: `Workflow with ID 'abc123' not found`

**Causes**:
- Workflow was deleted
- Workflow ID changed (re-import)
- Workflow not shared with caller's user
- Environment mismatch (staging ID in production)

**Validation**:
```javascript
// Check if referenced workflow exists
if (source === "database") {
  const workflowExists = await checkWorkflowExists(workflowId);
  if (!workflowExists) {
    error: `Referenced workflow '${workflowId}' not found`;
  }
}
```

**Fix**:
1. Verify workflow ID is correct
2. Check workflow exists in target environment
3. Ensure proper sharing permissions

---

### 2. Input Data Mismatch

**Error**: Sub-workflow receives unexpected or missing data

**Cause**: Parent workflow passes data structure that sub-workflow doesn't expect.

**Example**:
```javascript
// Parent workflow passes
{ "customer": { "name": "John", "email": "john@example.com" } }

// Sub-workflow expects
{ "name": "John", "email": "john@example.com" }  // No wrapper!
```

**Validation**:
```
Warning: Data structure mismatch
Parent outputs: { customer: { name, email } }
Sub-workflow expects (first Set node): name, email at root

Consider: Add Set node to flatten data before Execute Workflow
```

**Fix**:
```javascript
// Option A: Flatten in parent before calling
Set Node: { name: "={{ $json.customer.name }}", email: "={{ $json.customer.email }}" }

// Option B: Update sub-workflow to expect nested data
Set Node: { name: "={{ $json.customer.name }}" }
```

---

### 3. Circular Workflow Calls

**Error**: `Maximum call depth exceeded` or execution hangs

**Cause**: Workflow A calls Workflow B, which calls Workflow A (directly or indirectly).

```
Workflow A → Execute Workflow B
Workflow B → Execute Workflow A  ← Circular!
```

**Validation**:
```
Error: Circular workflow dependency detected
Chain: WorkflowA → WorkflowB → WorkflowC → WorkflowA

This creates infinite recursion. Break the cycle by:
- Combining workflows
- Using webhooks instead of Execute Workflow
- Adding recursion limit/counter
```

**Detection algorithm**:
```javascript
function detectCircular(workflowId, visited = new Set()) {
  if (visited.has(workflowId)) {
    return true;  // Circular detected
  }
  visited.add(workflowId);

  const executeNodes = getExecuteWorkflowNodes(workflowId);
  for (const node of executeNodes) {
    if (detectCircular(node.workflowId, visited)) {
      return true;
    }
  }
  return false;
}
```

---

### 4. Mode Incompatibility

**Error**: Sub-workflow designed for one mode used in another

**Modes**:
- **Wait for sub-workflow**: Parent waits, receives output
- **Don't wait**: Fire-and-forget, no output returned

**Validation issues**:
```javascript
// Problem: Sub-workflow has no return data
// Parent expects: { result: "success" }
// Sub-workflow ends with: HTTP Request (response discarded)

Warning: Execute Workflow expects return data but sub-workflow
may not return structured output.
```

**Fix**: Ensure sub-workflow ends with a node that outputs the expected data.

---

### 5. Credentials Not Available

**Error**: `Credential 'X' not available in sub-workflow context`

**Cause**: Sub-workflow uses credentials not shared with the calling user/workflow.

**Validation**:
```
Warning: Sub-workflow uses credentials that may not be available:
- "Slack Production" (used in sub-workflow)
- Verify this credential is shared with all users who run the parent workflow
```

---

## Sub-Workflow Design Patterns

### Pattern 1: Utility Sub-Workflow

Reusable sub-workflow for common operations:

```
[Execute Workflow: "Format Customer Data"]
    Input: raw customer object
    Output: standardized customer format
```

**Validation checklist**:
- [ ] Input contract documented (expected fields)
- [ ] Output contract documented (returned fields)
- [ ] Error handling within sub-workflow
- [ ] No credentials required (or clearly documented)

### Pattern 2: Error Handler Sub-Workflow

Dedicated error handling:

```
[Execute Workflow: "Error Handler"]
    Input: error details, context
    Output: notification sent status
```

**Validation checklist**:
- [ ] Accepts standard error format
- [ ] Handles own errors gracefully (no infinite loops)
- [ ] Returns status for audit

### Pattern 3: Environment-Specific Sub-Workflow

Different sub-workflows per environment:

```javascript
// Parent workflow
{
  parameters: {
    source: "database",
    workflowId: "={{ $env.PAYMENT_PROCESSOR_WORKFLOW_ID }}"
  }
}

// Environments
// Production: PAYMENT_PROCESSOR_WORKFLOW_ID = "prod-123"
// Staging: PAYMENT_PROCESSOR_WORKFLOW_ID = "staging-456"
```

**Validation checklist**:
- [ ] Environment variable defined
- [ ] Both workflow IDs valid
- [ ] Sub-workflows have same interface

---

## Data Passing Validation

### Input Data Validation

```javascript
// Execute Workflow node - what gets passed
{
  mode: "each",      // Pass each item separately
  // or
  mode: "once",      // Pass all items as array
}

// Validation: Does sub-workflow handle both modes?
```

**Mode compatibility**:
| Parent Mode | Sub-Workflow Expects | Works? |
|-------------|---------------------|--------|
| `each` | Single item | ✅ |
| `each` | Array of items | ❌ (gets one at a time) |
| `once` | Single item | ❌ (gets array) |
| `once` | Array of items | ✅ |

### Output Data Validation

```javascript
// Sub-workflow output
// Last node returns: [{ result: "success", processedId: 123 }]

// Parent workflow continues with:
// $json = { result: "success", processedId: 123 }  // First item

// Validation: Is parent aware it only gets first item by default?
```

---

## Dependency Management

### Mapping Dependencies

Create dependency map of all workflows:

```
Workflow: Order Processing
├── Calls: Validate Inventory (sub-workflow)
├── Calls: Process Payment (sub-workflow)
│   └── Calls: Fraud Check (sub-workflow)
└── Calls: Send Confirmation (sub-workflow)
```

### Validation Checks

```javascript
// For each Execute Workflow node:
{
  check: "workflow_exists",
  check: "input_output_compatible",
  check: "no_circular_dependency",
  check: "credentials_available",
  check: "same_environment"
}
```

### Breaking Change Detection

When modifying sub-workflow:

```
Warning: This workflow is used as sub-workflow by:
- "Order Processing" (expects: orderId, customer)
- "Batch Processor" (expects: items[])

Changes that may break callers:
- Removing expected input fields
- Changing output structure
- Adding required credentials
```

---

## Error Handling in Sub-Workflows

### Sub-Workflow Error Propagation

```javascript
// Default: Errors in sub-workflow stop parent workflow

// Option A: Handle errors in sub-workflow
// Sub-workflow has its own error branches

// Option B: Let parent handle errors
// Parent's Execute Workflow node has continueOnFail
{
  name: "Execute Workflow",
  onError: "continueErrorOutput"
}
```

### Validation

```
Warning: Execute Workflow node has no error handling
If sub-workflow fails, parent workflow stops.

Options:
- Add error handling in sub-workflow
- Enable continueOnFail on Execute Workflow node
- Add error output branch to handle failures
```

---

## Version Compatibility

### Sub-Workflow Version Tracking

```javascript
// Add version metadata to sub-workflow
{
  meta: {
    version: "2.1",
    inputContract: {
      required: ["orderId", "customerId"],
      optional: ["priority"]
    },
    outputContract: {
      fields: ["status", "processedAt", "details"]
    }
  }
}
```

### Migration Validation

When upgrading sub-workflow:

```
Upgrade Check: "Process Payment" v1.0 → v2.0

Breaking changes:
- Input field "cardNumber" renamed to "paymentToken"
- Output field "transactionId" moved to "details.transactionId"

Affected workflows:
- Order Processing (uses cardNumber, transactionId)
  → Needs update before sub-workflow upgrade
```

---

## Testing Cross-Workflow Integration

### Test Checklist

1. **Unit test sub-workflow**
   - Test with expected input
   - Test with missing optional fields
   - Test error conditions

2. **Integration test parent + sub**
   - Test end-to-end flow
   - Test error propagation
   - Test timeout handling

3. **Validate data contracts**
   - Input matches expected structure
   - Output matches expected structure
   - Types are consistent

---

## Validation Summary Checklist

### Before Using Execute Workflow

- [ ] Sub-workflow exists and is accessible
- [ ] No circular dependencies
- [ ] Input data structure matches sub-workflow expectations
- [ ] Mode (each/once) is appropriate
- [ ] Credentials in sub-workflow are available

### Before Modifying Sub-Workflow

- [ ] Identify all calling workflows
- [ ] Document input/output changes
- [ ] Update callers if breaking changes
- [ ] Test all integrations

### Production Deployment

- [ ] Sub-workflow deployed before parent (if new)
- [ ] Environment-specific workflow IDs configured
- [ ] Error handling in place
- [ ] Monitoring for sub-workflow failures

---

## Error Messages Reference

| Message | Meaning | Fix |
|---------|---------|-----|
| `Workflow not found` | ID invalid or not accessible | Verify ID and permissions |
| `Maximum depth exceeded` | Circular or too deep nesting | Break circular dependency |
| `Input data undefined` | No data passed to sub-workflow | Check data flow to Execute node |
| `Credential not available` | Sub-workflow credential issue | Share credential or remove |
| `Timeout waiting for workflow` | Sub-workflow took too long | Add timeout handling |
| `Sub-workflow returned error` | Error in sub-workflow | Check sub-workflow logs |

---

## Summary

1. **Workflow references** — Validate workflow ID exists and is accessible
2. **Circular dependencies** — Detect and prevent infinite recursion
3. **Data contracts** — Validate input/output structure compatibility
4. **Mode compatibility** — Match each/once mode to sub-workflow design
5. **Credentials** — Ensure sub-workflow credentials are available
6. **Error handling** — Handle sub-workflow failures appropriately
7. **Dependencies** — Track and validate cross-workflow dependencies
