# Data Pipeline Patterns in Python

**Purpose**: Multi-step data transformation pipelines leveraging Python's readability for complex ETL logic.

---

## Pipeline Architecture

Python's readability makes it ideal for multi-step data transformations:

```python
# Pipeline: Extract → Clean → Validate → Transform → Enrich → Output
items = _input.all()

# Step 1: Extract raw data
raw_records = [item.json for item in items]

# Step 2: Clean
cleaned = [clean_record(r) for r in raw_records]

# Step 3: Validate
valid, invalid = validate_records(cleaned)

# Step 4: Transform
transformed = [transform_record(r) for r in valid]

# Step 5: Output (valid items + error report)
results = [{"json": r} for r in transformed]
if invalid:
    results.append({"json": {"_errors": invalid, "_errorCount": len(invalid)}})

return results
```

---

## Cleaning Patterns

### Normalize Text Fields

```python
def clean_record(record):
    """Normalize string fields: trim, lowercase emails, fix phone numbers."""
    cleaned = {}
    for key, value in record.items():
        if isinstance(value, str):
            value = value.strip()
            if key in ("email", "email_address"):
                value = value.lower()
            elif key in ("phone", "phone_number"):
                # Keep only digits and +
                value = "".join(c for c in value if c.isdigit() or c == "+")
        cleaned[key] = value
    return cleaned

items = _input.all()
return [{"json": clean_record(item.json)} for item in items]
```

### Handle Missing Fields

```python
DEFAULTS = {
    "status": "pending",
    "priority": "normal",
    "currency": "USD",
    "amount": 0,
    "tags": []
}

def apply_defaults(record, defaults):
    result = dict(defaults)  # Start with defaults
    result.update({k: v for k, v in record.items() if v is not None and v != ""})
    return result

items = _input.all()
return [{"json": apply_defaults(item.json, DEFAULTS)} for item in items]
```

### Deduplicate

```python
def deduplicate(records, key_field):
    """Remove duplicates based on a key field, keeping first occurrence."""
    seen = set()
    unique = []
    for record in records:
        key = record.get(key_field, "").lower()
        if key and key not in seen:
            seen.add(key)
            unique.append(record)
    return unique

items = _input.all()
records = [item.json for item in items]
unique = deduplicate(records, "email")
return [{"json": r} for r in unique]
```

---

## Validation Patterns

### Schema Validation

```python
def validate_record(record, schema):
    """Validate a record against a simple schema."""
    errors = []

    for field, rules in schema.items():
        value = record.get(field)

        if rules.get("required") and (value is None or value == ""):
            errors.append(f"Missing required field: {field}")
            continue

        if value is not None and "type" in rules:
            expected_type = rules["type"]
            if expected_type == "email" and "@" not in str(value):
                errors.append(f"Invalid email: {field}")
            elif expected_type == "number" and not isinstance(value, (int, float)):
                try:
                    float(value)
                except (ValueError, TypeError):
                    errors.append(f"Invalid number: {field}")

        if value is not None and "min" in rules and value < rules["min"]:
            errors.append(f"{field} below minimum ({rules['min']})")

    return errors


SCHEMA = {
    "email": {"required": True, "type": "email"},
    "name": {"required": True},
    "amount": {"required": True, "type": "number", "min": 0}
}

items = _input.all()
valid = []
invalid = []

for item in items:
    errors = validate_record(item.json, SCHEMA)
    if errors:
        invalid.append({"json": {**item.json, "_errors": errors}})
    else:
        valid.append({"json": item.json})

# Output 0: valid, Output 1: invalid
return [valid, invalid]
```

---

## Transformation Patterns

### Field Mapping (Schema Conversion)

```python
FIELD_MAP = {
    # source_field: target_field
    "first_name": "firstName",
    "last_name": "lastName",
    "email_address": "email",
    "phone_number": "phone",
    "created_at": "createdAt"
}

def map_fields(record, field_map):
    result = {}
    for source, target in field_map.items():
        if source in record:
            result[target] = record[source]
    # Keep unmapped fields
    for key, value in record.items():
        if key not in field_map:
            result[key] = value
    return result

items = _input.all()
return [{"json": map_fields(item.json, FIELD_MAP)} for item in items]
```

### Flatten Nested Objects

```python
def flatten(obj, parent_key="", sep="_"):
    """Flatten nested dict: {a: {b: 1}} → {a_b: 1}"""
    items_list = []
    for k, v in obj.items():
        new_key = f"{parent_key}{sep}{k}" if parent_key else k
        if isinstance(v, dict):
            items_list.extend(flatten(v, new_key, sep).items())
        else:
            items_list.append((new_key, v))
    return dict(items_list)

items = _input.all()
return [{"json": flatten(item.json)} for item in items]
```

### Aggregate by Group

```python
from collections import defaultdict

items = _input.all()

# Group and aggregate
groups = defaultdict(lambda: {"count": 0, "total": 0, "items": []})

for item in items:
    key = item.json.get("category", "other")
    groups[key]["count"] += 1
    groups[key]["total"] += item.json.get("amount", 0)
    groups[key]["items"].append(item.json.get("name", ""))

results = []
for category, stats in groups.items():
    results.append({"json": {
        "category": category,
        "count": stats["count"],
        "total": round(stats["total"], 2),
        "average": round(stats["total"] / stats["count"], 2),
        "items": stats["items"]
    }})

return sorted(results, key=lambda x: x["json"]["total"], reverse=True)
```

---

## Complete Pipeline Example

```python
from collections import Counter, defaultdict
from datetime import datetime
import re

# =================== CONFIGURATION ===================
REQUIRED_FIELDS = ["email", "name", "amount"]
EMAIL_REGEX = r'^[\w.+-]+@[\w-]+\.[\w.]+$'

# =================== PIPELINE STEPS ===================

def extract(items):
    """Step 1: Extract raw records from input."""
    return [item.json for item in items]

def clean(records):
    """Step 2: Normalize and clean data."""
    cleaned = []
    for r in records:
        c = {}
        for k, v in r.items():
            if isinstance(v, str):
                c[k] = v.strip()
            else:
                c[k] = v
        if "email" in c and isinstance(c["email"], str):
            c["email"] = c["email"].lower()
        cleaned.append(c)
    return cleaned

def validate(records):
    """Step 3: Split into valid and invalid."""
    valid, invalid = [], []
    for r in records:
        errors = []
        for field in REQUIRED_FIELDS:
            if not r.get(field):
                errors.append(f"Missing: {field}")
        if r.get("email") and not re.match(EMAIL_REGEX, r["email"]):
            errors.append("Invalid email format")
        if r.get("amount"):
            try:
                r["amount"] = float(r["amount"])
            except (ValueError, TypeError):
                errors.append("Invalid amount")
        if errors:
            invalid.append({**r, "_errors": errors})
        else:
            valid.append(r)
    return valid, invalid

def deduplicate(records):
    """Step 4: Remove duplicates by email."""
    seen = set()
    unique = []
    for r in records:
        key = r.get("email", "")
        if key not in seen:
            seen.add(key)
            unique.append(r)
    return unique

def transform(records):
    """Step 5: Transform to target schema."""
    return [{
        "email": r["email"],
        "fullName": r.get("name", ""),
        "amountCents": int(float(r.get("amount", 0)) * 100),
        "source": "import_pipeline",
        "importedAt": datetime.now().isoformat()
    } for r in records]

# =================== EXECUTE PIPELINE ===================

items = _input.all()

# Run pipeline
raw = extract(items)
cleaned = clean(raw)
valid, invalid = validate(cleaned)
unique = deduplicate(valid)
final = transform(unique)

# Build output
results = [{"json": r} for r in final]

# Add summary
results.append({"json": {
    "_summary": True,
    "inputCount": len(raw),
    "cleanedCount": len(cleaned),
    "validCount": len(valid),
    "invalidCount": len(invalid),
    "duplicatesRemoved": len(valid) - len(unique),
    "outputCount": len(final),
    "invalidRecords": invalid[:10]  # First 10 errors
}})

return results
```

---

## Summary

1. **Structure pipelines as functions**: extract → clean → validate → transform → output
2. **Separate valid from invalid** early — don't process bad data
3. **Use collections module** for grouping and counting
4. **Deduplicate before processing** to avoid wasted work
5. **Include a summary item** in output for monitoring
6. **Keep functions pure** — input in, output out, no side effects
