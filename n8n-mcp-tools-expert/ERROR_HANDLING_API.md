# Error Handling with n8n-mcp Tools

**Purpose**: Handle errors when using n8n-mcp tools, understand error responses, and implement robust error handling strategies.

---

## Error Response Structure

All n8n-mcp tools return consistent error structures:

```javascript
// Success response
{
  success: true,
  data: { ... }
}

// Error response
{
  success: false,
  error: {
    code: "WORKFLOW_NOT_FOUND",
    message: "Workflow with ID 'xyz' not found",
    details: { workflowId: "xyz" }
  }
}
```

---

## Common Error Codes

### Connection Errors

| Code | Cause | Fix |
|------|-------|-----|
| `API_NOT_CONFIGURED` | N8N_API_URL not set | Configure environment variable |
| `API_KEY_MISSING` | N8N_API_KEY not set | Configure environment variable |
| `CONNECTION_REFUSED` | n8n instance not running | Start n8n instance |
| `TIMEOUT` | Request timed out | Check network, retry |
| `SSL_ERROR` | Certificate issue | Check SSL configuration |

### Resource Errors

| Code | Cause | Fix |
|------|-------|-----|
| `WORKFLOW_NOT_FOUND` | Invalid workflow ID | Verify ID with n8n_list_workflows |
| `NODE_NOT_FOUND` | Invalid nodeType | Check format: `nodes-base.*` |
| `TEMPLATE_NOT_FOUND` | Invalid template ID | Search templates first |
| `EXECUTION_NOT_FOUND` | Invalid execution ID | List recent executions |

### Validation Errors

| Code | Cause | Fix |
|------|-------|-----|
| `INVALID_CONFIGURATION` | Node config invalid | Use validate_node |
| `MISSING_REQUIRED` | Required field missing | Check get_node output |
| `TYPE_MISMATCH` | Wrong parameter type | Convert value type |
| `INVALID_EXPRESSION` | Expression syntax error | Check expression syntax |

### Operation Errors

| Code | Cause | Fix |
|------|-------|-----|
| `DUPLICATE_NAME` | Node name already exists | Use unique name |
| `CONNECTION_EXISTS` | Connection already exists | Remove first or skip |
| `CIRCULAR_DEPENDENCY` | Connection creates loop | Restructure workflow |
| `INVALID_OPERATION` | Operation not supported | Check operation type |

---

## Error Handling Patterns

### Pattern 1: Basic Error Checking

```javascript
// Always check for errors
const result = await n8n_create_workflow({
  name: "My Workflow",
  nodes: [...],
  connections: {}
});

if (!result.success) {
  console.error(`Error: ${result.error.code}`);
  console.error(`Message: ${result.error.message}`);
  // Handle error appropriately
  return;
}

// Continue with success path
const workflowId = result.data.id;
```

### Pattern 2: Retry with Backoff

```javascript
async function retryOperation(operation, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    const result = await operation();

    if (result.success) {
      return result;
    }

    // Check if error is retryable
    const retryableErrors = ['TIMEOUT', 'CONNECTION_REFUSED', 'RATE_LIMITED'];
    if (!retryableErrors.includes(result.error.code)) {
      return result;  // Non-retryable error
    }

    if (attempt < maxRetries) {
      const delay = Math.pow(2, attempt) * 1000;  // Exponential backoff
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  return { success: false, error: { code: 'MAX_RETRIES', message: 'Max retries exceeded' } };
}

// Usage
const result = await retryOperation(() =>
  n8n_update_partial_workflow({
    id: "abc123",
    operations: [...]
  })
);
```

### Pattern 3: Graceful Degradation

```javascript
async function getNodeInfo(nodeType) {
  // Try full details first
  let result = await get_node({
    nodeType,
    detail: "full"
  });

  if (!result.success) {
    // Fall back to standard
    result = await get_node({
      nodeType,
      detail: "standard"
    });
  }

  if (!result.success) {
    // Fall back to minimal
    result = await get_node({
      nodeType,
      detail: "minimal"
    });
  }

  return result;
}
```

### Pattern 4: Pre-Validation

```javascript
async function safeCreateWorkflow(workflowData) {
  // Step 1: Validate each node first
  for (const node of workflowData.nodes) {
    const validation = await validate_node({
      nodeType: node.type.replace('n8n-', ''),
      config: node.parameters,
      profile: "runtime"
    });

    if (!validation.valid) {
      return {
        success: false,
        error: {
          code: 'VALIDATION_FAILED',
          message: `Node '${node.name}' validation failed`,
          details: validation.errors
        }
      };
    }
  }

  // Step 2: Create workflow
  return await n8n_create_workflow(workflowData);
}
```

---

## Tool-Specific Error Handling

### search_nodes Errors

```javascript
const result = await search_nodes({ query: "slack" });

if (!result.success) {
  // search_nodes errors are rare
  // Typically API configuration issues
  console.error("Search failed:", result.error);
}

// Handle no results (not an error)
if (result.data.length === 0) {
  console.log("No nodes found matching query");
}
```

### get_node Errors

```javascript
const result = await get_node({ nodeType: "nodes-base.slack" });

if (!result.success) {
  switch (result.error.code) {
    case 'NODE_NOT_FOUND':
      // Wrong nodeType format?
      // Try searching
      const search = await search_nodes({ query: "slack" });
      break;
    case 'INVALID_DETAIL_LEVEL':
      // Use valid level
      break;
  }
}
```

### validate_node Errors

```javascript
const result = await validate_node({
  nodeType: "nodes-base.slack",
  config: { resource: "message", operation: "post" },
  profile: "runtime"
});

// Validation returns valid:true/false, not success:true/false
if (!result.valid) {
  // Errors array contains validation issues
  result.errors.forEach(error => {
    console.log(`${error.property}: ${error.message}`);
    console.log(`Fix: ${error.fix}`);
  });
}
```

### n8n_create_workflow Errors

```javascript
const result = await n8n_create_workflow({
  name: "My Workflow",
  nodes: [...],
  connections: {}
});

if (!result.success) {
  switch (result.error.code) {
    case 'API_NOT_CONFIGURED':
      console.log("Configure N8N_API_URL and N8N_API_KEY");
      break;
    case 'DUPLICATE_NAME':
      // Append timestamp to name
      break;
    case 'INVALID_NODE_TYPE':
      // Check node type format (n8n-nodes-base.*)
      break;
  }
}
```

### n8n_update_partial_workflow Errors

```javascript
const result = await n8n_update_partial_workflow({
  id: "abc123",
  operations: [
    { type: "addNode", node: {...} }
  ]
});

if (!result.success) {
  switch (result.error.code) {
    case 'WORKFLOW_NOT_FOUND':
      // Workflow ID invalid or deleted
      break;
    case 'NODE_NOT_FOUND':
      // Referenced node doesn't exist
      break;
    case 'DUPLICATE_NAME':
      // Node name already exists
      break;
    case 'CONNECTION_EXISTS':
      // Connection already exists (may be OK)
      break;
  }
}
```

---

## Validation Error Recovery

### Step 1: Collect All Errors

```javascript
async function validateAndCollectErrors(workflowId) {
  const result = await n8n_validate_workflow({ id: workflowId });

  const errors = {
    nodes: [],
    connections: [],
    expressions: []
  };

  result.errors?.forEach(error => {
    if (error.node) {
      errors.nodes.push(error);
    } else if (error.connection) {
      errors.connections.push(error);
    } else if (error.expression) {
      errors.expressions.push(error);
    }
  });

  return errors;
}
```

### Step 2: Fix Systematically

```javascript
async function fixWorkflowErrors(workflowId, errors) {
  const operations = [];

  // Fix connection errors first
  for (const error of errors.connections) {
    if (error.code === 'STALE_CONNECTION') {
      operations.push({
        type: "removeConnection",
        source: error.source,
        target: error.target
      });
    }
  }

  // Apply fixes
  if (operations.length > 0) {
    await n8n_update_partial_workflow({
      id: workflowId,
      intent: "Fix validation errors",
      operations
    });
  }

  // Return remaining errors for manual review
  return errors.nodes.concat(errors.expressions);
}
```

---

## API Health Checking

### Check Before Operations

```javascript
async function ensureApiAvailable() {
  const health = await n8n_health_check({ mode: "diagnostic" });

  if (!health.apiConnected) {
    throw new Error("n8n API not available. Check N8N_API_URL and N8N_API_KEY");
  }

  return true;
}

// Usage
try {
  await ensureApiAvailable();
  // Proceed with API operations
} catch (error) {
  // Handle unavailable API
}
```

### Periodic Health Checks

```javascript
async function monitorApiHealth(intervalMs = 60000) {
  setInterval(async () => {
    const health = await n8n_health_check();

    if (!health.apiConnected) {
      console.warn("n8n API connection lost");
      // Alert, attempt reconnection, etc.
    }
  }, intervalMs);
}
```

---

## Error Logging Best Practices

### Structured Logging

```javascript
function logToolError(tool, operation, error) {
  const logEntry = {
    timestamp: new Date().toISOString(),
    tool: tool,
    operation: operation,
    errorCode: error.code,
    errorMessage: error.message,
    details: error.details
  };

  console.error(JSON.stringify(logEntry));
  // Also send to monitoring system
}

// Usage
const result = await n8n_create_workflow({...});
if (!result.success) {
  logToolError('n8n_create_workflow', 'create', result.error);
}
```

### Error Aggregation

```javascript
class ErrorAggregator {
  constructor() {
    this.errors = [];
  }

  add(error, context) {
    this.errors.push({
      ...error,
      context,
      timestamp: new Date()
    });
  }

  summary() {
    const byCode = {};
    this.errors.forEach(e => {
      byCode[e.code] = (byCode[e.code] || 0) + 1;
    });
    return byCode;
  }
}
```

---

## Summary

1. **Always check** `success` or `valid` field in responses
2. **Use appropriate retry logic** for transient errors
3. **Pre-validate** configurations before creating workflows
4. **Handle specific error codes** with targeted fixes
5. **Log errors** with context for debugging
6. **Check API health** before complex operations
7. **Fail gracefully** when errors can't be recovered
