# Environment Variables in Code Nodes

**Purpose**: Access environment variables, secrets, workflow static data, and configuration in Code nodes.

---

## $env — Environment Variables

Access n8n environment variables set in the instance configuration:

```javascript
// Access environment variable
const apiUrl = $env.API_BASE_URL;
const environment = $env.NODE_ENV || 'production';

return [{
  json: {
    apiUrl,
    environment,
    isProduction: environment === 'production'
  }
}];
```

### Common Use Cases

```javascript
// Dynamic base URL per environment
const baseUrl = $env.API_BASE_URL || 'https://api.example.com';
const response = await $helpers.httpRequest({
  method: 'GET',
  url: `${baseUrl}/data`
});

// Feature flags
const featureEnabled = $env.FEATURE_NEW_FLOW === 'true';
if (featureEnabled) {
  // New logic
} else {
  // Legacy logic
}

// Webhook URL construction
const webhookBase = $env.N8N_WEBHOOK_URL || 'https://n8n.example.com/webhook';
const approvalUrl = `${webhookBase}/approval-${$json.requestId}`;
```

**Note**: Environment variables are set in n8n's configuration, not in the workflow. They are read-only from Code nodes.

---

## $getWorkflowStaticData — Persistent Storage

Store data that persists across executions (counters, timestamps, caches):

```javascript
// Get static data (shared across all executions of this workflow)
const staticData = $getWorkflowStaticData('global');

// Read
const lastRun = staticData.lastRunAt;
const counter = staticData.executionCount || 0;

// Write
staticData.lastRunAt = new Date().toISOString();
staticData.executionCount = counter + 1;

return [{
  json: {
    executionNumber: counter + 1,
    lastRun
  }
}];
```

### Scopes

```javascript
// Global: shared across all executions
const global = $getWorkflowStaticData('global');

// Node: scoped to this specific Code node
const nodeData = $getWorkflowStaticData('node');
```

### Use Cases

```javascript
// Checkpoint for incremental sync
const state = $getWorkflowStaticData('global');
const lastProcessedId = state.lastProcessedId || 0;

// ... process items with id > lastProcessedId ...

state.lastProcessedId = newLastId;

// Rate limiting
const state = $getWorkflowStaticData('global');
const lastCall = state.lastApiCall || 0;
const now = Date.now();
const minInterval = 1000; // 1 second

if (now - lastCall < minInterval) {
  await new Promise(resolve => setTimeout(resolve, minInterval - (now - lastCall)));
}
state.lastApiCall = Date.now();

// Simple cache
const state = $getWorkflowStaticData('global');
const cacheKey = 'exchangeRates';
const cacheMaxAge = 3600000; // 1 hour

if (state[cacheKey] && Date.now() - state[`${cacheKey}_ts`] < cacheMaxAge) {
  return [{ json: state[cacheKey] }]; // Cache hit
}
// Cache miss — fetch fresh data
const rates = await $helpers.httpRequest({ method: 'GET', url: 'https://api.exchangerate.com/latest' });
state[cacheKey] = rates;
state[`${cacheKey}_ts`] = Date.now();
return [{ json: rates }];
```

---

## $execution — Current Execution Info

```javascript
const executionId = $execution.id;
const mode = $execution.mode;            // "trigger", "manual", "retry"
const resumeUrl = $execution.resumeUrl;  // For Wait node resume

return [{
  json: {
    executionId,
    mode,
    isManual: mode === 'manual',
    isRetry: mode === 'retry'
  }
}];
```

### Conditional Logic Based on Execution Mode

```javascript
// Skip expensive operations during manual testing
if ($execution.mode === 'manual') {
  return [{ json: { skipped: true, reason: 'Manual execution — skipping API call' } }];
}

// Full processing in production
const data = await $helpers.httpRequest({ method: 'GET', url: '...' });
return [{ json: data }];
```

---

## $workflow — Workflow Info

```javascript
const workflowId = $workflow.id;
const workflowName = $workflow.name;
const isActive = $workflow.active;

return [{
  json: {
    workflowId,
    workflowName,
    isActive,
    executionUrl: `https://n8n.example.com/execution/${$execution.id}`
  }
}];
```

---

## Configuration Patterns

### Centralized Config Object

```javascript
// Define configuration at the top of the Code node
const config = {
  apiBaseUrl: $env.API_BASE_URL || 'https://api.example.com',
  maxRetries: parseInt($env.MAX_RETRIES || '3', 10),
  batchSize: parseInt($env.BATCH_SIZE || '100', 10),
  debug: $env.DEBUG === 'true' || $execution.mode === 'manual',
  environment: $env.NODE_ENV || 'production'
};

if (config.debug) {
  console.log('Config:', JSON.stringify(config));
}

// Use config throughout the node
const response = await $helpers.httpRequest({
  method: 'GET',
  url: `${config.apiBaseUrl}/data?limit=${config.batchSize}`
});

return [{ json: { config, data: response } }];
```

---

## Common Gotchas

### 1. $env Not Available in Expressions
❌ **Wrong**: Using $env in n8n expression syntax (may not work in all contexts)

✅ **Correct**: Access $env in Code nodes for reliability
```javascript
const value = $env.MY_VAR;
```

### 2. Static Data Size Limits
❌ **Wrong**: Storing large datasets in workflow static data
```javascript
state.allRecords = hugeArray; // Memory issues, slow saves
```

✅ **Correct**: Store only metadata (IDs, timestamps, counters)
```javascript
state.lastProcessedId = 12345;
state.processedCount = 500;
```

### 3. Static Data Race Conditions
❌ **Wrong**: Assuming static data is atomic across parallel executions

✅ **Correct**: Design for concurrent access — use counters and timestamps, not complex state

---

## Summary

1. **$env** — Read-only environment variables from n8n config
2. **$getWorkflowStaticData('global')** — Persistent key-value store across executions
3. **$execution** — Current execution ID, mode, resume URL
4. **$workflow** — Workflow ID, name, active status
5. Use env vars for **configuration** (URLs, feature flags), not secrets in code
6. Use static data for **checkpoints and counters**, not large datasets
