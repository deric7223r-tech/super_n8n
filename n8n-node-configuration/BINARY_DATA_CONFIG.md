# Binary Data Configuration

**Purpose**: Configure nodes that handle files, images, PDFs, spreadsheets, and other binary data.

---

## Binary Data in n8n

n8n items can carry both JSON data and binary attachments:

```javascript
// Item structure
{
  json: { name: "report.pdf", size: 1024 },
  binary: {
    data: {
      data: "base64-encoded-content...",
      mimeType: "application/pdf",
      fileName: "report.pdf",
      fileSize: 1024,
      fileExtension: "pdf"
    }
  }
}
```

**Key concept**: Binary data is stored under a **property name** (default: `data`). Nodes reference this property name to read/write binary content.

---

## Reading Files

### Read Binary File Node

```javascript
{
  operation: "read",
  filePath: "/data/uploads/report.csv",
  // Output: binary property "data" with file contents
  // Options:
  dataPropertyName: "data"  // Name of the binary property
}
```

### HTTP Request — Download File

```javascript
{
  method: "GET",
  url: "https://example.com/files/report.pdf",
  responseFormat: "file",
  // Output: binary property "data" with downloaded file
  options: {
    response: {
      response: {
        responseFormat: "file"
      }
    }
  }
}
```

### Google Drive — Download

```javascript
{
  operation: "download",
  fileId: "={{$json.fileId}}",
  options: {
    binaryPropertyName: "data"  // Where to store the binary
  }
}
```

---

## Writing / Uploading Files

### Write Binary File Node

```javascript
{
  operation: "write",
  filePath: "/data/exports/output.csv",
  dataPropertyName: "data"  // Binary property to write
}
```

### HTTP Request — Upload File

```javascript
{
  method: "POST",
  url: "https://api.example.com/upload",
  contentType: "multipart-form-data",
  body: {
    formParameters: [
      {
        parameterType: "formBinaryData",
        name: "file",
        inputDataFieldName: "data"  // Binary property name
      }
    ]
  }
}
```

### Google Drive — Upload

```javascript
{
  operation: "upload",
  name: "={{$json.fileName}}",
  folderId: "folder-id",
  binaryPropertyName: "data"
}
```

### Email — Attachment

```javascript
{
  operation: "send",
  to: "user@example.com",
  subject: "Report",
  text: "See attached.",
  attachments: "data"  // Binary property name for attachment
}
```

---

## Converting Between Binary and JSON

### Move Binary Data Node (Convert Binary to JSON)

Extract binary content to JSON (e.g., read CSV as text):

```javascript
// Binary to JSON
{
  mode: "binaryToJson",
  sourceKey: "data",          // Binary property name
  options: {
    encoding: "utf-8",
    keepSource: false,        // Remove binary after conversion
    setAllData: false         // Add as a field, don't replace all JSON
  }
}
```

### Move Binary Data Node (Convert JSON to Binary)

Create a binary file from JSON data:

```javascript
// JSON to Binary
{
  mode: "jsonToBinary",
  sourceKey: "csvContent",    // JSON field containing the data
  options: {
    fileName: "export.csv",
    mimeType: "text/csv",
    encoding: "utf-8",
    dataPropertyName: "data"  // Binary property name for output
  }
}
```

---

## Spreadsheet Processing

### Spreadsheet File Node — Read

Parse CSV, XLSX, ODS files:

```javascript
// Read spreadsheet from binary
{
  operation: "fromFile",
  fileFormat: "csv",           // csv, xlsx, ods, html
  options: {
    headerRow: true,           // First row is headers
    sheetName: "Sheet1",       // For xlsx/ods
    delimiter: ",",            // For CSV
    encoding: "utf-8",
    range: "A1:D100",         // Optional: limit range
    includeEmptyRows: false
  }
  // Input: binary property "data" with spreadsheet file
  // Output: JSON items (one per row)
}
```

### Spreadsheet File Node — Write

Generate CSV/XLSX from JSON data:

```javascript
// Write JSON items to spreadsheet file
{
  operation: "toFile",
  fileFormat: "csv",           // csv, xlsx, ods
  options: {
    fileName: "export.csv",
    headerRow: true,
    delimiter: ",",
    compression: false         // For xlsx: compress output
  }
  // Input: JSON items (each item = one row)
  // Output: binary property "data" with spreadsheet file
}
```

---

## Image Processing

### Edit Image Node

```javascript
// Resize image
{
  operation: "resize",
  width: 800,
  height: 600,
  option: "maximize",          // maximize, minimize, ignore aspect ratio
  dataPropertyName: "data"
}

// Convert format
{
  operation: "convert",
  format: "png",               // png, jpg, gif, webp, bmp
  dataPropertyName: "data"
}

// Crop image
{
  operation: "crop",
  width: 400,
  height: 400,
  positionX: 0,
  positionY: 0,
  dataPropertyName: "data"
}
```

---

## PDF Handling

### Extract from PDF

Using Code node with binary data:

```javascript
// Code node: Access PDF binary data
const binaryData = $input.first().binary.data;
const fileName = binaryData.fileName;
const mimeType = binaryData.mimeType;
const fileSize = binaryData.fileSize;

// Note: n8n Code nodes cannot natively parse PDF content
// Use an external API (like an OCR service) to extract text
return [{
  json: {
    fileName,
    mimeType,
    fileSize,
    needsExternalProcessing: true
  }
}];
```

### Generate PDF via HTML

Using HTTP Request to a PDF generation API:

```javascript
{
  method: "POST",
  url: "https://pdf-api.example.com/generate",
  body: {
    html: "={{$json.htmlContent}}",
    options: { format: "A4", margin: "20mm" }
  },
  responseFormat: "file"
}
```

---

## Binary Property Name Convention

Most nodes use `data` as the default binary property name, but you can have multiple:

```javascript
// Item with multiple binary attachments
{
  json: { id: 1 },
  binary: {
    data: { /* main file */ },
    thumbnail: { /* thumbnail image */ },
    attachment: { /* additional file */ }
  }
}
```

### Referencing Binary Properties

```javascript
// In node configuration:
{ binaryPropertyName: "data" }        // Most nodes
{ dataPropertyName: "data" }          // Some nodes (Read/Write File)
{ inputDataFieldName: "thumbnail" }   // HTTP multipart upload
{ attachments: "data,attachment" }    // Email (comma-separated for multiple)
```

---

## Common Gotchas

### 1. Wrong Binary Property Name
❌ **Wrong**: Expecting binary data in "file" but it's in "data"
```javascript
{ binaryPropertyName: "file" }
// Error: No binary data found
```

✅ **Correct**: Check what property name the upstream node outputs
```javascript
{ binaryPropertyName: "data" }  // Default for most nodes
```

### 2. Missing Binary Data
❌ **Wrong**: Trying to access binary when none exists
```javascript
// HTTP Request didn't set responseFormat: "file"
// → No binary data, only JSON response
```

✅ **Correct**: Set `responseFormat: "file"` on HTTP Request for file downloads

### 3. Encoding Issues
❌ **Wrong**: Reading UTF-8 file with wrong encoding
```javascript
{ encoding: "ascii" }  // Characters like é, ñ become garbled
```

✅ **Correct**: Match encoding to the file
```javascript
{ encoding: "utf-8" }  // Handles international characters
```

### 4. Large Files and Memory
❌ **Wrong**: Processing a 500MB file in-memory

✅ **Correct**: Use streaming approaches or process in chunks. Consider:
- Setting workflow execution timeout for large files
- Processing files via external services
- Splitting large CSVs into smaller batches

---

## Summary

1. **Binary data** lives alongside JSON in items, under a **property name** (usually `data`)
2. **Read files** with Read Binary File, HTTP Request (responseFormat: file), or service nodes
3. **Write/upload** files with Write Binary File, HTTP multipart, or service upload operations
4. **Convert** between binary and JSON with the Move Binary Data node
5. **Spreadsheets**: Spreadsheet File node reads CSV/XLSX to JSON and writes JSON to CSV/XLSX
6. Always check the **binary property name** matches between nodes

**Related Files**:
- [OPERATION_PATTERNS.md](OPERATION_PATTERNS.md) — HTTP Request and service node patterns
- [PAGINATION_BATCHING.md](PAGINATION_BATCHING.md) — Processing large files in batches
