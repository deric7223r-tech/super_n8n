# AI Workflow Validation

**Purpose**: Validate AI Agent workflows, LangChain node configurations, and AI connection types in n8n.

---

## AI Connection Types

n8n AI nodes use 8 specific connection types that must be validated:

| Connection Type | Purpose | Example Nodes |
|-----------------|---------|---------------|
| `ai_languageModel` | LLM provider | OpenAI, Anthropic, Ollama |
| `ai_tool` | Tools for agents | HTTP Request Tool, Code Tool |
| `ai_memory` | Conversation memory | Buffer Memory, Window Memory |
| `ai_outputParser` | Parse LLM responses | Structured Output Parser |
| `ai_retriever` | RAG document retrieval | Vector Store Retriever |
| `ai_document` | Document loaders | PDF, Text, JSON loaders |
| `ai_embedding` | Embedding models | OpenAI Embeddings |
| `ai_textSplitter` | Chunk documents | Recursive Text Splitter |
| `ai_vectorStore` | Vector databases | Pinecone, Qdrant, Supabase |

---

## Common Validation Errors

### 1. Missing Required AI Connection

**Error**: `AI Agent requires a language model connection`

**Cause**: AI Agent node has no `ai_languageModel` input connected.

**Validation check**:
```javascript
// AI Agent requires ai_languageModel
{
  type: "n8n-nodes-langchain.agent",
  // Must have connection on ai_languageModel input
}
```

**Fix**: Connect a language model node (OpenAI, Anthropic, etc.) to the AI Agent's model input.

---

### 2. Incompatible Model for Operation

**Error**: `This operation requires a chat model`

**Cause**: Using a completion model where a chat model is required.

**Examples**:
| Operation | Requires | Common Mistake |
|-----------|----------|----------------|
| AI Agent | Chat model | Using text-davinci-003 |
| Chat Memory | Chat model | Using embedding model |
| Structured Output | Chat model with function calling | Using basic chat model |

**Fix**: Use compatible model:
```javascript
// ✅ Chat models for agents
"gpt-4", "gpt-4-turbo", "gpt-3.5-turbo"
"claude-3-opus", "claude-3-sonnet"

// ❌ Completion models (not for agents)
"text-davinci-003", "gpt-3.5-turbo-instruct"
```

---

### 3. Tool Configuration Errors

**Error**: `Tool 'X' has invalid configuration`

**Common issues**:

```javascript
// ❌ HTTP Request Tool - missing URL
{
  type: "n8n-nodes-langchain.toolHttpRequest",
  parameters: {
    // url is required!
  }
}

// ✅ Correct
{
  type: "n8n-nodes-langchain.toolHttpRequest",
  parameters: {
    url: "https://api.example.com/search",
    method: "GET"
  }
}
```

**Tool validation checklist**:
- [ ] Tool has a name (for agent to identify)
- [ ] Tool has a description (for agent to understand when to use)
- [ ] Required parameters are configured
- [ ] Return type is appropriate for agent consumption

---

### 4. Memory Node Misconnection

**Error**: `Memory node cannot be connected here`

**Cause**: Memory node connected to wrong input type.

**Validation rules**:
```
ai_memory → Can connect to:
  - AI Agent (memory input)
  - Conversational Chain

ai_memory → Cannot connect to:
  - Regular nodes
  - Tools
  - Retrievers
```

**Fix**: Ensure memory connects to a node that accepts `ai_memory` input type.

---

### 5. RAG Pipeline Validation

**Error**: `Vector store retriever requires embeddings`

**Complete RAG pipeline validation**:

```
Document Loader (ai_document)
    ↓
Text Splitter (ai_textSplitter)
    ↓
Embeddings (ai_embedding) ────┐
    ↓                         │
Vector Store (ai_vectorStore) ←┘
    ↓
Retriever (ai_retriever)
    ↓
AI Agent / Chain
```

**Common RAG errors**:

| Error | Cause | Fix |
|-------|-------|-----|
| `No embeddings configured` | Vector store missing embedding connection | Connect embedding node |
| `Document format not supported` | Wrong document loader | Use appropriate loader for file type |
| `Chunk size too large` | Text splitter misconfigured | Reduce chunkSize (default ~1000) |
| `Vector store not initialized` | Store empty or not indexed | Run indexing workflow first |

---

### 6. Output Parser Validation

**Error**: `Output parser schema invalid`

**Structured Output Parser requires valid schema**:

```javascript
// ❌ Invalid schema
{
  parameters: {
    schemaType: "manual",
    schema: "name, email"  // Not valid JSON schema
  }
}

// ✅ Valid schema
{
  parameters: {
    schemaType: "manual",
    schema: {
      type: "object",
      properties: {
        name: { type: "string" },
        email: { type: "string" }
      },
      required: ["name", "email"]
    }
  }
}
```

---

## AI Agent Validation Checklist

### Required Connections

```
┌─────────────────────────────────────┐
│           AI Agent Node             │
├─────────────────────────────────────┤
│ ✅ ai_languageModel (REQUIRED)      │
│ ⚪ ai_tool (optional, 0 to many)    │
│ ⚪ ai_memory (optional)             │
│ ⚪ ai_outputParser (optional)       │
└─────────────────────────────────────┘
```

### Agent Type Compatibility

| Agent Type | Requires Tools? | Memory Compatible? |
|------------|-----------------|-------------------|
| `conversationalAgent` | Optional | Yes |
| `openAiFunctionsAgent` | Yes (1+) | Yes |
| `reActAgent` | Yes (1+) | Yes |
| `planAndExecute` | Yes (1+) | Limited |

---

## Model-Specific Validation

### OpenAI Models

```javascript
// Validation by model capability
{
  "gpt-4-turbo": {
    maxTokens: 128000,
    supportsVision: true,
    supportsFunctions: true,
    supportsJson: true
  },
  "gpt-3.5-turbo": {
    maxTokens: 16385,
    supportsVision: false,
    supportsFunctions: true,
    supportsJson: true
  }
}
```

**Common OpenAI errors**:
- `Context length exceeded` → Reduce input or use model with higher limit
- `Invalid model` → Check model name spelling
- `Functions not supported` → Use function-capable model

### Anthropic Models

```javascript
{
  "claude-3-opus": {
    maxTokens: 200000,
    supportsVision: true
  },
  "claude-3-sonnet": {
    maxTokens: 200000,
    supportsVision: true
  }
}
```

### Ollama (Local) Models

```javascript
// Validate model is available locally
{
  model: "llama2",
  // Error if model not pulled: "Model 'llama2' not found"
  // Fix: ollama pull llama2
}
```

---

## Embedding Dimension Validation

Vector stores require matching embedding dimensions:

| Embedding Model | Dimensions |
|-----------------|------------|
| OpenAI text-embedding-ada-002 | 1536 |
| OpenAI text-embedding-3-small | 1536 |
| OpenAI text-embedding-3-large | 3072 |
| Cohere embed-english-v3 | 1024 |
| Ollama (varies) | Model-specific |

**Error**: `Dimension mismatch: expected 1536, got 3072`

**Fix**: Ensure embedding model matches vector store configuration.

---

## Token Limit Validation

### Calculating Token Usage

```javascript
// Approximate validation
const estimatedTokens =
  systemPrompt.length / 4 +
  userInput.length / 4 +
  (tools.length * 200) +  // Tool definitions
  (memoryMessages * 100); // Conversation history

if (estimatedTokens > modelMaxTokens * 0.8) {
  // Warning: approaching token limit
}
```

### Common Token Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Maximum context length exceeded` | Input too long | Truncate or summarize input |
| `Output truncated` | maxTokens too low | Increase maxTokens parameter |
| `Rate limit exceeded` | Too many requests | Add retry with backoff |

---

## Workflow Validation Patterns

### Pattern 1: Simple Agent

```
[Trigger] → [AI Agent] → [Output]
              ↑
         [Language Model]
```

Validation:
- ✅ Language model connected
- ✅ Agent has system prompt
- ✅ Output is handled

### Pattern 2: Agent with Tools

```
[Trigger] → [AI Agent] → [Output]
              ↑
         [Language Model]
              ↑
         [Tool 1] [Tool 2]
```

Validation:
- ✅ Each tool has name and description
- ✅ Tool descriptions are clear for agent
- ✅ Agent type supports tools

### Pattern 3: RAG Agent

```
[Trigger] → [AI Agent] → [Output]
              ↑    ↑
    [Model] [Retriever]
                 ↑
           [Vector Store]
                 ↑
           [Embeddings]
```

Validation:
- ✅ Vector store is populated
- ✅ Embeddings match store dimensions
- ✅ Retriever topK is reasonable (3-10)

---

## Error Messages Reference

| Message | Meaning | Fix |
|---------|---------|-----|
| `No language model configured` | Missing LLM connection | Connect model node |
| `Tool execution failed` | Tool returned error | Check tool configuration |
| `Memory limit exceeded` | Too many messages | Use window memory with limit |
| `Invalid tool response` | Tool output wrong format | Return proper JSON |
| `Model not found` | Wrong model name | Check model availability |
| `Embedding dimension mismatch` | Store/embedding incompatible | Use matching dimensions |
| `Rate limit exceeded` | Too many API calls | Add delays or retries |

---

## Best Practices

1. **Start simple** — Test with basic agent before adding tools
2. **Validate tools individually** — Test each tool before connecting to agent
3. **Monitor token usage** — Log token consumption for cost control
4. **Use appropriate memory** — Window memory for long conversations
5. **Test with edge cases** — Empty input, very long input, special characters
6. **Version your prompts** — Track system prompt changes

---

## Summary

1. **Required**: AI Agent needs `ai_languageModel` connection
2. **Tools**: Must have name, description, and valid configuration
3. **Memory**: Only connects to nodes with `ai_memory` input
4. **RAG**: Validate full pipeline (loader → splitter → embeddings → store → retriever)
5. **Models**: Match model capabilities to requirements (functions, vision, tokens)
6. **Embeddings**: Dimensions must match vector store configuration
