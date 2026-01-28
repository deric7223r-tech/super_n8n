# Template Customization Guide

**Purpose**: How to effectively customize templates after deployment, modify nodes, update connections, and adapt templates to your specific requirements.

---

## Template Deployment Workflow

### Step 1: Deploy Template

```javascript
// Deploy template to n8n instance
const result = await n8n_deploy_template({
  templateId: 2947,
  name: "My Custom Slack Notifier",  // Custom name
  autoFix: true,                      // Fix common issues
  autoUpgradeVersions: true           // Upgrade node versions
});

// Returns:
{
  workflowId: "abc123",
  name: "My Custom Slack Notifier",
  requiredCredentials: ["slackOAuth2Api"],
  fixes: ["Upgraded HTTP Request from v1 to v4.2"],
  warnings: []
}
```

### Step 2: Review Deployed Workflow

```javascript
// Get the deployed workflow
const workflow = await n8n_get_workflow({ id: "abc123" });

// Validate structure
const validation = await n8n_validate_workflow({ id: "abc123" });
```

### Step 3: Customize

Use `n8n_update_partial_workflow` for modifications (see below).

---

## Common Customization Operations

### 1. Update Node Parameters

```javascript
// Change node configuration
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Configure Slack channel for production",
  operations: [{
    type: "updateNode",
    nodeName: "Slack",
    updates: {
      parameters: {
        channel: "#production-alerts",
        text: "{{$json.message}}"
      }
    }
  }]
});
```

### 2. Add a Node

```javascript
// Add a new node to the workflow
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Add error handling with Set node",
  operations: [{
    type: "addNode",
    node: {
      name: "Error Handler",
      type: "n8n-nodes-base.set",
      typeVersion: 3.4,
      position: [800, 300],
      parameters: {
        mode: "manual",
        assignments: {
          assignments: [
            { name: "error", value: "={{$json.error}}", type: "string" }
          ]
        }
      }
    }
  }]
});
```

### 3. Remove a Node

```javascript
// Remove unnecessary node
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Remove debug logging node",
  operations: [{
    type: "removeNode",
    nodeName: "Debug Logger"
  }]
});
```

### 4. Add Connections

```javascript
// Connect nodes
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Connect error handler to Slack",
  operations: [{
    type: "addConnection",
    source: "Error Handler",
    target: "Slack",
    sourceIndex: 0,
    targetIndex: 0
  }]
});

// For IF nodes, use branch parameter
await n8n_update_partial_workflow({
  id: "abc123",
  operations: [{
    type: "addConnection",
    source: "IF",
    target: "Success Handler",
    branch: "true"
  }]
});
```

### 5. Rename Nodes

```javascript
// Rename for clarity
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Rename nodes for clarity",
  operations: [{
    type: "renameNode",
    oldName: "HTTP Request",
    newName: "Fetch Customer Data"
  }]
});
```

### 6. Update Multiple Nodes

```javascript
// Batch updates
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Update all API endpoints for production",
  operations: [
    {
      type: "updateNode",
      nodeName: "Fetch Users",
      updates: {
        parameters: { url: "https://api.prod.example.com/users" }
      }
    },
    {
      type: "updateNode",
      nodeName: "Fetch Orders",
      updates: {
        parameters: { url: "https://api.prod.example.com/orders" }
      }
    }
  ]
});
```

---

## Template Customization Patterns

### Pattern 1: Environment-Specific Configuration

Templates often need environment-specific URLs, channels, or settings.

```javascript
// Step 1: Deploy template
await n8n_deploy_template({ templateId: 2947 });

// Step 2: Update for environment
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Configure for production environment",
  operations: [
    {
      type: "updateNode",
      nodeName: "API Request",
      updates: {
        parameters: {
          url: "https://api.production.example.com"
        }
      }
    },
    {
      type: "updateNode",
      nodeName: "Slack",
      updates: {
        parameters: {
          channel: "#prod-notifications"
        }
      }
    }
  ]
});
```

### Pattern 2: Adding Error Handling

Templates may lack error handling. Add it post-deployment.

```javascript
// Add error handler node
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Add error handling",
  operations: [
    // Add error notification node
    {
      type: "addNode",
      node: {
        name: "Error Alert",
        type: "n8n-nodes-base.slack",
        typeVersion: 2.2,
        position: [900, 400],
        parameters: {
          resource: "message",
          operation: "send",
          channel: "#errors",
          text: "Workflow failed: {{$json.error}}"
        }
      }
    },
    // Update main node to continue on error
    {
      type: "updateNode",
      nodeName: "HTTP Request",
      updates: {
        onError: "continueErrorOutput"
      }
    },
    // Connect error output to alert
    {
      type: "addConnection",
      source: "HTTP Request",
      target: "Error Alert",
      sourceIndex: 1  // Error output
    }
  ]
});
```

### Pattern 3: Adding Data Transformation

Insert transformation between existing nodes.

```javascript
// Step 1: Remove existing connection
await n8n_update_partial_workflow({
  id: "abc123",
  operations: [{
    type: "removeConnection",
    source: "Webhook",
    target: "Process Data"
  }]
});

// Step 2: Add transformation node
await n8n_update_partial_workflow({
  id: "abc123",
  operations: [{
    type: "addNode",
    node: {
      name: "Transform Input",
      type: "n8n-nodes-base.set",
      typeVersion: 3.4,
      position: [400, 300],
      parameters: {
        mode: "manual",
        assignments: {
          assignments: [
            { name: "cleanName", value: "={{$json.body.name.trim()}}", type: "string" }
          ]
        }
      }
    }
  }]
});

// Step 3: Reconnect
await n8n_update_partial_workflow({
  id: "abc123",
  operations: [
    {
      type: "addConnection",
      source: "Webhook",
      target: "Transform Input"
    },
    {
      type: "addConnection",
      source: "Transform Input",
      target: "Process Data"
    }
  ]
});
```

### Pattern 4: Adding Conditional Logic

Add branching to handle different scenarios.

```javascript
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Add conditional processing based on priority",
  operations: [
    // Add IF node
    {
      type: "addNode",
      node: {
        name: "Check Priority",
        type: "n8n-nodes-base.if",
        typeVersion: 2.2,
        position: [500, 300],
        parameters: {
          conditions: {
            options: { combineConditions: "and" },
            conditions: [{
              leftValue: "={{ $json.priority }}",
              rightValue: "high",
              operator: { type: "string", operation: "equals" }
            }]
          }
        }
      }
    },
    // Connect to IF
    {
      type: "addConnection",
      source: "Webhook",
      target: "Check Priority"
    },
    // True branch
    {
      type: "addConnection",
      source: "Check Priority",
      target: "Urgent Handler",
      branch: "true"
    },
    // False branch
    {
      type: "addConnection",
      source: "Check Priority",
      target: "Normal Handler",
      branch: "false"
    }
  ]
});
```

---

## Credential Configuration

Templates require credentials after deployment.

### List Required Credentials

```javascript
const workflow = await n8n_get_workflow({ id: "abc123" });

// Find nodes needing credentials
const needsCredentials = workflow.nodes.filter(node =>
  node.credentials && Object.keys(node.credentials).length > 0
);

console.log(needsCredentials.map(n => ({
  name: n.name,
  credentials: n.credentials
})));
```

### Set Credentials via UI

Credentials cannot be set via API (security). Use n8n UI:
1. Open workflow in n8n
2. Click on node requiring credentials
3. Select or create credential from dropdown
4. Save workflow

### Validate Credential Setup

```javascript
// After setting credentials in UI, validate
const validation = await n8n_validate_workflow({
  id: "abc123"
});

// Check for credential errors
const credentialErrors = validation.errors?.filter(e =>
  e.type === "credential"
);
```

---

## Adapting Templates for Scale

### Batch Processing

Add batching to templates handling lists.

```javascript
await n8n_update_partial_workflow({
  id: "abc123",
  intent: "Add batch processing for large datasets",
  operations: [{
    type: "addNode",
    node: {
      name: "Split In Batches",
      type: "n8n-nodes-base.splitInBatches",
      typeVersion: 3,
      position: [400, 300],
      parameters: {
        batchSize: 100,
        options: {}
      }
    }
  }]
});
```

### Rate Limiting

Add delays for API rate limits.

```javascript
await n8n_update_partial_workflow({
  id: "abc123",
  operations: [{
    type: "addNode",
    node: {
      name: "Rate Limit Delay",
      type: "n8n-nodes-base.wait",
      typeVersion: 1.1,
      position: [600, 300],
      parameters: {
        unit: "seconds",
        amount: 1
      }
    }
  }]
});
```

---

## Template Customization Checklist

### Before Deployment
- [ ] Review template requirements
- [ ] Check credential requirements
- [ ] Understand template workflow

### After Deployment
- [ ] Rename workflow appropriately
- [ ] Update environment-specific values (URLs, channels)
- [ ] Configure credentials in UI
- [ ] Add error handling if missing
- [ ] Validate workflow

### Before Activation
- [ ] Test with sample data
- [ ] Review all node configurations
- [ ] Confirm connections are correct
- [ ] Validate complete workflow

---

## Troubleshooting

### Template Won't Deploy

**Error**: `Template not found`
**Fix**: Check template ID is correct using `search_templates`

**Error**: `Unsupported node type`
**Fix**: Check n8n version supports all nodes in template

### Customization Fails

**Error**: `Node not found: X`
**Fix**: Verify node name matches exactly (case-sensitive)

**Error**: `Connection already exists`
**Fix**: Remove existing connection first

### Validation Errors After Customization

**Error**: `Missing required field`
**Fix**: Check node parameters match requirements with `get_node`

---

## Summary

1. **Deploy** template with `n8n_deploy_template`
2. **Review** with `n8n_get_workflow` and `n8n_validate_workflow`
3. **Customize** using `n8n_update_partial_workflow` operations
4. **Configure** credentials via n8n UI
5. **Validate** before activation
6. **Activate** with `activateWorkflow` operation
