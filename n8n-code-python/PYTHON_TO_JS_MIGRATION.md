# Python to JavaScript Migration Guide

**Purpose**: Side-by-side conversion guide from Python Code node patterns to JavaScript equivalents.

---

## Why Migrate?

JavaScript is recommended for 95% of n8n Code node use cases because:
- Better supported (more features, fewer limitations)
- Access to `$helpers.httpRequest` (no HTTP in Python)
- Access to `$getWorkflowStaticData` (limited in Python)
- Fewer runtime issues and better error messages

---

## Data Access Conversion Table

| Python | JavaScript |
|--------|-----------|
| `_input.all()` | `$input.all()` |
| `_input.first()` | `$input.first()` |
| `_input.item` | `$input.item` |
| `_json` | `$json` |
| `_node["Name"].json` | `$node["Name"].json` |
| `_execution.id` | `$execution.id` |
| `_workflow.id` | `$workflow.id` |
| `_env.VAR_NAME` | `$env.VAR_NAME` |

---

## Pattern-by-Pattern Migration

### 1. Basic Item Processing

**Python:**
```python
items = _input.all()
results = []
for item in items:
    data = item.json
    results.append({
        "json": {
            "name": data.get("first_name", "") + " " + data.get("last_name", ""),
            "email": data.get("email", "").lower().strip()
        }
    })
return results
```

**JavaScript:**
```javascript
const items = $input.all();
return items.map(item => ({
  json: {
    name: `${item.json.first_name || ''} ${item.json.last_name || ''}`.trim(),
    email: (item.json.email || '').toLowerCase().trim()
  }
}));
```

### 2. Filtering

**Python:**
```python
items = _input.all()
return [item for item in items if item.json.get("status") == "active"]
```

**JavaScript:**
```javascript
return $input.all().filter(item => item.json.status === 'active');
```

### 3. Grouping / Group By

**Python:**
```python
from collections import defaultdict
items = _input.all()
groups = defaultdict(list)
for item in items:
    key = item.json.get("category", "other")
    groups[key].append(item.json)
return [{"json": {"category": k, "items": v, "count": len(v)}} for k, v in groups.items()]
```

**JavaScript:**
```javascript
const items = $input.all();
const groups = {};
for (const item of items) {
  const key = item.json.category || 'other';
  if (!groups[key]) groups[key] = [];
  groups[key].push(item.json);
}
return Object.entries(groups).map(([k, v]) => ({
  json: { category: k, items: v, count: v.length }
}));
```

### 4. Regex Processing

**Python:**
```python
import re
items = _input.all()
results = []
for item in items:
    text = item.json.get("content", "")
    emails = re.findall(r'[\w.+-]+@[\w-]+\.[\w.]+', text)
    urls = re.findall(r'https?://[^\s<>"]+', text)
    results.append({"json": {"emails": emails, "urls": urls}})
return results
```

**JavaScript:**
```javascript
const items = $input.all();
return items.map(item => {
  const text = item.json.content || '';
  const emails = text.match(/[\w.+-]+@[\w-]+\.[\w.]+/g) || [];
  const urls = text.match(/https?:\/\/[^\s<>"]+/g) || [];
  return { json: { emails, urls } };
});
```

### 5. Date/Time Operations

**Python:**
```python
from datetime import datetime, timedelta
now = datetime.now()
yesterday = now - timedelta(days=1)
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
return [{"json": {"now": formatted, "yesterday": yesterday.strftime("%Y-%m-%d")}}]
```

**JavaScript:**
```javascript
const now = DateTime.now();
const yesterday = now.minus({ days: 1 });
return [{
  json: {
    now: now.toFormat('yyyy-MM-dd HH:mm:ss'),
    yesterday: yesterday.toFormat('yyyy-MM-dd')
  }
}];
```

### 6. JSON Parsing / Handling

**Python:**
```python
import json
data = json.loads(item.json.get("raw_json", "{}"))
result = json.dumps(data, indent=2)
```

**JavaScript:**
```javascript
const data = JSON.parse(item.json.raw_json || '{}');
const result = JSON.stringify(data, null, 2);
```

### 7. Safe Nested Access

**Python:**
```python
value = item.json.get("user", {}).get("profile", {}).get("name", "Unknown")
```

**JavaScript:**
```javascript
const value = item.json.user?.profile?.name || 'Unknown';
```

### 8. String Operations

**Python:**
```python
text = "  Hello, World  "
text.strip()          # "Hello, World"
text.lower()          # "  hello, world  "
text.upper()          # "  HELLO, WORLD  "
text.replace(",", ";")
text.split(",")
",".join(["a", "b"])  # "a,b"
```

**JavaScript:**
```javascript
const text = "  Hello, World  ";
text.trim();           // "Hello, World"
text.toLowerCase();    // "  hello, world  "
text.toUpperCase();    // "  HELLO, WORLD  "
text.replace(",", ";");
text.split(",");
["a", "b"].join(",");  // "a,b"
```

### 9. Hashing

**Python:**
```python
import hashlib
hash_value = hashlib.sha256(text.encode()).hexdigest()
```

**JavaScript:**
```javascript
const crypto = require('crypto');
const hashValue = crypto.createHash('sha256').update(text).digest('hex');
```

### 10. HTTP Requests (Python Can't Do This!)

**Python:** Not available — no external libraries.

**JavaScript:**
```javascript
const data = await $helpers.httpRequest({
  method: 'GET',
  url: 'https://api.example.com/data',
  headers: { 'Authorization': 'Bearer ' + $json.token }
});
return [{ json: data }];
```

This is the **#1 reason to use JavaScript** — Python Code nodes cannot make HTTP requests.

---

## Key Syntax Differences

| Operation | Python | JavaScript |
|-----------|--------|-----------|
| None check | `if x is None:` | `if (x === null \|\| x === undefined)` |
| Falsy check | `if not x:` | `if (!x)` |
| Dict/Object literal | `{"key": "value"}` | `{ key: "value" }` |
| String format | `f"Hello {name}"` | `` `Hello ${name}` `` |
| List comprehension | `[x for x in items]` | `items.map(x => x)` |
| Filter | `[x for x in items if x > 0]` | `items.filter(x => x > 0)` |
| Type check | `isinstance(x, str)` | `typeof x === 'string'` |
| Length | `len(items)` | `items.length` |
| Range loop | `for i in range(10):` | `for (let i = 0; i < 10; i++)` |
| Dictionary get | `d.get("key", default)` | `d.key \|\| default` or `d.key ?? default` |
| Try/except | `try: ... except Exception as e:` | `try { ... } catch (error) { ... }` |

---

## Summary

For most use cases, the JavaScript equivalent is shorter and more capable. Migrate to JavaScript when:
1. You need HTTP requests ($helpers.httpRequest)
2. You need persistent storage ($getWorkflowStaticData)
3. You want better error messages and debugging
4. You want access to the full n8n API ($execution, $workflow, etc.)

Keep Python only for:
1. Complex regex processing where Python's re module is more comfortable
2. Statistical calculations using the statistics module
3. When the developer is significantly more productive in Python
