# Node Interoperability — Python Output for Downstream Nodes

**Purpose**: Format Python Code node output for consumption by specific downstream n8n nodes.

---

## General Output Rules

Every Python Code node must return a list of dicts with `"json"` keys:

```python
# ✅ Always return this format
return [{"json": {"field": "value"}}]

# For multiple items
return [
    {"json": {"id": 1, "name": "Alice"}},
    {"json": {"id": 2, "name": "Bob"}}
]
```

---

## Output for Specific Downstream Nodes

### For IF Node

The IF node checks field values. Ensure the fields it checks exist and have the right type:

```python
# Output that works with IF node checking $json.isValid == true
return [{"json": {
    "isValid": True,           # Boolean — not string "true"
    "score": 85,               # Number — not string "85"
    "category": "premium"      # String — for equals comparison
}}]
```

### For Set Node

Set node maps fields. Output clean, flat JSON:

```python
# ✅ Good: Flat structure, easy to map
return [{"json": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com"
}}]

# ⚠️ Be careful with nested objects — Set node requires bracket notation for nested access
return [{"json": {
    "user": {"name": "John", "email": "john@example.com"}
}}]
# Set node access: {{ $json.user.name }}
```

### For HTTP Request Node

Prepare data as the HTTP Request node expects:

```python
# For URL parameters
return [{"json": {
    "url": "https://api.example.com/users",
    "queryParam1": "value1",
    "queryParam2": "value2"
}}]
# HTTP Request uses: {{ $json.url }} and query params {{ $json.queryParam1 }}

# For POST body
return [{"json": {
    "name": "John Doe",
    "email": "john@example.com",
    "amount": 99.99  # Number, not string
}}]
# HTTP Request body field: {{ $json }}
```

### For Slack Node

```python
# Simple message
return [{"json": {
    "channel": "#notifications",
    "text": "Order #12345 has been processed."
}}]

# With Block Kit (advanced formatting)
return [{"json": {
    "channel": "#notifications",
    "text": "Order Update",  # Fallback text
    "blocks": [
        {
            "type": "section",
            "text": {
                "type": "mrkdwn",
                "text": "*Order #12345* has been processed.\n>Amount: $99.99\n>Status: Completed"
            }
        }
    ]
}}]
```

### For Database Nodes (Postgres, MySQL)

```python
# For parameterized queries — output values as a list
return [{"json": {
    "email": "john@example.com",
    "name": "John Doe",
    "amount": 99.99,    # Ensure correct type for DB column
    "isActive": True,    # Boolean for boolean columns
    "createdAt": "2025-01-15T14:30:00Z"  # ISO string for timestamp
}}]
# Query: INSERT INTO users (email, name, amount) VALUES ($1, $2, $3)
# Parameters: {{ [$json.email, $json.name, $json.amount] }}

# For batch insert — each item becomes one row
items = _input.all()
return [{"json": {
    "email": item.json.get("email"),
    "name": item.json.get("name"),
    "amount": float(item.json.get("amount", 0))
}} for item in items]
```

### For Google Sheets Node

```python
# Each field maps to a column header
return [{"json": {
    "Name": "John Doe",          # Column A header: "Name"
    "Email": "john@example.com", # Column B header: "Email"
    "Amount": 99.99,             # Column C header: "Amount"
    "Date": "2025-01-15"         # Column D header: "Date"
}}]
# Google Sheets maps JSON keys to column headers
```

### For Email/SMTP Node

```python
return [{"json": {
    "to": "recipient@example.com",
    "subject": "Your Report is Ready",
    "html": "<h1>Monthly Report</h1><p>See details below...</p>",
    "text": "Monthly Report\nSee details below..."  # Plain text fallback
}}]
```

---

## Multiple Outputs (Routing)

Python Code nodes can return multiple outputs for routing:

```python
items = _input.all()
output_1 = []  # e.g., valid items
output_2 = []  # e.g., invalid items

for item in items:
    if item.json.get("valid"):
        output_1.append({"json": item.json})
    else:
        output_2.append({"json": item.json})

# Return list of lists — each inner list goes to a different output
return [output_1, output_2]
```

In the workflow, connect:
- Output 0 → next node for valid items
- Output 1 → next node for invalid items

---

## Type Checklist Before Output

Before returning data, ensure:

```python
import json
from datetime import datetime

def prepare_for_output(record):
    """Ensure all values are JSON-serializable."""
    prepared = {}
    for key, value in record.items():
        if isinstance(value, datetime):
            prepared[key] = value.isoformat()
        elif isinstance(value, set):
            prepared[key] = list(value)
        elif isinstance(value, bytes):
            prepared[key] = value.decode("utf-8", errors="replace")
        elif value is None:
            prepared[key] = None  # JSON null
        else:
            prepared[key] = value
    return prepared

items = _input.all()
return [{"json": prepare_for_output(item.json)} for item in items]
```

---

## Summary

1. **Always return** `[{"json": {...}}]` format
2. **Match types** to downstream expectations (boolean, number, string)
3. **Flat structures** are easier for downstream nodes to consume
4. **ISO format strings** for dates/timestamps
5. **Serialize** datetime, sets, bytes before returning
6. **Multiple outputs** via list of lists: `return [output1, output2]`
7. **Test** by checking what the downstream node actually receives
