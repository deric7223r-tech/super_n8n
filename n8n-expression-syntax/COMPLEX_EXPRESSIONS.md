# Complex Expression Patterns

**Purpose**: Multi-step expressions, method chaining, array methods, and knowing when to switch to a Code node.

---

## Method Chaining

Chain multiple operations in a single expression:

```
// String operations chained
{{ $json.email.toLowerCase().trim().split("@")[0] }}
// "  John@Example.COM  " → "john"

// Array operations chained
{{ $json.tags.filter(t => t !== "").map(t => t.toLowerCase()).join(", ") }}
// ["", "JavaScript", "N8N"] → "javascript, n8n"

// Date operations chained
{{ $now.minus({days: 7}).startOf("day").toFormat("yyyy-MM-dd") }}
// "2025-01-08" (7 days ago, start of day)
```

---

## Array Methods in Expressions

### filter — Keep matching items

```
{{ $json.items.filter(item => item.status === "active") }}
{{ $json.numbers.filter(n => n > 0) }}
{{ $json.users.filter(u => u.email.includes("@company.com")) }}
```

### map — Transform items

```
{{ $json.users.map(u => u.name) }}
// [{"name": "Alice", ...}, {"name": "Bob", ...}] → ["Alice", "Bob"]

{{ $json.prices.map(p => p * 1.1) }}
// [100, 200] → [110, 220] (add 10%)

{{ $json.items.map(i => i.firstName + " " + i.lastName) }}
// → ["John Doe", "Jane Smith"]
```

### find — Get first match

```
{{ $json.users.find(u => u.role === "admin")?.name || "No admin" }}
{{ $json.items.find(i => i.id === $json.targetId) }}
```

### some / every — Check conditions

```
{{ $json.items.some(i => i.status === "error") ? "Has errors" : "All clear" }}
{{ $json.items.every(i => i.amount > 0) ? "All positive" : "Has negatives" }}
```

### reduce — Aggregate to single value

```
{{ $json.items.reduce((sum, item) => sum + item.amount, 0) }}
// Sum all amounts

{{ $json.tags.reduce((obj, tag) => ({...obj, [tag]: true}), {}) }}
// ["a", "b"] → {"a": true, "b": true}
```

### slice / splice

```
{{ $json.items.slice(0, 5) }}          // First 5 items
{{ $json.items.slice(-3) }}            // Last 3 items
```

### sort

```
{{ $json.items.sort((a, b) => a.name.localeCompare(b.name)) }}
{{ $json.items.sort((a, b) => b.amount - a.amount) }}  // Descending by amount
```

---

## Conditional / Ternary Expressions

### Simple Ternary

```
{{ $json.status === "active" ? "Yes" : "No" }}
{{ $json.amount > 1000 ? "High" : "Normal" }}
```

### Nested Ternary

```
{{ $json.score >= 90 ? "A" : $json.score >= 80 ? "B" : $json.score >= 70 ? "C" : "F" }}
```

**Warning**: Deeply nested ternaries become hard to read. Use a Code node for 3+ levels.

### Nullish Coalescing and Defaults

```
{{ $json.name ?? "Unknown" }}          // null/undefined → "Unknown"
{{ $json.name || "Unknown" }}          // falsy (null, "", 0, false) → "Unknown"
{{ $json.items?.length ?? 0 }}         // Safe access + default
{{ $json.user?.profile?.name || "Anonymous" }}  // Deep safe access
```

---

## String Building

### Template Literals (Backticks)

```
{{ `Hello ${$json.name}, your order #${$json.orderId} is ${$json.status}.` }}
{{ `Total: $${$json.amount.toFixed(2)} (${$json.items.length} items)` }}
```

### Complex String Construction

```
// Build a Slack message
{{ `*Order Update*\n>ID: ${$json.id}\n>Status: ${$json.status}\n>Amount: $${$json.amount}` }}

// Build a URL with query parameters
{{ `https://api.example.com/search?q=${encodeURIComponent($json.query)}&page=${$json.page || 1}` }}
```

---

## Object Construction

### Build Objects in Expressions

```
{{ { name: $json.firstName + " " + $json.lastName, email: $json.email.toLowerCase() } }}
```

### Spread / Merge Objects

```
{{ {...$json, processedAt: $now.toISO(), source: "n8n"} }}
{{ Object.assign({}, $json, {status: "processed"}) }}
```

---

## When to Switch to Code Node

Use expressions for:
- Simple field access and transformation
- Single-line operations
- 1-2 chained methods

Switch to Code node when:
- Logic requires if/else blocks (not just ternary)
- Multiple lines of processing
- Loops over items with complex logic
- Error handling (try/catch)
- Temporary variables needed
- Readability suffers

### Examples — Expression vs Code Node

**Expression is fine**:
```
{{ $json.items.filter(i => i.active).length }}
{{ $json.name.split(" ")[0] }}
{{ $now.minus({days: 30}).toISO() }}
```

**Use Code node instead**:
```javascript
// Too complex for an expression:
const items = $json.items;
const grouped = {};
for (const item of items) {
  const key = item.category;
  if (!grouped[key]) grouped[key] = [];
  grouped[key].push(item);
}
return Object.entries(grouped).map(([k, v]) => ({
  category: k,
  count: v.length,
  total: v.reduce((s, i) => s + i.amount, 0)
}));
```

---

## Common Gotchas

### 1. Expression Too Long for Field
n8n expression fields have practical limits. If your expression is more than ~200 characters, consider a Code node.

### 2. No Multi-Line Expressions
Expressions must be single-line. No `\n` for newlines in the expression itself (but you can use template literals with actual line breaks in the output).

### 3. Array Methods Return New Arrays
```
// filter/map/sort return new arrays — they don't modify the original
{{ $json.items.sort(...) }}  // Returns sorted copy, doesn't modify $json.items
```

### 4. Optional Chaining with Methods
```
❌ {{ $json.items?.filter(i => i.active)?.length }}  // ?. before method can be tricky
✅ {{ ($json.items || []).filter(i => i.active).length }}  // Safer: default to empty array
```

---

## Summary

1. **Method chaining** — combine .filter().map().join() for powerful one-liners
2. **Array methods** (filter, map, find, reduce, sort) work in expressions
3. **Ternary** for simple conditions — max 2 levels of nesting
4. **Template literals** (backticks) for string building with variables
5. **Optional chaining** (`?.`) and **nullish coalescing** (`??`) for safe access
6. **Switch to Code node** when logic exceeds one readable line
