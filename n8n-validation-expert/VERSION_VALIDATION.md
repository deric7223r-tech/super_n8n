# Version Validation

**Purpose**: Validate node type versions, handle version mismatches, and understand version-specific parameter differences in n8n workflows.

---

## Understanding Node Versions

Every n8n node has a `typeVersion` property that determines its behavior and available parameters.

```javascript
{
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.2,  // Current version
  "parameters": { ... }
}
```

**Why versions matter**:
- Different versions have different parameters
- Older workflows may use deprecated versions
- New features require minimum versions
- Breaking changes between major versions

---

## Common Version Errors

### 1. Invalid Version for Node Type

**Error**: `Node version X not found for type Y`

**Cause**: Workflow references a version that doesn't exist.

```javascript
// ❌ Invalid - version 5 doesn't exist
{
  type: "n8n-nodes-base.httpRequest",
  typeVersion: 5
}

// ✅ Valid versions (as of n8n 1.x)
typeVersion: 1    // Legacy
typeVersion: 2    // Improved
typeVersion: 3    // Modern
typeVersion: 4.2  // Latest
```

**Fix**: Use a valid version for the node type.

---

### 2. Deprecated Parameter in New Version

**Error**: `Parameter 'X' is not valid for version Y`

**Common examples**:

| Node | Old Parameter | New Parameter | Version Change |
|------|---------------|---------------|----------------|
| HTTP Request | `bodyParametersUi` | `sendBody` + `body` | v1 → v3 |
| Set | `values` | `assignments` | v2 → v3 |
| Webhook | `responseCode` | `responseData.responseCode` | v1 → v2 |

**Fix**: Update parameters to match the version.

---

### 3. Missing Required Parameter (Version-Specific)

**Error**: `Required parameter 'X' missing`

**Cause**: New version added required parameters.

```javascript
// Version 1: simple
{
  type: "n8n-nodes-base.httpRequest",
  typeVersion: 1,
  parameters: {
    url: "https://api.example.com"
  }
}

// Version 4: more explicit
{
  type: "n8n-nodes-base.httpRequest",
  typeVersion: 4.2,
  parameters: {
    url: "https://api.example.com",
    method: "GET",  // Now required to be explicit
    authentication: "none"  // Now required
  }
}
```

---

## Version Migration Guide

### HTTP Request Node

**v1 → v4 Migration**:

```javascript
// Version 1 (Legacy)
{
  typeVersion: 1,
  parameters: {
    url: "https://api.example.com/data",
    method: "POST",
    jsonParameters: true,
    bodyParametersJson: '{"key": "value"}'
  }
}

// Version 4.2 (Current)
{
  typeVersion: 4.2,
  parameters: {
    url: "https://api.example.com/data",
    method: "POST",
    sendBody: true,
    bodyContentType: "json",
    body: {
      json: {"key": "value"}
    }
  }
}
```

**Key changes v1 → v4**:
- `jsonParameters` → `bodyContentType: "json"`
- `bodyParametersJson` → `body.json`
- `headerParametersJson` → `headers`
- `queryParametersJson` → `qs`
- Added explicit `authentication` parameter

---

### Set Node

**v2 → v3 Migration**:

```javascript
// Version 2 (Legacy)
{
  typeVersion: 2,
  parameters: {
    values: {
      string: [
        { name: "field1", value: "value1" }
      ],
      number: [
        { name: "count", value: 42 }
      ]
    }
  }
}

// Version 3 (Current)
{
  typeVersion: 3,
  parameters: {
    mode: "manual",
    assignments: {
      assignments: [
        { name: "field1", value: "value1", type: "string" },
        { name: "count", value: 42, type: "number" }
      ]
    }
  }
}
```

**Key changes v2 → v3**:
- `values.string[]` / `values.number[]` → unified `assignments.assignments[]`
- Added `type` field to each assignment
- Added `mode` parameter (`manual`, `raw`)

---

### Webhook Node

**v1 → v2 Migration**:

```javascript
// Version 1 (Legacy)
{
  typeVersion: 1,
  parameters: {
    httpMethod: "POST",
    path: "webhook-path",
    responseCode: 200,
    responseData: "firstEntryJson"
  }
}

// Version 2 (Current)
{
  typeVersion: 2,
  parameters: {
    httpMethod: "POST",
    path: "webhook-path",
    responseMode: "onReceived",
    responseData: {
      responseCode: 200
    }
  }
}
```

**Key changes v1 → v2**:
- `responseCode` moved inside `responseData` object
- Added `responseMode` parameter

---

### IF Node

**v1 → v2 Migration**:

```javascript
// Version 1 (Legacy)
{
  typeVersion: 1,
  parameters: {
    conditions: {
      string: [
        {
          value1: "={{$json.status}}",
          operation: "equals",
          value2: "active"
        }
      ]
    }
  }
}

// Version 2 (Current)
{
  typeVersion: 2,
  parameters: {
    conditions: {
      options: {
        combineConditions: "and"
      },
      conditions: [
        {
          leftValue: "={{ $json.status }}",
          rightValue: "active",
          operator: {
            type: "string",
            operation: "equals"
          }
        }
      ]
    }
  }
}
```

**Key changes v1 → v2**:
- `value1` → `leftValue`
- `value2` → `rightValue`
- `operation` → `operator.operation`
- Separate `operator.type` for type-specific operations
- Added `combineConditions` option

---

## Version Detection

### Check Node Version in Workflow JSON

```javascript
// Workflow JSON structure
{
  "nodes": [
    {
      "name": "HTTP Request",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,  // ← Check this
      "parameters": { ... }
    }
  ]
}
```

### Identifying Version Issues

**Symptoms of version mismatch**:
1. Workflow imports but nodes show errors
2. Parameters appear but don't work
3. "Unknown parameter" warnings
4. Node executes differently than expected

---

## Validation Rules by Version

### HTTP Request Versions

| Version | Key Parameters | Notes |
|---------|----------------|-------|
| 1 | `jsonParameters`, `bodyParametersJson` | Legacy format |
| 2 | Transitional | Rarely used |
| 3 | `sendBody`, `body` | Modern format |
| 4.x | `sendBody`, `body`, `authentication` | Current |

### Set Node Versions

| Version | Key Parameters | Notes |
|---------|----------------|-------|
| 1 | `keepOnlySet`, `values` | Very old |
| 2 | `values.string[]`, `values.number[]` | Typed arrays |
| 3 | `assignments.assignments[]`, `mode` | Unified, current |

### Code Node Versions

| Version | Key Parameters | Notes |
|---------|----------------|-------|
| 1 | `functionCode` | Legacy syntax |
| 2 | `jsCode`, `mode` | Modern, current |

---

## Version Compatibility Matrix

### n8n Version → Node Versions Available

| n8n Version | HTTP Request | Set | Code | IF |
|-------------|--------------|-----|------|-----|
| 0.x (old) | 1, 2 | 1, 2 | 1 | 1 |
| 1.0 - 1.20 | 1-4 | 1-3 | 1-2 | 1-2 |
| 1.20+ | 1-4.2 | 1-3.4 | 1-2 | 1-2 |

**Note**: Older node versions remain available for backward compatibility.

---

## Handling Version Mismatches

### Option 1: Update Node Version (Recommended)

1. Update `typeVersion` to latest
2. Migrate parameters to new format
3. Test workflow execution

### Option 2: Keep Legacy Version

Sometimes keeping the old version is safer:
- Complex workflows with many dependencies
- Limited time for testing
- Version works correctly

```javascript
// Explicitly keep old version
{
  type: "n8n-nodes-base.httpRequest",
  typeVersion: 1,  // Keep legacy
  parameters: { ... }  // Use legacy params
}
```

### Option 3: Gradual Migration

1. Duplicate the workflow
2. Update nodes one at a time
3. Test each change
4. Deploy when fully validated

---

## Validation Checklist

### Before Importing Workflow

- [ ] Check source n8n version vs target version
- [ ] Identify nodes with outdated versions
- [ ] Note any deprecated parameters

### After Importing Workflow

- [ ] Open each node to check for warnings
- [ ] Verify parameter values transferred correctly
- [ ] Test execution with sample data
- [ ] Check output matches expectations

### Version Upgrade Checklist

- [ ] Backup original workflow
- [ ] Update `typeVersion` in node
- [ ] Migrate parameters to new format
- [ ] Remove deprecated parameters
- [ ] Add any new required parameters
- [ ] Test node individually
- [ ] Test full workflow

---

## Error Messages Reference

| Message | Meaning | Fix |
|---------|---------|-----|
| `Unknown node version` | Version doesn't exist | Use valid version |
| `Parameter 'X' unknown` | Param not in this version | Update or remove param |
| `Required parameter missing` | New version needs param | Add required param |
| `Deprecated parameter` | Param removed in version | Migrate to new format |
| `Value not allowed` | Param value changed | Check allowed values |

---

## Best Practices

1. **Use latest stable versions** for new workflows
2. **Don't mix versions** of the same node type in one workflow
3. **Document version requirements** when sharing workflows
4. **Test after n8n upgrades** — node versions may change
5. **Keep backups** before version migrations
6. **Read changelogs** for breaking changes

---

## Summary

1. **typeVersion** determines node behavior and parameters
2. **Different versions** have different parameter structures
3. **Migration** requires updating both version number AND parameters
4. **Validation** should check version compatibility with parameters
5. **Keep older versions** when migration is risky or complex
6. **Test thoroughly** after any version changes
