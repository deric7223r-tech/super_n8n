# Python Type Handling in n8n

**Purpose**: Understand Python-specific type conversion gotchas when working with n8n's JSON-based data model.

---

## How n8n Handles Python Types

n8n converts between Python and JSON automatically, but some conversions are lossy or surprising.

### Type Mapping

| Python Type | JSON Type | Notes |
|-------------|-----------|-------|
| `str` | string | Direct mapping |
| `int` | number | Direct mapping |
| `float` | number | Direct mapping |
| `bool` (True/False) | boolean (true/false) | Case changes! |
| `None` | null | Case changes! |
| `list` | array | Direct mapping |
| `dict` | object | Direct mapping |
| `datetime` | string | Must serialize manually |
| `set` | NOT SUPPORTED | Convert to list first |
| `tuple` | array | Converted to list |
| `bytes` | NOT SUPPORTED | Convert to base64 string |

---

## Common Type Issues

### 1. None vs null

Python's `None` becomes JSON's `null`:

```python
# ✅ Works — None becomes null in JSON
return [{"json": {"value": None}}]
# Output: {"value": null}

# ⚠️ Check for None (not "null" string)
value = item.json.get("field")
if value is None:
    value = "default"
```

### 2. Boolean Casing

Python `True`/`False` → JSON `true`/`false`:

```python
# ✅ Correct
return [{"json": {"active": True, "deleted": False}}]
# Output: {"active": true, "deleted": false}

# ❌ Wrong — string "true" is NOT boolean true
return [{"json": {"active": "true"}}]
# Output: {"active": "true"} — this is a STRING, not boolean
```

### 3. datetime Serialization

Python datetime is NOT JSON-serializable. Convert manually:

```python
from datetime import datetime

now = datetime.now()

# ❌ Wrong — datetime is not JSON serializable
return [{"json": {"timestamp": now}}]
# Error: Object of type datetime is not JSON serializable

# ✅ Correct — convert to ISO string
return [{"json": {"timestamp": now.isoformat()}}]
# Output: {"timestamp": "2025-01-15T14:30:00.000000"}

# ✅ Correct — custom format
return [{"json": {"timestamp": now.strftime("%Y-%m-%d %H:%M:%S")}}]
```

### 4. Numeric Precision

```python
# Integer vs float
return [{"json": {
    "integer": 42,          # JSON: 42 (number)
    "float": 3.14,          # JSON: 3.14 (number)
    "big_int": 9999999999999999  # May lose precision in JSON
}}]

# ⚠️ For currency, use integer cents or string
amount_dollars = 19.99
amount_cents = int(amount_dollars * 100)  # 1999
return [{"json": {"amount_cents": amount_cents}}]
```

### 5. Sets and Tuples

```python
# ❌ Wrong — sets are not JSON serializable
tags = {"python", "n8n", "automation"}
return [{"json": {"tags": tags}}]
# Error: Object of type set is not JSON serializable

# ✅ Correct — convert to list
tags = {"python", "n8n", "automation"}
return [{"json": {"tags": list(tags)}}]

# Tuples auto-convert to arrays
coords = (51.5, -0.12)
return [{"json": {"coords": coords}}]
# Output: {"coords": [51.5, -0.12]}
```

---

## Safe Type Conversion Patterns

### String to Number

```python
raw = item.json.get("amount", "0")

# Safe conversion
try:
    amount = float(raw)
except (ValueError, TypeError):
    amount = 0.0

# For integers
try:
    count = int(raw)
except (ValueError, TypeError):
    count = 0
```

### Any Type to String

```python
value = item.json.get("data")
text = str(value) if value is not None else ""
```

### String to Boolean

```python
raw = item.json.get("enabled", "false")
# Python truthy check on string — "false" is truthy!
# ❌ Wrong
enabled = bool(raw)  # True for ANY non-empty string including "false"

# ✅ Correct
enabled = str(raw).lower() in ("true", "1", "yes")
```

### Nested Dict Safe Access

```python
# ❌ Wrong — KeyError if any level is missing
name = item.json["user"]["profile"]["name"]

# ✅ Correct — safe chained access
user = item.json.get("user", {})
profile = user.get("profile", {}) if isinstance(user, dict) else {}
name = profile.get("name", "Unknown") if isinstance(profile, dict) else "Unknown"

# ✅ Simpler helper function
def safe_get(data, *keys, default=None):
    for key in keys:
        if isinstance(data, dict):
            data = data.get(key)
        else:
            return default
    return data if data is not None else default

name = safe_get(item.json, "user", "profile", "name", default="Unknown")
```

---

## Common Gotchas

### 1. String "true" vs Boolean True
❌ **Wrong**: Treating string from JSON as Python boolean
```python
if item.json.get("enabled"):  # "false" is truthy!
```

✅ **Correct**: Explicitly compare
```python
if item.json.get("enabled") == True:  # or str(val).lower() == "true"
```

### 2. Missing Key vs None Value
❌ **Wrong**: Not distinguishing between missing and None
```python
value = item.json["key"]  # KeyError if missing
```

✅ **Correct**: Use .get() with explicit default
```python
value = item.json.get("key")  # Returns None if missing
value = item.json.get("key", "default")  # Returns "default" if missing
```

### 3. Mutating Input Data
❌ **Wrong**: Modifying input items in-place
```python
items = _input.all()
items[0].json["new_field"] = "value"  # Modifies original!
```

✅ **Correct**: Create new items
```python
items = _input.all()
return [{"json": {**item.json, "new_field": "value"}} for item in items]
```

---

## Summary

1. **None → null**, **True → true**, **False → false** (case conversion)
2. **datetime must be serialized** to string (.isoformat() or .strftime())
3. **Sets must be converted** to lists before returning
4. **Use .get()** with defaults for safe dictionary access
5. **String "true"/"false"** is NOT boolean — compare explicitly
6. **Don't mutate input** — create new dictionaries
