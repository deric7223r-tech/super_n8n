---
name: n8n-workflow-patterns
description: Proven workflow architectural patterns from real n8n workflows. Use when building new workflows, designing workflow structure, choosing workflow patterns, planning workflow architecture, or asking about webhook processing, HTTP API integration, database operations, AI agent workflows, scheduled tasks, error handling, retry logic, conditional branching, data transformation pipelines, ETL, multi-service orchestration, fan-out fan-in, human-in-the-loop, or approval workflows.
---

# n8n Workflow Patterns

Proven architectural patterns for building n8n workflows.

---

## The 10 Core Patterns

Based on analysis of real workflow usage:

1. **[Webhook Processing](webhook_processing.md)** (Most Common)
   - Receive HTTP requests → Process → Output
   - Pattern: Webhook → Validate → Transform → Respond/Notify

2. **[HTTP API Integration](http_api_integration.md)**
   - Fetch from REST APIs → Transform → Store/Use
   - Pattern: Trigger → HTTP Request → Transform → Action → Error Handler

3. **[Database Operations](database_operations.md)**
   - Read/Write/Sync database data
   - Pattern: Schedule → Query → Transform → Write → Verify

4. **[AI Agent Workflow](ai_agent_workflow.md)**
   - AI agents with tools and memory
   - Pattern: Trigger → AI Agent (Model + Tools + Memory) → Output

5. **[Scheduled Tasks](scheduled_tasks.md)**
   - Recurring automation workflows
   - Pattern: Schedule → Fetch → Process → Deliver → Log

6. **[Error Handling & Retry](error_handling_retry.md)**
   - Resilient workflows with retry, fallback, and alerting
   - Pattern: Node (continueOnFail) → IF (error?) → Retry/Fallback/Dead Letter

7. **[Conditional Branching](conditional_branching.md)**
   - Route execution based on data values or business rules
   - Pattern: Trigger → IF/Switch → [Branch A] / [Branch B] → Merge

8. **[Data Transformation Pipelines](data_transformation_pipelines.md)**
   - ETL/ELT workflows — extract, transform, load
   - Pattern: Source → Extract → Transform → Validate → Load → Verify

9. **[Multi-Service Orchestration](multi_service_orchestration.md)**
   - Fan-out/fan-in across multiple services
   - Pattern: Trigger → [Service A + B + C] → Merge → Aggregate → Output

10. **[Human-in-the-Loop](human_in_the_loop.md)**
    - Pause for human approval, review, or input
    - Pattern: Trigger → Process → Notify → Wait (approval) → Execute/Reject

---

## Pattern Selection Guide

### When to use each pattern:

**Webhook Processing** - Use when:
- Receiving data from external systems
- Building integrations (Slack commands, form submissions, GitHub webhooks)
- Need instant response to events
- Example: "Receive Stripe payment webhook → Update database → Send confirmation"

**HTTP API Integration** - Use when:
- Fetching data from external APIs
- Synchronizing with third-party services
- Building data pipelines
- Example: "Fetch GitHub issues → Transform → Create Jira tickets"

**Database Operations** - Use when:
- Syncing between databases
- Running database queries on schedule
- ETL workflows
- Example: "Read Postgres records → Transform → Write to MySQL"

**AI Agent Workflow** - Use when:
- Building conversational AI
- Need AI with tool access
- Multi-step reasoning tasks
- Example: "Chat with AI that can search docs, query database, send emails"

**Scheduled Tasks** - Use when:
- Recurring reports or summaries
- Periodic data fetching
- Maintenance tasks
- Example: "Daily: Fetch analytics → Generate report → Email team"

**Error Handling & Retry** - Use when:
- External API calls may fail (timeouts, rate limits)
- Need retry logic with backoff
- Want alerting on workflow failures
- Example: "HTTP Request fails → Retry 3 times with backoff → Dead letter queue"

**Conditional Branching** - Use when:
- Different actions based on data values
- Routing events by type
- Multi-path decision logic
- Example: "Webhook event → Switch by type → Handle each differently"

**Data Transformation Pipelines** - Use when:
- Moving data between systems (ETL)
- Cleaning, normalizing, or enriching data
- Format conversion (CSV→DB, API→Sheets)
- Example: "Extract from API → Validate → Deduplicate → Load to Postgres"

**Multi-Service Orchestration** - Use when:
- Calling multiple APIs in parallel
- Aggregating data from several sources
- Distributed transactions across services
- Example: "Get user from CRM + Orders + Support → Merge → Unified profile"

**Human-in-the-Loop** - Use when:
- Approval workflows (purchase orders, deployments)
- Content moderation or review
- Exception handling requiring human judgment
- Example: "Purchase request → Slack approval → Wait → Process or Reject"

---

## Common Workflow Components

All patterns share these building blocks:

### 1. Triggers
- **Webhook** - HTTP endpoint (instant)
- **Schedule** - Cron-based timing (periodic)
- **Manual** - Click to execute (testing)
- **Polling** - Check for changes (intervals)

### 2. Data Sources
- **HTTP Request** - REST APIs
- **Database nodes** - Postgres, MySQL, MongoDB
- **Service nodes** - Slack, Google Sheets, etc.
- **Code** - Custom JavaScript/Python

### 3. Transformation
- **Set** - Map/transform fields
- **Code** - Complex logic
- **IF/Switch** - Conditional routing
- **Merge** - Combine data streams

### 4. Outputs
- **HTTP Request** - Call APIs
- **Database** - Write data
- **Communication** - Email, Slack, Discord
- **Storage** - Files, cloud storage

### 5. Error Handling
- **Error Trigger** - Catch workflow errors
- **IF** - Check for error conditions
- **Stop and Error** - Explicit failure
- **Continue On Fail** - Per-node setting

---

## Workflow Creation Checklist

When building ANY workflow, follow this checklist:

### Planning Phase
- [ ] Identify the pattern (webhook, API, database, AI, scheduled)
- [ ] List required nodes (use search_nodes)
- [ ] Understand data flow (input → transform → output)
- [ ] Plan error handling strategy

### Implementation Phase
- [ ] Create workflow with appropriate trigger
- [ ] Add data source nodes
- [ ] Configure authentication/credentials
- [ ] Add transformation nodes (Set, Code, IF)
- [ ] Add output/action nodes
- [ ] Configure error handling

### Validation Phase
- [ ] Validate each node configuration (validate_node)
- [ ] Validate complete workflow (validate_workflow)
- [ ] Test with sample data
- [ ] Handle edge cases (empty data, errors)

### Deployment Phase
- [ ] Review workflow settings (execution order, timeout, error handling)
- [ ] Activate workflow using `activateWorkflow` operation
- [ ] Monitor first executions
- [ ] Document workflow purpose and data flow

---

## Data Flow Patterns

### Linear Flow
```
Trigger → Transform → Action → End
```
**Use when**: Simple workflows with single path

### Branching Flow
```
Trigger → IF → [True Path]
             └→ [False Path]
```
**Use when**: Different actions based on conditions

### Parallel Processing
```
Trigger → [Branch 1] → Merge
       └→ [Branch 2] ↗
```
**Use when**: Independent operations that can run simultaneously

### Loop Pattern
```
Trigger → Split in Batches → Process → Loop (until done)
```
**Use when**: Processing large datasets in chunks

### Error Handler Pattern
```
Main Flow → [Success Path]
         └→ [Error Trigger → Error Handler]
```
**Use when**: Need separate error handling workflow

---

## Common Gotchas

### 1. Webhook Data Structure
**Problem**: Can't access webhook payload data

**Solution**: Data is nested under `$json.body`
```javascript
❌ {{$json.email}}
✅ {{$json.body.email}}
```
See: n8n Expression Syntax skill

### 2. Multiple Input Items
**Problem**: Node processes all input items, but I only want one

**Solution**: Use "Execute Once" mode or process first item only
```javascript
{{$json[0].field}}  // First item only
```

### 3. Authentication Issues
**Problem**: API calls failing with 401/403

**Solution**:
- Configure credentials properly
- Use the "Credentials" section, not parameters
- Test credentials before workflow activation

### 4. Node Execution Order
**Problem**: Nodes executing in unexpected order

**Solution**: Check workflow settings → Execution Order
- v0: Top-to-bottom (legacy)
- v1: Connection-based (recommended)

### 5. Expression Errors
**Problem**: Expressions showing as literal text

**Solution**: Use {{}} around expressions
- See n8n Expression Syntax skill for details

---

## Integration with Other Skills

These skills work together with Workflow Patterns:

**n8n MCP Tools Expert** - Use to:
- Find nodes for your pattern (search_nodes)
- Understand node operations (get_node)
- Create workflows (n8n_create_workflow)
- Deploy templates (n8n_deploy_template)
- Use ai_agents_guide for AI pattern guidance

**n8n Expression Syntax** - Use to:
- Write expressions in transformation nodes
- Access webhook data correctly ({{$json.body.field}})
- Reference previous nodes ({{$node["Node Name"].json.field}})

**n8n Node Configuration** - Use to:
- Configure specific operations for pattern nodes
- Understand node-specific requirements

**n8n Validation Expert** - Use to:
- Validate workflow structure
- Fix validation errors
- Ensure workflow correctness before deployment

---

## Pattern Statistics

Common workflow patterns:

**Most Common Triggers**:
1. Webhook - 35%
2. Schedule (periodic tasks) - 28%
3. Manual (testing/admin) - 22%
4. Service triggers (Slack, email, etc.) - 15%

**Most Common Transformations**:
1. Set (field mapping) - 68%
2. Code (custom logic) - 42%
3. IF (conditional routing) - 38%
4. Switch (multi-condition) - 18%

**Most Common Outputs**:
1. HTTP Request (APIs) - 45%
2. Slack - 32%
3. Database writes - 28%
4. Email - 24%

**Average Workflow Complexity**:
- Simple (3-5 nodes): 42%
- Medium (6-10 nodes): 38%
- Complex (11+ nodes): 20%

---

## Quick Start Examples

### Example 1: Simple Webhook → Slack
```
1. Webhook (path: "form-submit", POST)
2. Set (map form fields)
3. Slack (post message to #notifications)
```

### Example 2: Scheduled Report
```
1. Schedule (daily at 9 AM)
2. HTTP Request (fetch analytics)
3. Code (aggregate data)
4. Email (send formatted report)
5. Error Trigger → Slack (notify on failure)
```

### Example 3: Database Sync
```
1. Schedule (every 15 minutes)
2. Postgres (query new records)
3. IF (check if records exist)
4. MySQL (insert records)
5. Postgres (update sync timestamp)
```

### Example 4: AI Assistant
```
1. Webhook (receive chat message)
2. AI Agent
   ├─ OpenAI Chat Model (ai_languageModel)
   ├─ HTTP Request Tool (ai_tool)
   ├─ Database Tool (ai_tool)
   └─ Window Buffer Memory (ai_memory)
3. Webhook Response (send AI reply)
```

### Example 5: API Integration
```
1. Manual Trigger (for testing)
2. HTTP Request (GET /api/users)
3. Split In Batches (process 100 at a time)
4. Set (transform user data)
5. Postgres (upsert users)
6. Loop (back to step 3 until done)
```

### Example 6: Error Handling with Retry
```
1. Schedule (every hour)
2. HTTP Request (continueOnFail: true)
3. IF (error?)
   → True: Code (retry logic, attempt < 3) → Wait (backoff) → Loop to step 2
   → True: (attempt >= 3) → Dead Letter DB → Slack alert
   → False: Process data → Output
```

### Example 7: Conditional Branching
```
1. Webhook (receive event)
2. Switch (event.type)
   ├─ "order.created" → Process Order → Update DB
   ├─ "order.refunded" → Process Refund → Notify Finance
   ├─ "user.signup" → Create Account → Welcome Email
   └─ Default → Log Unknown Event
```

### Example 8: ETL Data Pipeline
```
1. Schedule (nightly at 2 AM)
2. Postgres (SELECT new records since checkpoint)
3. Code (validate + transform)
4. Code (deduplicate by email)
5. Split In Batches (100)
6. HTTP Request (POST to destination API)
7. Loop → Update checkpoint → Slack (ETL complete: X rows)
```

### Example 9: Multi-Service Orchestration
```
1. Webhook (get customer 360 view)
2. [Parallel branches]:
   ├─ HTTP Request (CRM profile)
   ├─ HTTP Request (order history)
   └─ HTTP Request (support tickets)
3. Merge (combine all)
4. Code (build unified profile)
5. Webhook Response (return profile)
```

### Example 10: Human-in-the-Loop Approval
```
1. Form Trigger (purchase request)
2. IF (amount > $5000?)
   → True: Slack (approval message with buttons)
         → Wait (webhook callback, 48h)
         → IF (approved?) → Create PO → Notify
                          → Log rejection → Notify
   → False: Auto-approve → Create PO → Notify
```

---

## Detailed Pattern Files

For comprehensive guidance on each pattern:

- **[webhook_processing.md](webhook_processing.md)** - Webhook patterns, data structure, response handling
- **[http_api_integration.md](http_api_integration.md)** - REST APIs, authentication, pagination, retries
- **[database_operations.md](database_operations.md)** - Queries, sync, transactions, batch processing
- **[ai_agent_workflow.md](ai_agent_workflow.md)** - AI agents, tools, memory, langchain nodes
- **[scheduled_tasks.md](scheduled_tasks.md)** - Cron schedules, reports, maintenance tasks
- **[error_handling_retry.md](error_handling_retry.md)** - Error handling, retry with backoff, circuit breaker, dead letter
- **[conditional_branching.md](conditional_branching.md)** - IF/Switch routing, filtering, merge patterns
- **[data_transformation_pipelines.md](data_transformation_pipelines.md)** - ETL pipelines, data validation, deduplication
- **[multi_service_orchestration.md](multi_service_orchestration.md)** - Fan-out/fan-in, parallel services, saga pattern
- **[human_in_the_loop.md](human_in_the_loop.md)** - Approval workflows, Wait node, escalation chains

---

## Real Template Examples

From n8n template library:

**Template #2947**: Weather to Slack
- Pattern: Scheduled Task
- Nodes: Schedule → HTTP Request (weather API) → Set → Slack
- Complexity: Simple (4 nodes)

**Webhook Processing**: Most common pattern
- Most common: Form submissions, payment webhooks, chat integrations

**HTTP API**: Common pattern
- Most common: Data fetching, third-party integrations

**Database Operations**: Common pattern
- Most common: ETL, data sync, backup workflows

**AI Agents**: Growing in usage
- Most common: Chatbots, content generation, data analysis

Use `search_templates` and `get_template` from n8n-mcp tools to find examples!

---

## Best Practices

### ✅ Do

- Start with the simplest pattern that solves your problem
- Plan your workflow structure before building
- Use error handling on all workflows
- Test with sample data before activation
- Follow the workflow creation checklist
- Use descriptive node names
- Document complex workflows (notes field)
- Monitor workflow executions after deployment

### ❌ Don't

- Build workflows in one shot (iterate! avg 56s between edits)
- Skip validation before activation
- Ignore error scenarios
- Use complex patterns when simple ones suffice
- Hardcode credentials in parameters
- Forget to handle empty data cases
- Mix multiple patterns without clear boundaries
- Deploy without testing

---

## Summary

**Key Points**:
1. **10 core patterns** cover 95%+ of workflow use cases
2. **Webhook processing** is the most common pattern
3. **Error handling** and **conditional branching** are cross-cutting — use them in every pattern
4. Use the **workflow creation checklist** for every workflow
5. **Plan pattern** → **Select nodes** → **Build** → **Validate** → **Deploy**
6. Integrate with other skills for complete workflow development

**Next Steps**:
1. Identify your use case pattern
2. Read the detailed pattern file
3. Use n8n MCP Tools Expert to find nodes
4. Follow the workflow creation checklist
5. Use n8n Validation Expert to validate

**Related Skills**:
- n8n MCP Tools Expert - Find and configure nodes
- n8n Expression Syntax - Write expressions correctly
- n8n Validation Expert - Validate and fix errors
- n8n Node Configuration - Configure specific operations
