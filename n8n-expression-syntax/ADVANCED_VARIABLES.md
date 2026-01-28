# Advanced Built-in Variables

**Purpose**: Reference for $execution, $workflow, $prevNode, $runIndex, $itemIndex, $binary, and other advanced variables available in n8n expressions.

---

## Execution Variables

### $execution

Information about the current workflow execution:

```
{{ $execution.id }}           → "12345" (unique execution ID)
{{ $execution.mode }}         → "trigger" | "manual" | "retry" | "integrated"
{{ $execution.resumeUrl }}    → URL to resume a paused execution (Wait node)
```

**Use cases**:
```
// Log execution ID for tracing
{{ "Execution: " + $execution.id }}

// Conditional behavior in test vs production
{{ $execution.mode === "manual" ? "TEST" : "PRODUCTION" }}

// Build execution link for alerts
{{ "https://n8n.example.com/execution/" + $execution.id }}
```

### $workflow

Information about the current workflow:

```
{{ $workflow.id }}            → "100" (workflow ID)
{{ $workflow.name }}          → "My Workflow"
{{ $workflow.active }}        → true | false
```

**Use cases**:
```
// Include workflow name in notifications
{{ "Alert from workflow: " + $workflow.name }}

// Build a unique key
{{ $workflow.id + "-" + $execution.id }}
```

---

## Item Variables

### $itemIndex

Zero-based index of the current item being processed:

```
{{ $itemIndex }}              → 0, 1, 2, 3, ...
```

**Use cases**:
```
// Generate row numbers
{{ $itemIndex + 1 }}

// Apply different logic to first item
{{ $itemIndex === 0 ? "First item" : "Not first" }}

// Create sequential IDs
{{ "ITEM-" + String($itemIndex).padStart(4, "0") }}
// → "ITEM-0000", "ITEM-0001", etc.
```

### $runIndex

How many times the current node has been executed (useful in loops):

```
{{ $runIndex }}               → 0 (first run), 1 (second run), ...
```

**Use cases**:
```
// Track loop iterations
{{ "Loop iteration: " + $runIndex }}

// Limit loops
{{ $runIndex < 10 }}  // Use in IF node to stop after 10 iterations
```

---

## Previous Node

### $prevNode

Information about the node that passed data to the current node:

```
{{ $prevNode.name }}          → "HTTP Request"
{{ $prevNode.outputIndex }}   → 0 (which output the data came from)
{{ $prevNode.runIndex }}      → 0 (which run of the previous node)
```

**Use cases**:
```
// Log where data came from
{{ "Data from: " + $prevNode.name }}

// Check which branch (output) data came from
{{ $prevNode.outputIndex === 0 ? "True branch" : "False branch" }}
```

---

## Binary Data

### $binary

Access binary (file) data attached to the current item:

```
{{ $binary.data.fileName }}       → "report.csv"
{{ $binary.data.mimeType }}       → "text/csv"
{{ $binary.data.fileSize }}       → 1024
{{ $binary.data.fileExtension }}  → "csv"
```

**Custom binary property names**:
```
// If binary is stored under "attachment" instead of "data"
{{ $binary.attachment.fileName }}
{{ $binary.attachment.mimeType }}
```

**Use cases**:
```
// Display file info
{{ "File: " + $binary.data.fileName + " (" + $binary.data.fileSize + " bytes)" }}

// Check file type before processing
{{ $binary.data.mimeType === "text/csv" ? "CSV file" : "Other" }}
```

---

## Environment & Time

### $env

Access environment variables:

```
{{ $env.API_BASE_URL }}       → "https://api.example.com"
{{ $env.NODE_ENV }}           → "production"
{{ $env.N8N_WEBHOOK_URL }}    → "https://n8n.example.com/webhook"
```

### $now

Current date/time (Luxon DateTime object):

```
{{ $now }}                    → Current ISO datetime
{{ $now.toISO() }}            → "2025-01-15T14:30:00.000+00:00"
{{ $now.toFormat("yyyy-MM-dd") }} → "2025-01-15"
{{ $now.toMillis() }}         → 1705325400000 (Unix timestamp ms)
{{ $now.toUnixInteger() }}    → 1705325400 (Unix timestamp seconds)
```

### $today

Start of today (midnight):

```
{{ $today }}                  → Today at 00:00:00
{{ $today.toISO() }}          → "2025-01-15T00:00:00.000+00:00"
```

---

## Node Reference Variables

### $node

Access data from any node by name:

```
{{ $node["Node Name"].json.fieldName }}
{{ $node["HTTP Request"].json.data }}
{{ $node["Get Users"].json.users[0].email }}
```

### $("Node Name")

Shorthand syntax (equivalent to $node):

```
{{ $("HTTP Request").item.json.data }}
{{ $("Get Users").first().json.email }}
{{ $("Webhook").all()[0].json.body }}
```

---

## Special Variables

### $input

Data from the previous node (most common):

```
{{ $input.first().json.fieldName }}   → First item's field
{{ $input.last().json.fieldName }}    → Last item's field
{{ $input.all().length }}             → Number of items
{{ $input.item.json.fieldName }}      → Current item (in loops)
```

### $json

Shorthand for current item's JSON data:

```
{{ $json.email }}                     → Direct field access
{{ $json["field with spaces"] }}      → Bracket notation for special names
{{ $json.nested.deep.value }}         → Nested access
```

### $parameter

Access the current node's own parameter values:

```
{{ $parameter.url }}                  → Value of the "url" parameter
{{ $parameter.method }}               → Value of the "method" parameter
```

---

## Quick Reference Table

| Variable | Returns | Example |
|----------|---------|---------|
| `$json` | Current item's JSON | `{{ $json.email }}` |
| `$input` | Previous node's output | `{{ $input.first().json }}` |
| `$node["Name"]` | Specific node's output | `{{ $node["HTTP"].json.data }}` |
| `$execution.id` | Execution ID | `{{ $execution.id }}` |
| `$execution.mode` | Execution mode | `{{ $execution.mode }}` |
| `$workflow.id` | Workflow ID | `{{ $workflow.id }}` |
| `$workflow.name` | Workflow name | `{{ $workflow.name }}` |
| `$itemIndex` | Current item index | `{{ $itemIndex }}` |
| `$runIndex` | Current run index (loops) | `{{ $runIndex }}` |
| `$prevNode.name` | Previous node's name | `{{ $prevNode.name }}` |
| `$binary.data` | Binary data metadata | `{{ $binary.data.fileName }}` |
| `$env.VAR` | Environment variable | `{{ $env.API_URL }}` |
| `$now` | Current DateTime | `{{ $now.toISO() }}` |
| `$today` | Today at midnight | `{{ $today.toISO() }}` |
| `$parameter` | Current node's params | `{{ $parameter.url }}` |

---

## Common Gotchas

### 1. $node Requires Exact Name Match
❌ `{{ $node["http request"].json }}` — wrong case
✅ `{{ $node["HTTP Request"].json }}` — exact match required

### 2. $itemIndex Only Works in Certain Contexts
Not available in all nodes — works in Set node and nodes that process items individually.

### 3. $binary May Not Exist
Always check before accessing: `{{ $binary?.data?.fileName || "No file" }}`

---

## Summary

1. **$execution** — execution ID, mode, resume URL
2. **$workflow** — workflow ID, name, active status
3. **$itemIndex / $runIndex** — position tracking in loops
4. **$prevNode** — which node sent the data
5. **$binary** — file metadata (name, type, size)
6. **$env** — environment variables
7. **$now / $today** — current date/time
