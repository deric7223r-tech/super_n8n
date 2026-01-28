# Expression Editor Guide

**Purpose**: How to use n8n's built-in expression editor effectively for writing, testing, and debugging expressions.

---

## Accessing the Expression Editor

1. Click on any input field in a node configuration
2. Click the **`=`** button (or the expression toggle) to switch to expression mode
3. The expression editor opens with a text input and a preview panel

**Visual indicator**: When a field is in expression mode, it shows an orange/yellow background instead of white.

---

## Editor Features

### Live Preview

As you type, the editor shows the evaluated result in real time:

```
Expression: {{ $json.name }}
Preview:    "John Doe"          (shows actual value from test data)

Expression: {{ $json.amount * 1.1 }}
Preview:    110                 (calculated result)

Expression: {{ $json.missingField }}
Preview:    undefined           (field doesn't exist)
```

### Auto-Complete

The editor provides suggestions as you type:
- `$json.` → lists available fields from input data
- `$node["` → lists available node names
- `$now.` → lists DateTime methods
- `.to` → lists string/number methods

### Input Data Panel

The left panel shows the available data:
- **Current item** ($json) — fields from the input data
- **Other nodes** — data from previous nodes in the workflow
- **Built-in variables** — $now, $execution, $workflow, etc.

---

## Step-by-Step Expression Writing

### Step 1: Run the Workflow First

Before writing expressions, execute the workflow (or at least the upstream nodes) so the editor has real data to show.

**Without test data**: Expression editor shows "No data" — you're writing blind.

**With test data**: Expression editor shows actual values — you can verify as you type.

### Step 2: Start Simple

```
// Start with just the field access
{{ $json.email }}
// Preview: "john@example.com" ✅

// Then add transformations
{{ $json.email.toLowerCase() }}
// Preview: "john@example.com" ✅

// Then add more complexity
{{ $json.email.toLowerCase().split("@")[1] }}
// Preview: "example.com" ✅
```

### Step 3: Check for Undefined

If the preview shows `undefined`, the field path is wrong:

```
{{ $json.user.email }}           // Preview: undefined
// → Either "user" doesn't exist or it doesn't have "email"

// Debug: check parent first
{{ $json.user }}                 // Preview: undefined
// → "user" doesn't exist. Check field names in the data panel.

// Maybe it's nested differently?
{{ $json.body.user.email }}      // Preview: "john@example.com" ✅
```

---

## Common Editor Patterns

### Testing Field Existence

```
// In the editor, type:
{{ $json.fieldName }}
// If preview shows "undefined" → field doesn't exist
// If preview shows "" → field exists but is empty string
// If preview shows null → field exists but is null
```

### Comparing with Static Values

```
{{ $json.status === "active" }}
// Preview: true    → condition is met
// Preview: false   → condition is not met
```

### Checking Types

```
{{ typeof $json.amount }}
// Preview: "number"   → it's a number
// Preview: "string"   → it's a string (may need parseInt/parseFloat)
// Preview: "object"   → it's an object or array
// Preview: "undefined" → field doesn't exist
```

---

## Debugging Common Issues

### Issue: "Expression could not be evaluated"

**Cause**: Syntax error in the expression.

**Fix**: Check for:
- Missing closing `}}` braces
- Unmatched parentheses
- Invalid JavaScript syntax

```
❌ {{ $json.name }           → Missing closing }}
❌ {{ $json.items.filter(i => i.active }  → Missing closing )
✅ {{ $json.items.filter(i => i.active) }}
```

### Issue: Shows "[object Object]"

**Cause**: Trying to display an object as a string.

**Fix**: Access specific fields or use JSON.stringify:

```
❌ {{ $json.user }}           → "[object Object]"
✅ {{ $json.user.name }}      → "John Doe"
✅ {{ JSON.stringify($json.user) }}  → '{"name":"John Doe","email":"..."}'
```

### Issue: Shows "undefined"

**Cause**: Field doesn't exist at that path.

**Debug steps**:
1. Check `{{ Object.keys($json) }}` to see available fields
2. Check `{{ $json }}` to see the full data structure
3. Try parent path: `{{ $json.user }}` before `{{ $json.user.name }}`
4. Check for typos in field names (case-sensitive!)

### Issue: Shows "NaN"

**Cause**: Math operation on a non-number.

**Fix**: Parse the value first:

```
❌ {{ $json.amount * 2 }}     → NaN (amount is string "100")
✅ {{ Number($json.amount) * 2 }}  → 200
✅ {{ parseFloat($json.amount) * 2 }}  → 200
```

### Issue: Shows Empty String

**Cause**: Field exists but is empty, or concatenation with undefined.

```
{{ $json.firstName + " " + $json.middleName + " " + $json.lastName }}
// If middleName is undefined → "John undefined Doe"

// Fix: Use defaults
{{ ($json.firstName || "") + " " + ($json.middleName ? $json.middleName + " " : "") + ($json.lastName || "") }}
```

---

## Expression vs Fixed Value Toggle

Each field can switch between:
- **Fixed value** (white background) — literal value, no evaluation
- **Expression** (orange background) — evaluated with `{{ }}`

**When to use fixed**:
- Static strings: "hello"
- Static numbers: 100
- Dropdown selections

**When to use expression**:
- Dynamic values from data: `{{ $json.email }}`
- Calculations: `{{ $json.price * 1.1 }}`
- Conditional values: `{{ $json.active ? "Yes" : "No" }}`

---

## Tips for the Expression Editor

1. **Run upstream nodes first** — gives the editor real data to preview
2. **Start simple, build up** — add complexity one step at a time
3. **Use the data panel** — click fields to insert them automatically
4. **Check typeof** when math doesn't work — the value might be a string
5. **Use optional chaining** (`?.`) to avoid "cannot read property of undefined"
6. **Copy-paste from other fields** — reuse working expressions as templates

---

## Summary

1. **Toggle expression mode** with the `=` button
2. **Live preview** shows results as you type
3. **Run upstream nodes first** for real data in the preview
4. Debug with: `typeof`, `Object.keys()`, parent path checks
5. Common fixes: parse numbers, add defaults for undefined, use optional chaining
6. Keep expressions readable — switch to Code node for complex logic
