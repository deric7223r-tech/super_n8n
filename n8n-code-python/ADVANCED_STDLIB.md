# Advanced Standard Library Usage

**Purpose**: Deep dive into Python standard library modules available in n8n Code nodes beyond the basics.

---

## collections Module

### Counter — Frequency Counting

```python
from collections import Counter

items = _input.all()

# Count occurrences of a field value
status_counts = Counter(item.json.get("status") for item in items)
# Counter({'active': 45, 'inactive': 30, 'pending': 25})

# Most common values
top_3 = status_counts.most_common(3)
# [('active', 45), ('inactive', 30), ('pending', 25)]

return [{"json": {
    "counts": dict(status_counts),
    "top3": [{"value": k, "count": v} for k, v in top_3],
    "total": sum(status_counts.values())
}}]
```

### defaultdict — Auto-Initializing Dictionaries

```python
from collections import defaultdict

items = _input.all()

# Group items by category with automatic list initialization
by_category = defaultdict(list)
for item in items:
    category = item.json.get("category", "other")
    by_category[category].append(item.json)

# Sum amounts by category
totals = defaultdict(float)
for item in items:
    category = item.json.get("category", "other")
    totals[category] += item.json.get("amount", 0)

return [{"json": {
    "category": k,
    "items": v,
    "count": len(v),
    "total": totals[k]
}} for k, v in by_category.items()]
```

### OrderedDict — Ordered Key-Value Pairs

```python
from collections import OrderedDict

# Maintain insertion order (useful for CSV column ordering)
columns = OrderedDict([
    ("id", None),
    ("name", None),
    ("email", None),
    ("amount", None)
])

items = _input.all()
results = []
for item in items:
    row = OrderedDict()
    for col in columns:
        row[col] = item.json.get(col, "")
    results.append({"json": dict(row)})

return results
```

---

## itertools Module

### chain — Flatten Nested Lists

```python
from itertools import chain

items = _input.all()
# Each item has a "tags" list
all_tags = list(chain.from_iterable(
    item.json.get("tags", []) for item in items
))
unique_tags = list(set(all_tags))

return [{"json": {"allTags": unique_tags, "totalTags": len(all_tags)}}]
```

### groupby — Group Consecutive Items

```python
from itertools import groupby

items = _input.all()
# Sort first (groupby only groups consecutive elements)
sorted_items = sorted(items, key=lambda x: x.json.get("type", ""))

results = []
for key, group in groupby(sorted_items, key=lambda x: x.json.get("type", "")):
    group_items = list(group)
    results.append({"json": {
        "type": key,
        "count": len(group_items),
        "items": [g.json for g in group_items]
    }})

return results
```

### product — Cartesian Product (All Combinations)

```python
from itertools import product

# Generate all combinations of sizes and colors
sizes = ["S", "M", "L", "XL"]
colors = ["Red", "Blue", "Green"]

variants = [{"json": {"size": s, "color": c, "sku": f"{s}-{c}"}}
            for s, c in product(sizes, colors)]

return variants
# 12 items: S-Red, S-Blue, S-Green, M-Red, ...
```

### islice — Efficient Slicing of Iterables

```python
from itertools import islice

items = _input.all()
# Take first 10 items efficiently
first_10 = list(islice(items, 10))
return [{"json": item.json} for item in first_10]
```

---

## functools Module

### reduce — Aggregate to Single Value

```python
from functools import reduce

items = _input.all()

# Sum all amounts
total = reduce(lambda acc, item: acc + item.json.get("amount", 0), items, 0)

# Build a nested structure
def merge_configs(acc, item):
    acc.update(item.json)
    return acc

merged = reduce(merge_configs, items, {})

return [{"json": {"total": total, "merged": merged}}]
```

### lru_cache — Memoization (within single execution)

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_computation(key):
    # This result will be cached for repeated calls with same key
    return key.upper() + "_processed"

items = _input.all()
results = []
for item in items:
    # If same key appears multiple times, computation is cached
    processed = expensive_computation(item.json.get("key", ""))
    results.append({"json": {**item.json, "processed": processed}})

return results
```

---

## string Module

### Template — Simple String Templates

```python
from string import Template

template = Template("Hello $name, your order #$order_id is $status.")

items = _input.all()
results = []
for item in items:
    message = template.substitute(
        name=item.json.get("name", "Customer"),
        order_id=item.json.get("order_id", "N/A"),
        status=item.json.get("status", "unknown")
    )
    results.append({"json": {**item.json, "message": message}})

return results
```

---

## textwrap Module

```python
import textwrap

text = item.json.get("long_text", "")

# Wrap text to 80 characters
wrapped = textwrap.fill(text, width=80)

# Shorten with ellipsis
short = textwrap.shorten(text, width=100, placeholder="...")

# Dedent (remove common leading whitespace)
dedented = textwrap.dedent(text)

return [{"json": {"wrapped": wrapped, "short": short}}]
```

---

## decimal Module (Precise Arithmetic)

```python
from decimal import Decimal, ROUND_HALF_UP

# Avoid floating-point errors
price = Decimal("19.99")
tax_rate = Decimal("0.08")
tax = price * tax_rate  # Decimal('1.5992')
total = (price + tax).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
# Decimal('21.59')

return [{"json": {
    "price": float(price),
    "tax": float(tax.quantize(Decimal("0.01"))),
    "total": float(total)
}}]
```

---

## uuid Module

```python
import uuid

# Generate unique IDs
unique_id = str(uuid.uuid4())
# "550e8400-e29b-41d4-a716-446655440000"

# Deterministic UUID from a name (same input → same UUID)
namespace = uuid.NAMESPACE_DNS
name_uuid = str(uuid.uuid5(namespace, "user@example.com"))
# Always the same for "user@example.com"

items = _input.all()
return [{"json": {**item.json, "uuid": str(uuid.uuid4())}} for item in items]
```

---

## Common Gotchas

### 1. itertools.groupby Requires Sorted Input
❌ **Wrong**: Using groupby on unsorted data
```python
# groupby only groups CONSECUTIVE identical keys
# [A, B, A] → group(A, [A]), group(B, [B]), group(A, [A])  # Two A groups!
```

✅ **Correct**: Sort first
```python
sorted_items = sorted(items, key=lambda x: x.json["type"])
for key, group in groupby(sorted_items, key=lambda x: x.json["type"]):
    ...
```

### 2. Decimal Must Be Converted to Float for JSON
❌ **Wrong**: Returning Decimal directly
```python
return [{"json": {"total": Decimal("21.59")}}]  # Not JSON serializable
```

✅ **Correct**: Convert to float
```python
return [{"json": {"total": float(Decimal("21.59"))}}]
```

---

## Summary

| Module | Key Features | Use Case |
|--------|-------------|----------|
| `collections.Counter` | Frequency counting | Count occurrences, top-N |
| `collections.defaultdict` | Auto-init dicts | Grouping, aggregation |
| `itertools.chain` | Flatten iterables | Merge lists from items |
| `itertools.groupby` | Group consecutive | Category grouping (sort first!) |
| `itertools.product` | Cartesian product | Generate all combinations |
| `functools.reduce` | Fold to single value | Running totals, merges |
| `decimal.Decimal` | Precise arithmetic | Money calculations |
| `uuid` | Unique IDs | Generate identifiers |
| `string.Template` | Simple templating | Message generation |
