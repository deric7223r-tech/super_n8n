# AI & LangChain Node Configuration

**Purpose**: Configure AI Agent nodes, language models, tools, memory, and all 8 AI connection types.

---

## AI Architecture in n8n

```
AI Agent Node (Central Hub)
  ├─ ai_languageModel → Language Model (OpenAI, Anthropic, etc.)
  ├─ ai_tool → Tools (HTTP Request, Database, Code, ANY node)
  ├─ ai_memory → Memory (Buffer, Window Buffer, Summary)
  ├─ ai_outputParser → Output Parser (Structured, Auto-fixing)
  ├─ ai_embedding → Embedding Model (OpenAI, Cohere)
  ├─ ai_vectorStore → Vector Store (Pinecone, Qdrant, Supabase)
  ├─ ai_document → Document Loader (File, Web, Database)
  └─ ai_textSplitter → Text Splitter (Recursive, Token-based)
```

**Key insight**: These are **connection types**, not regular node connections. They connect via special AI ports (purple connectors in the UI).

---

## The 8 AI Connection Types

### 1. ai_languageModel

The brain — processes text and generates responses.

```javascript
// OpenAI Chat Model
{
  nodeType: "@n8n/n8n-nodes-langchain.lmChatOpenAi",
  parameters: {
    model: "gpt-4",
    options: {
      temperature: 0.7,        // 0 = deterministic, 1 = creative
      maxTokens: 2048,
      topP: 1,
      frequencyPenalty: 0,
      presencePenalty: 0
    }
  },
  credentials: {
    openAiApi: { id: "cred-id", name: "OpenAI" }
  }
}

// Anthropic Chat Model
{
  nodeType: "@n8n/n8n-nodes-langchain.lmChatAnthropic",
  parameters: {
    model: "claude-sonnet-4-20250514",
    options: {
      temperature: 0.7,
      maxTokensToSample: 4096
    }
  }
}

// Ollama (Local models)
{
  nodeType: "@n8n/n8n-nodes-langchain.lmChatOllama",
  parameters: {
    model: "llama3",
    baseUrl: "http://localhost:11434"
  }
}
```

### 2. ai_tool

Tools the AI agent can call. **ANY n8n node can be a tool**.

```javascript
// HTTP Request as AI Tool
{
  nodeType: "n8n-nodes-base.httpRequest",
  parameters: {
    method: "GET",
    url: "https://api.example.com/search?q={{$json.query}}",
    description: "Search the product catalog. Use when the user asks about products."
    // ⚠️ description is CRITICAL — the AI uses it to decide when to call this tool
  }
}

// Database as AI Tool (read-only!)
{
  nodeType: "n8n-nodes-base.postgres",
  parameters: {
    operation: "executeQuery",
    query: "SELECT * FROM customers WHERE email = $1",
    description: "Look up customer information by email address."
  }
}

// Code Node as AI Tool
{
  nodeType: "n8n-nodes-base.code",
  parameters: {
    jsCode: `
      const input = $input.first().json;
      // Process the AI's request
      const result = performCalculation(input.numbers);
      return [{ json: { result } }];
    `,
    description: "Perform mathematical calculations. Input: numbers array."
  }
}

// Built-in tools
{
  nodeType: "@n8n/n8n-nodes-langchain.toolCalculator",
  // No configuration needed
}

{
  nodeType: "@n8n/n8n-nodes-langchain.toolWikipedia",
  parameters: {
    options: { topKResults: 3 }
  }
}

{
  nodeType: "@n8n/n8n-nodes-langchain.toolWebSearch",
  // Requires search API credentials (SerpAPI, Google Custom Search)
}
```

**Tool description best practices**:
- Be specific about WHEN to use the tool
- Describe the input format expected
- Describe what the tool returns
- Keep descriptions under 200 words

### 3. ai_memory

Conversation history for multi-turn interactions.

```javascript
// Window Buffer Memory (Recommended)
{
  nodeType: "@n8n/n8n-nodes-langchain.memoryBufferWindow",
  parameters: {
    sessionKey: "={{$json.sessionId}}",  // Unique per conversation
    contextWindowLength: 10               // Keep last 10 messages
  }
}

// Buffer Memory (keeps everything — watch memory usage)
{
  nodeType: "@n8n/n8n-nodes-langchain.memoryBufferMemory",
  parameters: {
    sessionKey: "={{$json.sessionId}}"
  }
}

// Postgres Chat Memory (persistent across restarts)
{
  nodeType: "@n8n/n8n-nodes-langchain.memoryPostgresChat",
  parameters: {
    sessionKey: "={{$json.sessionId}}",
    tableName: "chat_memory"
  }
}

// Redis Chat Memory (fast, distributed)
{
  nodeType: "@n8n/n8n-nodes-langchain.memoryRedisChatMemory",
  parameters: {
    sessionKey: "={{$json.sessionId}}",
    sessionTTL: 3600  // Expire after 1 hour
  }
}
```

**Session key is critical**: Use a unique identifier per conversation (user ID, chat ID, session ID).

### 4. ai_outputParser

Structures the AI's free-text output into structured data.

```javascript
// Structured Output Parser (JSON schema)
{
  nodeType: "@n8n/n8n-nodes-langchain.outputParserStructured",
  parameters: {
    jsonSchema: JSON.stringify({
      type: "object",
      properties: {
        sentiment: { type: "string", enum: ["positive", "negative", "neutral"] },
        confidence: { type: "number", minimum: 0, maximum: 1 },
        summary: { type: "string" }
      },
      required: ["sentiment", "confidence", "summary"]
    })
  }
}

// Auto-fixing Parser (retries if output doesn't match schema)
{
  nodeType: "@n8n/n8n-nodes-langchain.outputParserAutofixing",
  // Wraps another parser and automatically retries on parse failure
}
```

### 5. ai_embedding

Converts text to vector representations for similarity search.

```javascript
// OpenAI Embeddings
{
  nodeType: "@n8n/n8n-nodes-langchain.embeddingsOpenAi",
  parameters: {
    model: "text-embedding-3-small",
    options: {
      dimensions: 1536
    }
  }
}
```

### 6. ai_vectorStore

Stores and searches vector embeddings.

```javascript
// Pinecone
{
  nodeType: "@n8n/n8n-nodes-langchain.vectorStorePinecone",
  parameters: {
    indexName: "my-index",
    namespace: "default"
  }
}

// Supabase
{
  nodeType: "@n8n/n8n-nodes-langchain.vectorStoreSupabase",
  parameters: {
    tableName: "documents",
    queryName: "match_documents"
  }
}

// In-Memory (for testing)
{
  nodeType: "@n8n/n8n-nodes-langchain.vectorStoreInMemory"
}
```

### 7. ai_document

Loads documents for RAG (Retrieval Augmented Generation).

```javascript
// File loader
{
  nodeType: "@n8n/n8n-nodes-langchain.documentLoaderFile",
  parameters: {
    binaryPropertyName: "data"
  }
}

// Web page loader
{
  nodeType: "@n8n/n8n-nodes-langchain.documentLoaderWeb",
  parameters: {
    url: "https://docs.example.com/page"
  }
}
```

### 8. ai_textSplitter

Breaks large documents into chunks for embedding.

```javascript
// Recursive Character Splitter
{
  nodeType: "@n8n/n8n-nodes-langchain.textSplitterRecursive",
  parameters: {
    chunkSize: 1000,
    chunkOverlap: 200
  }
}

// Token Splitter
{
  nodeType: "@n8n/n8n-nodes-langchain.textSplitterToken",
  parameters: {
    chunkSize: 500,
    chunkOverlap: 50
  }
}
```

---

## AI Agent Node Configuration

The central orchestrator that connects all AI components:

```javascript
{
  nodeType: "@n8n/n8n-nodes-langchain.agent",
  parameters: {
    agent: "conversationalAgent",  // or "openAiFunctionsAgent", "reActAgent"
    text: "={{$json.userMessage}}",
    options: {
      systemMessage: "You are a helpful assistant that can search products and look up customer information.",
      maxIterations: 10,           // Max tool-calling rounds
      returnIntermediateSteps: false
    }
  }
  // Connected sub-nodes:
  // ai_languageModel → OpenAI/Anthropic
  // ai_tool → HTTP Request, Database, Calculator
  // ai_memory → Window Buffer Memory
}
```

### Agent Types

| Agent Type | Best For | Tool Calling |
|-----------|----------|--------------|
| conversationalAgent | Chatbots, Q&A | Sequential |
| openAiFunctionsAgent | Structured tool use | Parallel (OpenAI function calling) |
| reActAgent | Complex reasoning | Chain-of-thought + tools |

---

## RAG Pipeline Configuration

Retrieval Augmented Generation — AI answers using your documents:

```
Document Ingestion:
  File/Web → Text Splitter → Embeddings → Vector Store (write)

Query Pipeline:
  User Question → Vector Store (search) → AI Agent (with context) → Response
```

```javascript
// Vector Store: Insert documents
{
  nodeType: "@n8n/n8n-nodes-langchain.vectorStorePinecone",
  mode: "insert",
  // Connected: ai_document (loader) + ai_embedding + ai_textSplitter
}

// Vector Store: Search (retrieve)
{
  nodeType: "@n8n/n8n-nodes-langchain.vectorStorePinecone",
  mode: "retrieve",
  query: "={{$json.userQuestion}}",
  topK: 5
  // Connected: ai_embedding (same model as insert)
}
```

---

## Common Gotchas

### 1. Missing Tool Description
❌ **Wrong**: Tool node without a description
```javascript
// AI has no idea when to use this tool
{ operation: "executeQuery", query: "SELECT * FROM products" }
```

✅ **Correct**: Always add a clear description
```javascript
{
  operation: "executeQuery",
  query: "SELECT * FROM products WHERE name ILIKE $1",
  description: "Search products by name. Returns product details including price and stock."
}
```

### 2. Wrong Connection Type
❌ **Wrong**: Connecting a regular node to AI Agent via standard connection
```
// Standard connection → AI Agent won't see it as a tool
```

✅ **Correct**: Connect via the AI port (ai_tool type)
```
// Use the purple AI connector → AI Agent recognizes it as a callable tool
```

### 3. Memory Without Session Key
❌ **Wrong**: Same memory for all users
```javascript
{ sessionKey: "default" }
// All conversations share the same history
```

✅ **Correct**: Unique session key per conversation
```javascript
{ sessionKey: "={{$json.userId}}" }
```

### 4. Database Tool Without Read-Only Access
❌ **Wrong**: Giving AI write access to production database
```javascript
{ query: "={{$json.query}}" }  // AI can write DELETE FROM users!
```

✅ **Correct**: Use read-only credentials + parameterized queries
```javascript
{
  query: "SELECT * FROM customers WHERE email = $1",
  // Use read-only database credential
}
```

### 5. Embedding Model Mismatch
❌ **Wrong**: Different embedding models for insert vs search
```
// Insert: text-embedding-3-large (3072 dimensions)
// Search: text-embedding-3-small (1536 dimensions)
// → Vectors are incompatible
```

✅ **Correct**: Same model and dimensions for both operations

---

## Summary

1. **8 AI connection types** — each serves a specific purpose (model, tools, memory, etc.)
2. **ANY node can be a tool** — connect via ai_tool port
3. **Tool descriptions are critical** — the AI uses them to decide when to call tools
4. **Session keys must be unique** per conversation for memory
5. **Read-only database access** for AI tools — never give write permissions
6. **Same embedding model** for insert and search operations

**Related Files**:
- [OPERATION_PATTERNS.md](OPERATION_PATTERNS.md) — Configuring nodes that become AI tools
- [CREDENTIAL_PATTERNS.md](CREDENTIAL_PATTERNS.md) — AI service credentials (OpenAI, Anthropic)
- [DEPENDENCIES.md](DEPENDENCIES.md) — AI node property dependencies
