# Workflow Orchestration

**Purpose**: Orchestrate multiple workflows, manage workflow dependencies, and coordinate complex automation scenarios using n8n-mcp tools.

---

## Orchestration Concepts

### What is Workflow Orchestration?

Managing multiple related workflows that work together:
- **Parent workflows** that trigger sub-workflows
- **Sequential pipelines** where output feeds into next workflow
- **Parallel execution** for independent tasks
- **Conditional routing** to different workflows based on data

---

## Listing and Organizing Workflows

### List All Workflows

```javascript
// Get all workflows
const workflows = await n8n_list_workflows();

// Filter active workflows
const active = workflows.filter(w => w.active);

// Group by tags/naming convention
const byCategory = {};
workflows.forEach(w => {
  const category = w.name.split('-')[0];  // e.g., "orders-process" → "orders"
  byCategory[category] = byCategory[category] || [];
  byCategory[category].push(w);
});
```

### Get Workflow Details

```javascript
// Get specific workflow
const workflow = await n8n_get_workflow({ id: "abc123" });

// Extract key information
const info = {
  id: workflow.id,
  name: workflow.name,
  active: workflow.active,
  triggers: workflow.nodes.filter(n => n.type.includes('Trigger')),
  hasExecuteWorkflow: workflow.nodes.some(n =>
    n.type === 'n8n-nodes-base.executeWorkflow'
  )
};
```

---

## Creating Workflow Pipelines

### Sequential Pipeline

Workflows that run one after another.

```javascript
// Step 1: Create first workflow (data extraction)
const extractWorkflow = await n8n_create_workflow({
  name: "Pipeline-1-Extract",
  nodes: [
    {
      name: "Webhook",
      type: "n8n-nodes-base.webhook",
      typeVersion: 2,
      position: [100, 300],
      parameters: {
        path: "pipeline-start",
        httpMethod: "POST"
      }
    },
    {
      name: "Extract Data",
      type: "n8n-nodes-base.httpRequest",
      typeVersion: 4.2,
      position: [300, 300],
      parameters: {
        url: "https://api.example.com/data",
        method: "GET"
      }
    },
    {
      name: "Trigger Next",
      type: "n8n-nodes-base.httpRequest",
      typeVersion: 4.2,
      position: [500, 300],
      parameters: {
        url: "http://localhost:5678/webhook/pipeline-transform",
        method: "POST",
        sendBody: true,
        bodyContentType: "json",
        body: { json: "={{$json}}" }
      }
    }
  ],
  connections: {
    "Webhook": { main: [[{ node: "Extract Data", type: "main", index: 0 }]] },
    "Extract Data": { main: [[{ node: "Trigger Next", type: "main", index: 0 }]] }
  }
});

// Step 2: Create second workflow (transformation)
const transformWorkflow = await n8n_create_workflow({
  name: "Pipeline-2-Transform",
  nodes: [
    {
      name: "Webhook",
      type: "n8n-nodes-base.webhook",
      typeVersion: 2,
      position: [100, 300],
      parameters: {
        path: "pipeline-transform",
        httpMethod: "POST"
      }
    },
    {
      name: "Transform",
      type: "n8n-nodes-base.set",
      typeVersion: 3.4,
      position: [300, 300],
      parameters: {
        mode: "manual",
        assignments: {
          assignments: [
            { name: "processed", value: "={{$json.body}}", type: "object" }
          ]
        }
      }
    }
  ],
  connections: {
    "Webhook": { main: [[{ node: "Transform", type: "main", index: 0 }]] }
  }
});
```

### Using Execute Workflow Node

Internal workflow calling (more reliable):

```javascript
// Parent workflow with Execute Workflow node
const parentWorkflow = await n8n_create_workflow({
  name: "Orchestrator",
  nodes: [
    {
      name: "Manual Trigger",
      type: "n8n-nodes-base.manualTrigger",
      typeVersion: 1,
      position: [100, 300],
      parameters: {}
    },
    {
      name: "Run Sub-Workflow A",
      type: "n8n-nodes-base.executeWorkflow",
      typeVersion: 1,
      position: [300, 300],
      parameters: {
        source: "database",
        workflowId: "sub-workflow-a-id"
      }
    },
    {
      name: "Run Sub-Workflow B",
      type: "n8n-nodes-base.executeWorkflow",
      typeVersion: 1,
      position: [500, 300],
      parameters: {
        source: "database",
        workflowId: "sub-workflow-b-id"
      }
    }
  ],
  connections: {
    "Manual Trigger": { main: [[{ node: "Run Sub-Workflow A", type: "main", index: 0 }]] },
    "Run Sub-Workflow A": { main: [[{ node: "Run Sub-Workflow B", type: "main", index: 0 }]] }
  }
});
```

---

## Parallel Workflow Execution

### Fan-Out Pattern

```javascript
// Orchestrator that runs multiple workflows in parallel
const orchestrator = await n8n_create_workflow({
  name: "Parallel-Orchestrator",
  nodes: [
    {
      name: "Trigger",
      type: "n8n-nodes-base.manualTrigger",
      typeVersion: 1,
      position: [100, 300]
    },
    {
      name: "Process A",
      type: "n8n-nodes-base.executeWorkflow",
      typeVersion: 1,
      position: [300, 200],
      parameters: { source: "database", workflowId: "workflow-a" }
    },
    {
      name: "Process B",
      type: "n8n-nodes-base.executeWorkflow",
      typeVersion: 1,
      position: [300, 400],
      parameters: { source: "database", workflowId: "workflow-b" }
    },
    {
      name: "Merge Results",
      type: "n8n-nodes-base.merge",
      typeVersion: 3,
      position: [500, 300],
      parameters: { mode: "combine" }
    }
  ],
  connections: {
    "Trigger": { main: [
      [{ node: "Process A", type: "main", index: 0 }],
      [{ node: "Process B", type: "main", index: 0 }]
    ]},
    "Process A": { main: [[{ node: "Merge Results", type: "main", index: 0 }]] },
    "Process B": { main: [[{ node: "Merge Results", type: "main", index: 1 }]] }
  }
});
```

---

## Workflow Activation Management

### Activate Multiple Workflows

```javascript
async function activateWorkflowPipeline(workflowIds) {
  const results = [];

  for (const id of workflowIds) {
    const result = await n8n_update_partial_workflow({
      id,
      intent: "Activate workflow as part of pipeline",
      operations: [{ type: "activateWorkflow" }]
    });
    results.push({ id, success: result.success });
  }

  return results;
}

// Usage
await activateWorkflowPipeline([
  "extract-workflow-id",
  "transform-workflow-id",
  "load-workflow-id"
]);
```

### Deactivate Pipeline

```javascript
async function deactivatePipeline(workflowIds) {
  for (const id of workflowIds) {
    await n8n_update_partial_workflow({
      id,
      operations: [{ type: "deactivateWorkflow" }]
    });
  }
}
```

---

## Monitoring Orchestrated Workflows

### Track Pipeline Executions

```javascript
async function getPipelineStatus(workflowIds) {
  const status = {};

  for (const id of workflowIds) {
    const executions = await n8n_executions({
      workflowId: id,
      limit: 5,
      status: "all"
    });

    status[id] = {
      lastExecution: executions[0],
      recentErrors: executions.filter(e => e.status === 'error').length,
      successRate: executions.filter(e => e.status === 'success').length / executions.length
    };
  }

  return status;
}
```

### Check Workflow Health

```javascript
async function checkPipelineHealth(workflowIds) {
  const health = {
    allActive: true,
    errors: [],
    warnings: []
  };

  for (const id of workflowIds) {
    const workflow = await n8n_get_workflow({ id });

    if (!workflow.active) {
      health.allActive = false;
      health.warnings.push(`Workflow ${workflow.name} is not active`);
    }

    const validation = await n8n_validate_workflow({ id });
    if (validation.errors?.length > 0) {
      health.errors.push({
        workflow: workflow.name,
        errors: validation.errors
      });
    }
  }

  return health;
}
```

---

## Workflow Dependencies

### Map Dependencies

```javascript
async function mapWorkflowDependencies(workflowId) {
  const workflow = await n8n_get_workflow({ id: workflowId });

  const dependencies = {
    id: workflowId,
    name: workflow.name,
    calls: [],
    calledBy: []
  };

  // Find Execute Workflow nodes
  for (const node of workflow.nodes) {
    if (node.type === 'n8n-nodes-base.executeWorkflow') {
      const subWorkflowId = node.parameters.workflowId;
      dependencies.calls.push({
        nodeName: node.name,
        workflowId: subWorkflowId
      });
    }
  }

  // Find workflows that call this one (requires listing all workflows)
  const allWorkflows = await n8n_list_workflows();
  for (const w of allWorkflows) {
    const wf = await n8n_get_workflow({ id: w.id });
    for (const node of wf.nodes) {
      if (node.type === 'n8n-nodes-base.executeWorkflow' &&
          node.parameters.workflowId === workflowId) {
        dependencies.calledBy.push({
          workflowId: w.id,
          workflowName: w.name,
          nodeName: node.name
        });
      }
    }
  }

  return dependencies;
}
```

### Validate Dependency Chain

```javascript
async function validateDependencyChain(startWorkflowId) {
  const visited = new Set();
  const errors = [];

  async function visit(workflowId, path = []) {
    if (visited.has(workflowId)) {
      // Check for circular dependency
      if (path.includes(workflowId)) {
        errors.push({
          type: 'circular',
          path: [...path, workflowId]
        });
      }
      return;
    }

    visited.add(workflowId);
    const newPath = [...path, workflowId];

    try {
      const workflow = await n8n_get_workflow({ id: workflowId });

      // Validate this workflow
      const validation = await n8n_validate_workflow({ id: workflowId });
      if (validation.errors?.length > 0) {
        errors.push({
          type: 'validation',
          workflowId,
          errors: validation.errors
        });
      }

      // Visit sub-workflows
      for (const node of workflow.nodes) {
        if (node.type === 'n8n-nodes-base.executeWorkflow') {
          await visit(node.parameters.workflowId, newPath);
        }
      }
    } catch (e) {
      errors.push({
        type: 'not_found',
        workflowId,
        message: e.message
      });
    }
  }

  await visit(startWorkflowId);
  return { valid: errors.length === 0, errors };
}
```

---

## Batch Workflow Operations

### Clone Workflows

```javascript
async function cloneWorkflow(sourceId, newName) {
  const source = await n8n_get_workflow({ id: sourceId });

  return await n8n_create_workflow({
    name: newName,
    nodes: source.nodes,
    connections: source.connections,
    settings: source.settings
  });
}
```

### Update Multiple Workflows

```javascript
async function updateAllWorkflowsMatching(namePattern, updateFn) {
  const workflows = await n8n_list_workflows();
  const matching = workflows.filter(w => w.name.includes(namePattern));

  const results = [];
  for (const w of matching) {
    const operations = updateFn(w);
    if (operations.length > 0) {
      const result = await n8n_update_partial_workflow({
        id: w.id,
        operations
      });
      results.push({ id: w.id, name: w.name, result });
    }
  }

  return results;
}

// Usage: Update all "orders-" workflows to add error handling
await updateAllWorkflowsMatching("orders-", (workflow) => [
  {
    type: "addNode",
    node: {
      name: "Error Handler",
      type: "n8n-nodes-base.noOp",
      position: [900, 500]
    }
  }
]);
```

---

## Summary

1. **List and organize** workflows with `n8n_list_workflows`
2. **Create pipelines** using Execute Workflow nodes or webhooks
3. **Manage activation** with `activateWorkflow`/`deactivateWorkflow` operations
4. **Monitor health** by checking executions and validation
5. **Map dependencies** to understand workflow relationships
6. **Validate chains** to catch circular dependencies
7. **Batch operations** for managing multiple related workflows
