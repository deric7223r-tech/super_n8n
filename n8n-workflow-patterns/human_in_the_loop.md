# Human-in-the-Loop Pattern

**Use Case**: Pause workflow execution to wait for human input, approval, or review before continuing — combines automation with human judgment.

---

## Pattern Structure

```
Simple Approval:
  Trigger → Process → Slack (ask approval) → Wait (for webhook)
      → IF (approved?) → [Yes] → Execute Action → Confirm
                       → [No] → Log Rejection → Notify

Form-Based Input:
  Schedule → Generate Report → Form Trigger (review & adjust)
      → Process Adjustments → Publish

Escalation Chain:
  Trigger → Notify Approver 1 → Wait (timeout: 4h)
      → IF (responded?)
          → [Yes] → Process Response
          → [No] → Escalate to Approver 2 → Wait (timeout: 2h)
              → IF (responded?)
                  → [Yes] → Process Response
                  → [No] → Auto-Reject / Alert Manager
```

**Key Characteristic**: Workflow execution pauses at a human decision point and resumes when the human acts.

---

## Core Components

### 1. Wait Node

Pauses workflow execution until a condition is met:

```javascript
// Wait for webhook callback
{
  resume: "webhook",
  options: {
    webhookSuffix: "approval-{{$json.requestId}}" // Unique per request
  }
}

// Wait for a fixed time
{
  resume: "timeInterval",
  amount: 24,
  unit: "hours"
}

// Wait for a specific date/time
{
  resume: "specificTime",
  dateTime: "={{$json.deadline}}"
}
```

### 2. Approval via Webhook Links

Generate approve/reject URLs that resume the workflow:

```javascript
// Code node: Generate approval links
const executionId = $execution.id;
const baseUrl = 'https://your-n8n.com/webhook';
const requestId = $json.requestId || $json.id;

// These URLs will resume the Wait node
const approveUrl = `${baseUrl}/approval-${requestId}?action=approve&by={{encodeURIComponent($json.approverEmail)}}`;
const rejectUrl = `${baseUrl}/approval-${requestId}?action=reject&by={{encodeURIComponent($json.approverEmail)}}`;

return [{
  json: {
    ...($input.first().json),
    approveUrl,
    rejectUrl,
    requestId
  }
}];
```

### 3. Slack Interactive Approval

Send a Slack message with approve/reject buttons:

```javascript
// Slack node: Post approval request with action buttons
{
  channel: "#approvals",
  text: "",
  attachments: [
    {
      color: "#f0ad4e",
      title: "Approval Required",
      text: "={{$json.description}}",
      fields: [
        { title: "Requested By", value: "={{$json.requester}}", short: true },
        { title: "Amount", value: "={{$json.amount}}", short: true },
        { title: "Category", value: "={{$json.category}}", short: true }
      ],
      actions: [
        {
          type: "button",
          text: "Approve",
          url: "={{$json.approveUrl}}",
          style: "primary"
        },
        {
          type: "button",
          text: "Reject",
          url: "={{$json.rejectUrl}}",
          style: "danger"
        }
      ]
    }
  ]
}
```

### 4. Email Approval

Send an email with clickable approve/reject links:

```javascript
// Send Email node
{
  to: "={{$json.approverEmail}}",
  subject: "Action Required: Approve {{$json.title}}",
  html: `
    <h2>Approval Request</h2>
    <p><strong>From:</strong> ={{$json.requester}}</p>
    <p><strong>Description:</strong> ={{$json.description}}</p>
    <p><strong>Amount:</strong> $={{$json.amount}}</p>

    <table cellpadding="0" cellspacing="0">
      <tr>
        <td style="padding: 10px;">
          <a href="={{$json.approveUrl}}"
             style="background-color: #28a745; color: white; padding: 12px 24px;
                    text-decoration: none; border-radius: 4px; font-weight: bold;">
            Approve
          </a>
        </td>
        <td style="padding: 10px;">
          <a href="={{$json.rejectUrl}}"
             style="background-color: #dc3545; color: white; padding: 12px 24px;
                    text-decoration: none; border-radius: 4px; font-weight: bold;">
            Reject
          </a>
        </td>
      </tr>
    </table>

    <p style="color: #666; font-size: 12px;">
      This request expires in 48 hours.
    </p>
  `
}
```

### 5. Form Trigger for Human Input

Use n8n's Form Trigger to collect structured input:

```javascript
// Form Trigger node
{
  path: "review-form",
  formTitle: "Review & Approve",
  formDescription: "Please review the following data and submit your decision.",
  formFields: [
    {
      fieldLabel: "Decision",
      fieldType: "dropdown",
      requiredField: true,
      fieldOptions: ["Approve", "Reject", "Request Changes"]
    },
    {
      fieldLabel: "Comments",
      fieldType: "textarea",
      requiredField: false
    },
    {
      fieldLabel: "Priority Override",
      fieldType: "dropdown",
      requiredField: false,
      fieldOptions: ["Normal", "High", "Urgent"]
    }
  ]
}
```

---

## Common Use Cases

### 1. Purchase Order Approval
```
Form Trigger (PO request) → Code (check amount)
    → IF (amount > $5000?)
        → [True] → Slack (notify manager) → Wait (webhook, 48h timeout)
            → IF (approved?) → Create PO → Notify Requester
                             → Log Rejection → Notify Requester
        → [False] → Auto-Approve → Create PO → Notify Requester
```

### 2. Content Moderation
```
Webhook (new content) → AI Agent (classify content)
    → Switch (classification)
        → [safe] → Publish Immediately
        → [uncertain] → Slack (human review) → Wait → IF (approve?) → Publish / Delete
        → [harmful] → Auto-Delete → Log → Alert
```

### 3. Data Quality Review
```
Schedule → Extract Data → Code (validate)
    → IF (issues found?)
        → [True] → Email (send report with issues)
            → Form Trigger (corrections form)
            → Apply Corrections → Load to Database
        → [False] → Load to Database Directly
```

### 4. Deployment Approval
```
Webhook (CI/CD pipeline) → Code (build summary)
    → Slack (deployment approval, #releases channel)
    → Wait (webhook, 1h timeout)
    → IF (approved?)
        → [True] → HTTP Request (trigger deploy) → Slack (deployed!)
        → [False/Timeout] → Slack (deployment cancelled)
```

### 5. Exception Handling (Manual Intervention)
```
Main Workflow → Process Items (continueOnFail)
    → IF (error?)
        → [True] → Slack (manual fix needed, with item data)
            → Wait (webhook) → Receive corrected data
            → Resume Processing
        → [False] → Continue Normal Flow
```

### 6. Multi-Level Approval Chain
```
Request → IF (amount > $50k?)
    → [True] → VP Approval → Wait → IF (VP approved?)
        → [True] → CFO Approval → Wait → IF (CFO approved?)
            → [True] → Execute
            → [False/Timeout] → Reject
        → [False/Timeout] → Reject
    → [False] → Manager Approval → Wait → Execute/Reject
```

### 7. Scheduled Report with Human Review
```
Schedule (weekly) → Generate Report → Google Sheets (write draft)
    → Slack (report ready for review, link to sheet)
    → Wait (webhook, 24h)
    → Google Sheets (read reviewed version)
    → Email (send final report to stakeholders)
```

---

## Timeout Handling

### Wait Node with Timeout

The Wait node can be configured with a timeout, but n8n doesn't natively timeout Wait nodes. Implement timeout with a parallel pattern:

```
Trigger → Set (deadline = now + 48h)
    → Slack (send approval request)
    → Wait (for webhook callback)

Separate Timeout Workflow:
    Schedule (check every hour) → Postgres (find pending approvals past deadline)
        → IF (expired approvals found?)
            → [True] → Auto-Reject → Notify → Update Status
```

### Timeout via Dual Workflow

```
Workflow A (Main):
  Trigger → Save Request to DB (status: pending) → Notify Approver
      → Wait (webhook) → Process Response → Update DB (status: completed)

Workflow B (Timeout Checker):
  Schedule (every 30 min) → DB Query (pending AND created_at < now - 48h)
      → IF (expired found?) → Auto-Reject → Update DB → Notify
```

### Inline Timeout with Wait Node

```javascript
// Wait node: Resume after time OR webhook (whichever comes first)
// Option 1: Use Wait with webhook resume
{
  resume: "webhook",
  options: {
    webhookSuffix: "approval-{{$json.id}}"
  }
}

// Separate scheduled workflow checks for timeouts
// and calls the same webhook with action=timeout
```

---

## Escalation Chains

### Time-Based Escalation

```
Request → Notify Level 1 (team lead)
    → Wait (4 hours)
    → IF (responded?)
        → [Yes] → Process
        → [No] → Notify Level 2 (manager)
            → Wait (2 hours)
            → IF (responded?)
                → [Yes] → Process
                → [No] → Notify Level 3 (director) + Auto-Action
```

### Implementation with Database Tracking

```javascript
// Code node: Manage escalation state
const staticData = $getWorkflowStaticData('global');
const requestId = $json.requestId;
const escalationKey = `escalation_${requestId}`;

const escalation = staticData[escalationKey] || {
  level: 0,
  startedAt: Date.now(),
  attempts: []
};

const escalationChain = [
  { role: 'Team Lead', channel: '#team-leads', timeout: 4 * 3600000 },
  { role: 'Manager', channel: '#managers', timeout: 2 * 3600000 },
  { role: 'Director', channel: '#directors', timeout: 1 * 3600000 }
];

escalation.level++;
escalation.attempts.push({
  level: escalation.level,
  notifiedAt: Date.now()
});

staticData[escalationKey] = escalation;

const currentLevel = escalationChain[escalation.level - 1];

if (!currentLevel) {
  // All levels exhausted
  return [{ json: { action: 'auto_reject', reason: 'No response from any approver' } }];
}

return [{
  json: {
    ...currentLevel,
    requestId,
    escalationLevel: escalation.level,
    maxLevel: escalationChain.length
  }
}];
```

---

## Audit Trail & Logging

### Track Every Decision

```javascript
// Code node: Log approval decision
const auditEntry = {
  requestId: $json.requestId,
  action: $json.action, // approve, reject, escalate, timeout
  decidedBy: $json.decidedBy || 'system',
  decidedAt: new Date().toISOString(),
  comments: $json.comments || '',
  metadata: {
    executionId: $execution.id,
    workflowId: $workflow.id,
    escalationLevel: $json.escalationLevel || 0,
    responseTimeMs: Date.now() - new Date($json.requestedAt).getTime()
  }
};

return [{ json: auditEntry }];
```

```javascript
// Postgres: Insert audit record
{
  operation: "executeQuery",
  query: `
    INSERT INTO approval_audit_log
    (request_id, action, decided_by, decided_at, comments, metadata)
    VALUES ($1, $2, $3, $4, $5, $6)
  `,
  parameters: "={{[$json.requestId, $json.action, $json.decidedBy, $json.decidedAt, $json.comments, JSON.stringify($json.metadata)]}}"
}
```

### Audit Dashboard Data

```javascript
// Code node: Prepare audit summary
const items = $input.all();

const summary = {
  totalRequests: items.length,
  approved: items.filter(i => i.json.action === 'approve').length,
  rejected: items.filter(i => i.json.action === 'reject').length,
  timedOut: items.filter(i => i.json.action === 'timeout').length,
  avgResponseTimeHours: items.reduce((sum, i) =>
    sum + (i.json.metadata?.responseTimeMs || 0), 0) / items.length / 3600000
};

summary.approvalRate = `${((summary.approved / summary.totalRequests) * 100).toFixed(1)}%`;

return [{ json: summary }];
```

---

## Error Handling Patterns

### Pattern 1: Approval Expiry
```
Wait (webhook) → IF (action == 'timeout'?)
    → [True] → Auto-Reject → Log → Notify Requester ("Request expired")
    → [False] → Process Decision
```

### Pattern 2: Invalid Response
```
Wait (webhook) → IF (action is valid? [approve|reject])
    → [True] → Process
    → [False] → Slack (invalid response, please try again)
        → Wait (webhook, retry) → Process
```

### Pattern 3: Approver Unavailable
```
Notify Approver → Wait → IF (responded?)
    → [No] → Code (check backup approver list)
        → Notify Backup → Wait → Process
```

### Pattern 4: Concurrent Approvals
```javascript
// Code node: Prevent double-processing
const staticData = $getWorkflowStaticData('global');
const requestId = $json.requestId;

if (staticData[`processed_${requestId}`]) {
  // Already processed — ignore duplicate
  return [{ json: { skipped: true, reason: 'Already processed' } }];
}

// Mark as processed
staticData[`processed_${requestId}`] = {
  processedAt: Date.now(),
  processedBy: $json.decidedBy
};

return [{ json: { ...($input.first().json), skipped: false } }];
```

---

## Performance Considerations

### 1. Keep Wait Durations Reasonable
- Short waits (minutes) are fine for interactive approvals
- Long waits (days/weeks) should use database persistence, not in-memory Wait
- Workflows waiting for webhooks consume execution slots

### 2. Use Database for State
- Don't rely solely on workflow execution state for long-running approvals
- Store pending requests in a database
- Use a separate checker workflow to handle timeouts

### 3. Idempotent Approval Processing
- Clicking "Approve" twice should not process the request twice
- Use a processed flag or database constraint

### 4. Batch Approvals
- If many items need approval, batch them into a single review
- Send one message with multiple items, not one message per item

```javascript
// Code node: Group pending approvals for batch review
const items = $input.all();
const batchId = `batch-${Date.now()}`;

// Create a summary for batch review
const summary = items.map((item, i) => ({
  index: i + 1,
  description: item.json.description,
  amount: item.json.amount,
  requester: item.json.requester
}));

return [{
  json: {
    batchId,
    itemCount: items.length,
    totalAmount: items.reduce((s, i) => s + (i.json.amount || 0), 0),
    items: summary,
    approveAllUrl: `https://n8n.example.com/webhook/batch-approve/${batchId}`,
    reviewUrl: `https://n8n.example.com/webhook-form/batch-review/${batchId}`
  }
}];
```

---

## Common Gotchas

### 1. Wait Node Execution Persistence
❌ **Wrong**: Assuming Wait node survives n8n restart
```
// If n8n restarts while a Wait node is paused,
// the execution may be lost (depends on execution mode)
```

✅ **Correct**: Use database persistence for critical approvals
```
Save request to DB (status: pending) → Notify → Wait
// Separate timeout-checker workflow handles lost executions
```

### 2. Webhook URL Hardcoding
❌ **Wrong**: Hardcoding the n8n webhook URL
```javascript
const url = 'http://localhost:5678/webhook/approval'; // Breaks in production
```

✅ **Correct**: Use n8n environment or construct dynamically
```javascript
// Use the webhook URL from the Wait node configuration
// Or store the base URL in workflow static data / environment variable
const baseUrl = '={{$env.N8N_WEBHOOK_URL}}';
```

### 3. Missing Duplicate Protection
❌ **Wrong**: No check for double-clicks on approve button
```
Wait → Process Approval → Charge Customer
// User clicks approve twice → charged twice
```

✅ **Correct**: Check if already processed before acting
```
Wait → Code (check if already processed)
    → IF (already processed?) → Skip
    → IF (not processed?) → Mark processed → Charge Customer
```

### 4. No Timeout Handling
❌ **Wrong**: Wait forever for human response
```
Notify → Wait (no timeout) → ... (waits forever)
```

✅ **Correct**: Implement timeout via separate checker workflow
```
Notify → Wait (webhook)
// Separate: Schedule → Check pending > 48h → Auto-action + Cancel Wait
```

### 5. Approval Without Context
❌ **Wrong**: "Please approve request #12345" (no details)

✅ **Correct**: Include all relevant information in the approval message
```
"Purchase Request #12345
 Requester: John Smith
 Amount: $2,500
 Category: Software License
 Description: Annual Figma subscription
 [Approve] [Reject]"
```

### 6. No Audit Trail
❌ **Wrong**: Approval decisions not logged anywhere

✅ **Correct**: Log every decision with who, when, and what
```
Process Decision → Log to audit table → Continue
```

---

## Real Template Examples

**Approval Workflows**:
- Search: `search_templates({ query: "approval workflow" })`
- Common patterns: Form → Notify → Wait → Process

**Slack Approvals**:
- Search: `search_templates({ query: "slack approval" })`
- Common patterns: Request → Slack message → Wait → Execute

**Form-Based Input**:
- Search: `search_templates({ query: "form trigger review" })`
- Common patterns: Schedule → Generate → Form → Publish

---

## Checklist

### Planning Phase
- [ ] Define what requires human approval vs auto-processing
- [ ] Set approval thresholds (e.g., amount > $X requires approval)
- [ ] Define who approves (specific person, role, channel)
- [ ] Set timeout duration (how long to wait for response)
- [ ] Plan escalation chain (who's next if no response)
- [ ] Define what happens on timeout (auto-approve, auto-reject, escalate)

### Implementation Phase
- [ ] Create approval notification (Slack, email, or form)
- [ ] Include all relevant context in approval message
- [ ] Set up Wait node with webhook resume
- [ ] Generate unique approve/reject URLs per request
- [ ] Implement response processing (IF: approved/rejected)
- [ ] Add duplicate-click protection
- [ ] Store pending requests in database
- [ ] Create timeout-checker workflow
- [ ] Set up audit trail logging

### Testing Phase
- [ ] Test approve flow end-to-end
- [ ] Test reject flow end-to-end
- [ ] Test timeout scenario
- [ ] Test double-click on approve (should not double-process)
- [ ] Test escalation chain
- [ ] Verify audit log records all decisions
- [ ] Test with n8n restart during Wait (persistence)

### Deployment Phase
- [ ] Verify webhook URLs work in production
- [ ] Confirm approval notifications reach the right people
- [ ] Activate timeout-checker workflow
- [ ] Monitor first real approvals
- [ ] Set up dashboard for pending approvals
- [ ] Document approval thresholds and escalation rules

---

## Summary

**Key Points**:
1. **Wait node** pauses execution until webhook callback or timeout
2. **Generate unique URLs** per approval request — include request ID in webhook path
3. **Always include context** in approval messages — reviewers need enough info to decide
4. **Implement timeout handling** — don't wait forever; use a checker workflow
5. **Protect against duplicates** — clicking approve twice should not process twice
6. **Log every decision** — audit trail with who, when, what, and why
7. **Escalation chains** — if no response, escalate to next level automatically

**Related Files**:
- [conditional_branching.md](conditional_branching.md) — IF/Switch for approval routing
- [error_handling_retry.md](error_handling_retry.md) — Handling timeout and failure
- [multi_service_orchestration.md](multi_service_orchestration.md) — Multi-step approval chains
- [scheduled_tasks.md](scheduled_tasks.md) — Timeout checker workflows
- [webhook_processing.md](webhook_processing.md) — Webhook-based approval callbacks
