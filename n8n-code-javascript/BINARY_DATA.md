# Binary Data in Code Nodes

**Purpose**: Work with files, binary data, base64 encoding, and attachments in JavaScript Code nodes.

---

## Accessing Binary Data

Binary data is stored on items alongside JSON:

```javascript
// Access binary data from the input item
const item = $input.first();

// Check if binary data exists
if (item.binary && item.binary.data) {
  const binaryData = item.binary.data;
  console.log(binaryData.fileName);      // "report.csv"
  console.log(binaryData.mimeType);      // "text/csv"
  console.log(binaryData.fileSize);      // 1024
  console.log(binaryData.fileExtension); // "csv"
}
```

### Reading Binary Content

```javascript
// Get the binary data as a Buffer
const binaryData = await this.helpers.getBinaryDataBuffer(0, 'data');
// Parameters: itemIndex, binaryPropertyName

// Convert Buffer to string
const content = binaryData.toString('utf-8');

return [{ json: { content, length: content.length } }];
```

### Reading CSV from Binary

```javascript
const buffer = await this.helpers.getBinaryDataBuffer(0, 'data');
const csvContent = buffer.toString('utf-8');

// Parse CSV manually
const lines = csvContent.split('\n');
const headers = lines[0].split(',').map(h => h.trim());
const rows = lines.slice(1).filter(l => l.trim()).map(line => {
  const values = line.split(',');
  const row = {};
  headers.forEach((h, i) => {
    row[h] = values[i]?.trim() || '';
  });
  return row;
});

return rows.map(row => ({ json: row }));
```

---

## Creating Binary Data

### From String Content

```javascript
// Create a CSV file from JSON data
const items = $input.all();
const headers = Object.keys(items[0].json);
const csvRows = [headers.join(',')];

for (const item of items) {
  const values = headers.map(h => {
    const val = item.json[h];
    if (typeof val === 'string' && val.includes(',')) return `"${val}"`;
    return val ?? '';
  });
  csvRows.push(values.join(','));
}

const csvContent = csvRows.join('\n');

// Convert to binary
const binaryData = await this.helpers.prepareBinaryData(
  Buffer.from(csvContent, 'utf-8'),
  'export.csv',       // fileName
  'text/csv'           // mimeType
);

return [{
  json: { rowCount: items.length },
  binary: { data: binaryData }
}];
```

### From JSON

```javascript
// Create a JSON file download
const data = $input.all().map(item => item.json);
const jsonString = JSON.stringify(data, null, 2);

const binaryData = await this.helpers.prepareBinaryData(
  Buffer.from(jsonString, 'utf-8'),
  'data.json',
  'application/json'
);

return [{
  json: { itemCount: data.length },
  binary: { data: binaryData }
}];
```

---

## Base64 Encoding / Decoding

```javascript
// Encode string to base64
const text = 'Hello, World!';
const encoded = Buffer.from(text).toString('base64');
// "SGVsbG8sIFdvcmxkIQ=="

// Decode base64 to string
const decoded = Buffer.from(encoded, 'base64').toString('utf-8');
// "Hello, World!"

// Base64 for Basic Auth header
const credentials = `${$json.username}:${$json.password}`;
const basicAuth = Buffer.from(credentials).toString('base64');
const authHeader = `Basic ${basicAuth}`;

return [{ json: { authHeader } }];
```

---

## Working with Multiple Binary Properties

```javascript
// Output item with multiple files
const csvBinary = await this.helpers.prepareBinaryData(
  Buffer.from(csvContent, 'utf-8'), 'data.csv', 'text/csv'
);

const jsonBinary = await this.helpers.prepareBinaryData(
  Buffer.from(jsonContent, 'utf-8'), 'data.json', 'application/json'
);

return [{
  json: { message: 'Files generated' },
  binary: {
    csv: csvBinary,       // Access downstream as binary property "csv"
    json: jsonBinary      // Access downstream as binary property "json"
  }
}];
```

---

## Passing Binary Data Through

```javascript
// Keep existing binary data and modify JSON
const items = $input.all();

return items.map(item => ({
  json: {
    ...item.json,
    processed: true,
    processedAt: new Date().toISOString()
  },
  binary: item.binary  // Preserve binary data as-is
}));
```

---

## Common Gotchas

### 1. Binary Property Name Mismatch
❌ **Wrong**: Using wrong property name
```javascript
const buffer = await this.helpers.getBinaryDataBuffer(0, 'file');
// Error: No binary data with property "file"
```

✅ **Correct**: Check what property name upstream node used (usually "data")
```javascript
const buffer = await this.helpers.getBinaryDataBuffer(0, 'data');
```

### 2. Forgetting to Return Binary in Output
❌ **Wrong**: Binary data lost because not included in return
```javascript
return [{ json: { processed: true } }]; // Binary gone!
```

✅ **Correct**: Include binary in output
```javascript
return [{
  json: { processed: true },
  binary: $input.first().binary  // Preserve binary
}];
```

### 3. Encoding Issues
❌ **Wrong**: Wrong encoding for non-ASCII content
```javascript
const content = buffer.toString('ascii'); // Mangles Unicode
```

✅ **Correct**: Use UTF-8 for text content
```javascript
const content = buffer.toString('utf-8');
```

---

## Summary

1. **Read binary**: `this.helpers.getBinaryDataBuffer(itemIndex, propertyName)`
2. **Create binary**: `this.helpers.prepareBinaryData(buffer, fileName, mimeType)`
3. **Base64**: `Buffer.from(text).toString('base64')` / `Buffer.from(b64, 'base64').toString('utf-8')`
4. **Preserve binary**: Always include `binary: item.binary` in output if you want to keep it
5. Default binary property name is **`data`**
