# Workflow Portability

**Purpose**: Export, import, share, and migrate workflows between n8n instances using n8n-mcp tools.

---

## Exporting Workflows

### Get Workflow JSON

```javascript
// Get complete workflow
const workflow = await n8n_get_workflow({ id: "abc123" });

// Workflow JSON structure
{
  id: "abc123",
  name: "My Workflow",
  active: true,
  nodes: [...],
  connections: {...},
  settings: {...},
  staticData: {...}
}
```

### Export for Sharing

Remove instance-specific data for sharing:

```javascript
async function exportForSharing(workflowId) {
  const workflow = await n8n_get_workflow({ id: workflowId });

  // Create shareable version
  const shareable = {
    name: workflow.name,
    nodes: workflow.nodes.map(node => {
      // Remove credential IDs (security!)
      const { credentials, ...rest } = node;
      return {
        ...rest,
        credentials: credentials ? Object.fromEntries(
          Object.entries(credentials).map(([type, cred]) => [
            type,
            { name: cred.name }  // Keep name, remove ID
          ])
        ) : undefined
      };
    }),
    connections: workflow.connections,
    settings: workflow.settings || {}
  };

  // Remove IDs and instance-specific data
  delete shareable.id;
  delete shareable.active;
  delete shareable.staticData;

  return shareable;
}
```

### Export Multiple Workflows

```javascript
async function exportWorkflows(workflowIds) {
  const exports = [];

  for (const id of workflowIds) {
    const workflow = await exportForSharing(id);
    exports.push(workflow);
  }

  return {
    exportDate: new Date().toISOString(),
    count: exports.length,
    workflows: exports
  };
}
```

---

## Importing Workflows

### Import from JSON

```javascript
async function importWorkflow(workflowJson) {
  // Validate before import
  const validation = await validate_workflow({
    workflow: workflowJson,
    options: {
      validateNodes: true,
      validateConnections: true,
      profile: "runtime"
    }
  });

  if (validation.errors?.length > 0) {
    return {
      success: false,
      errors: validation.errors
    };
  }

  // Create the workflow
  const result = await n8n_create_workflow({
    name: workflowJson.name,
    nodes: workflowJson.nodes,
    connections: workflowJson.connections,
    settings: workflowJson.settings
  });

  return result;
}
```

### Import with Name Collision Handling

```javascript
async function importWorkflowSafe(workflowJson) {
  const existingWorkflows = await n8n_list_workflows();
  let name = workflowJson.name;

  // Check for name collision
  const existing = existingWorkflows.find(w => w.name === name);
  if (existing) {
    // Append timestamp
    name = `${name} (imported ${new Date().toISOString().slice(0, 10)})`;
  }

  return await n8n_create_workflow({
    ...workflowJson,
    name
  });
}
```

### Batch Import

```javascript
async function importWorkflowBatch(workflowJsonArray) {
  const results = [];

  for (const workflow of workflowJsonArray) {
    const result = await importWorkflowSafe(workflow);
    results.push({
      originalName: workflow.name,
      importedName: result.name,
      id: result.id,
      success: result.success
    });
  }

  return results;
}
```

---

## Workflow Migration

### Migrate Between Instances

```javascript
async function migrateWorkflow(sourceWorkflowId, targetApiConfig) {
  // Step 1: Export from source
  const workflow = await exportForSharing(sourceWorkflowId);

  // Step 2: Create on target (would need different API config)
  // Note: This is conceptual - n8n-mcp connects to one instance at a time

  return {
    exported: workflow,
    instructions: [
      "1. Save the exported JSON",
      "2. Configure n8n-mcp for target instance",
      "3. Import using n8n_create_workflow",
      "4. Configure credentials in target n8n UI"
    ]
  };
}
```

### Migration Checklist Generator

```javascript
async function generateMigrationChecklist(workflowId) {
  const workflow = await n8n_get_workflow({ id: workflowId });

  const checklist = {
    workflow: workflow.name,
    preRequisites: [],
    postImportSteps: []
  };

  // Check for credentials
  const credentialTypes = new Set();
  workflow.nodes.forEach(node => {
    if (node.credentials) {
      Object.keys(node.credentials).forEach(type => {
        credentialTypes.add(type);
      });
    }
  });

  if (credentialTypes.size > 0) {
    checklist.preRequisites.push({
      type: "credentials",
      message: `Create credentials for: ${[...credentialTypes].join(', ')}`,
      items: [...credentialTypes]
    });
  }

  // Check for webhooks
  const webhooks = workflow.nodes.filter(n =>
    n.type.includes('webhook') || n.type.includes('Webhook')
  );
  if (webhooks.length > 0) {
    checklist.postImportSteps.push({
      type: "webhooks",
      message: "Update webhook URLs in calling systems",
      webhooks: webhooks.map(w => ({
        name: w.name,
        path: w.parameters?.path
      }))
    });
  }

  // Check for environment variables
  const hasEnvVars = JSON.stringify(workflow).includes('$env.');
  if (hasEnvVars) {
    checklist.preRequisites.push({
      type: "environment",
      message: "Configure environment variables on target instance"
    });
  }

  // Check for Execute Workflow nodes
  const executeNodes = workflow.nodes.filter(n =>
    n.type === 'n8n-nodes-base.executeWorkflow'
  );
  if (executeNodes.length > 0) {
    checklist.postImportSteps.push({
      type: "subworkflows",
      message: "Update Execute Workflow node references with new workflow IDs",
      nodes: executeNodes.map(n => n.name)
    });
  }

  return checklist;
}
```

---

## Version Control

### Track Workflow Versions

```javascript
// Get workflow version history
const versions = await n8n_workflow_versions({
  workflowId: "abc123"
});

// Returns versions with timestamps and changes
```

### Compare Versions

```javascript
async function compareWorkflowVersions(workflowId, version1, version2) {
  // Get both versions
  const v1 = await n8n_workflow_versions({
    workflowId,
    versionId: version1
  });
  const v2 = await n8n_workflow_versions({
    workflowId,
    versionId: version2
  });

  // Compare nodes
  const v1Nodes = new Set(v1.nodes.map(n => n.name));
  const v2Nodes = new Set(v2.nodes.map(n => n.name));

  return {
    addedNodes: [...v2Nodes].filter(n => !v1Nodes.has(n)),
    removedNodes: [...v1Nodes].filter(n => !v2Nodes.has(n)),
    modifiedNodes: v2.nodes.filter(n2 => {
      const n1 = v1.nodes.find(n => n.name === n2.name);
      return n1 && JSON.stringify(n1.parameters) !== JSON.stringify(n2.parameters);
    }).map(n => n.name)
  };
}
```

### Restore Previous Version

```javascript
async function restoreVersion(workflowId, versionId) {
  const version = await n8n_workflow_versions({
    workflowId,
    versionId
  });

  // Update current workflow with version data
  await n8n_update_partial_workflow({
    id: workflowId,
    intent: `Restore to version ${versionId}`,
    operations: [
      // Remove all current nodes
      { type: "clearNodes" },
      // Add nodes from version
      ...version.nodes.map(node => ({
        type: "addNode",
        node
      }))
    ]
  });

  // Restore connections separately
  // (would need to clear and re-add connections)
}
```

---

## Sharing Patterns

### Create Shareable Package

```javascript
async function createShareablePackage(workflowIds) {
  const package = {
    version: "1.0",
    created: new Date().toISOString(),
    workflows: [],
    credentials: [],
    instructions: []
  };

  const allCredentialTypes = new Set();

  for (const id of workflowIds) {
    const workflow = await exportForSharing(id);
    package.workflows.push(workflow);

    // Collect credential types
    workflow.nodes.forEach(node => {
      if (node.credentials) {
        Object.keys(node.credentials).forEach(type => {
          allCredentialTypes.add(type);
        });
      }
    });
  }

  // Add credential instructions
  if (allCredentialTypes.size > 0) {
    package.instructions.push({
      step: 1,
      title: "Create Credentials",
      details: `Create the following credential types in your n8n instance: ${[...allCredentialTypes].join(', ')}`
    });
  }

  package.instructions.push({
    step: 2,
    title: "Import Workflows",
    details: "Import each workflow JSON in the 'workflows' array"
  });

  package.instructions.push({
    step: 3,
    title: "Configure Credentials",
    details: "Assign credentials to nodes in each imported workflow"
  });

  package.instructions.push({
    step: 4,
    title: "Test",
    details: "Test each workflow before activating"
  });

  return package;
}
```

### Generate Import Instructions

```javascript
function generateImportInstructions(workflowJson) {
  const instructions = [];

  instructions.push("1. Copy the workflow JSON below");
  instructions.push("2. In n8n, go to Workflows → Import from File or URL");
  instructions.push("3. Paste the JSON and import");

  // Add credential-specific instructions
  const credTypes = new Set();
  workflowJson.nodes.forEach(node => {
    if (node.credentials) {
      Object.keys(node.credentials).forEach(type => credTypes.add(type));
    }
  });

  if (credTypes.size > 0) {
    instructions.push(`4. Create credentials for: ${[...credTypes].join(', ')}`);
    instructions.push("5. Open each node and select the appropriate credential");
  }

  instructions.push("6. Test the workflow manually before activating");

  return instructions;
}
```

---

## Environment Adaptation

### Replace URLs for Environment

```javascript
async function adaptForEnvironment(workflowJson, envConfig) {
  const adapted = JSON.parse(JSON.stringify(workflowJson));

  adapted.nodes = adapted.nodes.map(node => {
    // Replace URLs
    if (node.parameters?.url) {
      Object.entries(envConfig.urlReplacements || {}).forEach(([from, to]) => {
        node.parameters.url = node.parameters.url.replace(from, to);
      });
    }

    // Replace channels
    if (node.parameters?.channel) {
      const channelMap = envConfig.channelMap || {};
      if (channelMap[node.parameters.channel]) {
        node.parameters.channel = channelMap[node.parameters.channel];
      }
    }

    return node;
  });

  return adapted;
}

// Usage
const adapted = await adaptForEnvironment(workflow, {
  urlReplacements: {
    "https://api.staging.example.com": "https://api.production.example.com"
  },
  channelMap: {
    "#dev-alerts": "#prod-alerts"
  }
});
```

---

## Summary

1. **Export** workflows with `n8n_get_workflow`, removing sensitive data
2. **Import** using `n8n_create_workflow` with validation
3. **Migrate** by exporting, adapting, and importing to new instance
4. **Version** track with `n8n_workflow_versions`
5. **Share** by creating packages with instructions
6. **Adapt** workflows for different environments with URL/channel mappings
