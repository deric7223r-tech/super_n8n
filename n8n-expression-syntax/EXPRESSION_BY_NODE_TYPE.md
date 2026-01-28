# Expressions by Node Type

**Purpose**: How expressions work in different node contexts — what's available and how to write them correctly for each node type.

---

## Set Node

The most common place for expressions. Map fields using expressions:

```
// Simple field mapping
Name:    {{ $json.firstName + " " + $json.lastName }}
Email:   {{ $json.email.toLowerCase() }}
Amount:  {{ $json.price * $json.quantity }}
Date:    {{ $now.toFormat("yyyy-MM-dd") }}
Active:  {{ $json.status === "active" }}
```

**Tips**:
- Each field is an independent expression
- Fields are evaluated per item
- Use the expression editor (= button) to preview values

---

## IF Node

Expressions in conditions:

```
// Value 1 (left side of comparison)
{{ $json.amount }}
{{ $json.status }}
{{ $json.items.length }}

// Operations: equal, notEqual, larger, smaller, contains, regex, etc.

// Value 2 (right side)
1000
"active"
0
```

**Dynamic conditions**:
```
// Compare two fields
Value 1: {{ $json.actual }}
Operation: larger
Value 2: {{ $json.expected }}

// Check if field exists
Value 1: {{ $json.email }}
Operation: isNotEmpty

// Regex match
Value 1: {{ $json.phone }}
Operation: regex
Value 2: ^\+?[0-9]{10,15}$
```

---

## Switch Node

Route based on expression values:

```
// Value to check
{{ $json.eventType }}

// Rules:
// Rule 1: value = "order.created"     → Output 0
// Rule 2: value = "order.refunded"    → Output 1
// Rule 3: value = "user.signup"       → Output 2
// Fallback                            → Output 3

// Numeric routing
{{ $json.statusCode }}
// Rule 1: >= 200 and < 300 → Success output
// Rule 2: >= 400 and < 500 → Client error output
// Rule 3: >= 500            → Server error output
```

---

## HTTP Request Node

### URL

```
{{ "https://api.example.com/users/" + $json.userId }}
{{ $json.baseUrl + "/api/v2/data" }}
```

### Headers

```
// Header Name: Authorization
// Header Value:
{{ "Bearer " + $json.accessToken }}

// Header Name: X-Request-ID
{{ $execution.id + "-" + $itemIndex }}
```

### Query Parameters

```
// Parameter: since
{{ $now.minus({days: 7}).toISO() }}

// Parameter: limit
{{ $json.pageSize || 100 }}

// Parameter: search
{{ encodeURIComponent($json.searchQuery) }}
```

### Body (JSON)

```
// Entire body as expression
{{ JSON.stringify({ name: $json.name, email: $json.email }) }}

// Individual body fields
name:  {{ $json.firstName + " " + $json.lastName }}
email: {{ $json.email }}
```

---

## Slack Node

### Channel

```
{{ $json.slackChannel || "#general" }}
{{ "#" + $json.teamName.toLowerCase().replace(/\s+/g, "-") }}
```

### Message Text

```
{{ `*New Order #${$json.orderId}*\nCustomer: ${$json.customerName}\nAmount: $${$json.amount.toFixed(2)}` }}
```

---

## Database Nodes (Postgres, MySQL)

### Query Parameters

```
// Query: SELECT * FROM users WHERE email = $1 AND status = $2
// Parameter 1:
{{ $json.email }}
// Parameter 2:
{{ $json.status || "active" }}

// Array of parameters:
{{ [$json.email, $json.status, $json.limit || 100] }}
```

### Dynamic Table Names (with caution)

```
// Only use with trusted, validated input
{{ "schema." + $json.tableName }}
```

---

## Google Sheets Node

### Cell Values

```
{{ $json.name }}
{{ $json.amount.toFixed(2) }}
{{ $now.toFormat("yyyy-MM-dd") }}
```

### Range

```
{{ "Sheet1!A" + $json.rowNumber }}
{{ $json.sheetName + "!A:Z" }}
```

---

## Email Node

### To / CC / BCC

```
{{ $json.recipientEmail }}
{{ $json.emails.join(", ") }}  // Multiple recipients
```

### Subject

```
{{ "Order #" + $json.orderId + " - " + $json.status }}
{{ `[${$json.priority.toUpperCase()}] ${$json.subject}` }}
```

### Body (HTML)

```
{{ `<h1>Hello ${$json.name}</h1><p>Your order has been ${$json.status}.</p>` }}
```

---

## Schedule Trigger

Expressions in schedule triggers are evaluated **once** when the workflow starts, not on each trigger.

```
// ⚠️ These are set at workflow activation, not per execution
// Use Code node for dynamic scheduling
```

---

## Webhook Node

### Path

```
// ⚠️ Webhook path does NOT support expressions
// It must be a static string: "my-webhook-path"
```

### Response (when using Respond to Webhook)

```
{{ JSON.stringify($json) }}
{{ JSON.stringify({ success: true, data: $json.result }) }}
```

---

## Where Expressions DON'T Work

| Context | Reason |
|---------|--------|
| Webhook path | Must be static for URL routing |
| Credential fields | Security — resolved at runtime from stored credentials |
| Code node code | Use JavaScript directly, not `{{ }}` syntax |
| Cron expressions | Must be static string (e.g., "0 9 * * 1-5") |
| Node names | Must be static strings |

---

## Common Gotchas

### 1. Expressions in Code Nodes
❌ `const name = {{ $json.name }};` — expressions syntax doesn't work in Code nodes

✅ `const name = $json.name;` — use JavaScript directly

### 2. Missing {{ }} in Expression Fields
❌ `$json.email` — literal string, not evaluated

✅ `{{ $json.email }}` — evaluated as expression

### 3. HTML in Expression Fields
Some fields (like email body) accept HTML. Make sure to escape user data:
```
{{ `<p>${$json.message.replace(/</g, "&lt;")}</p>` }}
```

---

## Summary

1. **Set node** — most flexible, one expression per field
2. **IF/Switch** — expressions in conditions, both sides can be dynamic
3. **HTTP Request** — expressions in URL, headers, query params, body
4. **Slack/Email** — expressions in message text, channels, recipients
5. **Database** — expressions in query parameters (use parameterized queries!)
6. **No expressions** in: webhook paths, credentials, Code node code, cron strings
