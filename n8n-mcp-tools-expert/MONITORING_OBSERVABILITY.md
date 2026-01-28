# Monitoring and Observability

**Purpose**: Monitor workflow executions, track errors, analyze performance, and implement observability using n8n-mcp tools.

---

## Execution Monitoring

### List Recent Executions

```javascript
// Get recent executions
const executions = await n8n_executions({
  limit: 100
});

// Filter by status
const failed = executions.filter(e => e.status === 'error');
const running = executions.filter(e => e.status === 'running');
const success = executions.filter(e => e.status === 'success');
```

### Filter Executions by Workflow

```javascript
// Get executions for specific workflow
const workflowExecutions = await n8n_executions({
  workflowId: "abc123",
  limit: 50,
  status: "all"  // or "error", "success", "waiting"
});
```

### Get Execution Details

```javascript
// Get detailed execution data
const execution = await n8n_executions({
  executionId: "exec-123"
});

// Execution includes:
// - id: Execution ID
// - workflowId: Workflow that ran
// - status: success/error/waiting/running
// - startedAt: Start timestamp
// - stoppedAt: End timestamp (if finished)
// - data: Full execution data including node outputs
```

---

## Error Tracking

### Track Failed Executions

```javascript
async function getRecentErrors(hours = 24) {
  const executions = await n8n_executions({
    limit: 500,
    status: "error"
  });

  const cutoff = new Date(Date.now() - hours * 60 * 60 * 1000);

  return executions.filter(e =>
    new Date(e.startedAt) > cutoff
  );
}
```

### Aggregate Errors by Workflow

```javascript
async function errorsByWorkflow(hours = 24) {
  const errors = await getRecentErrors(hours);

  const byWorkflow = {};
  errors.forEach(e => {
    const id = e.workflowId;
    byWorkflow[id] = byWorkflow[id] || {
      workflowId: id,
      count: 0,
      errors: []
    };
    byWorkflow[id].count++;
    byWorkflow[id].errors.push({
      executionId: e.id,
      startedAt: e.startedAt,
      errorMessage: e.data?.resultData?.error?.message
    });
  });

  return Object.values(byWorkflow).sort((a, b) => b.count - a.count);
}
```

### Extract Error Details

```javascript
async function getErrorDetails(executionId) {
  const execution = await n8n_executions({ executionId });

  if (execution.status !== 'error') {
    return null;
  }

  const errorData = execution.data?.resultData?.error;

  return {
    executionId,
    workflowId: execution.workflowId,
    startedAt: execution.startedAt,
    error: {
      message: errorData?.message,
      description: errorData?.description,
      node: errorData?.node,
      stack: errorData?.stack
    }
  };
}
```

---

## Performance Metrics

### Calculate Execution Duration

```javascript
async function getExecutionDurations(workflowId, limit = 100) {
  const executions = await n8n_executions({
    workflowId,
    limit,
    status: "success"
  });

  return executions.map(e => ({
    executionId: e.id,
    startedAt: e.startedAt,
    duration: new Date(e.stoppedAt) - new Date(e.startedAt)
  }));
}
```

### Execution Statistics

```javascript
async function getWorkflowStats(workflowId, hours = 24) {
  const executions = await n8n_executions({
    workflowId,
    limit: 1000,
    status: "all"
  });

  const cutoff = new Date(Date.now() - hours * 60 * 60 * 1000);
  const recent = executions.filter(e => new Date(e.startedAt) > cutoff);

  const durations = recent
    .filter(e => e.stoppedAt)
    .map(e => new Date(e.stoppedAt) - new Date(e.startedAt));

  return {
    workflowId,
    period: `${hours} hours`,
    total: recent.length,
    success: recent.filter(e => e.status === 'success').length,
    failed: recent.filter(e => e.status === 'error').length,
    running: recent.filter(e => e.status === 'running').length,
    successRate: recent.filter(e => e.status === 'success').length / recent.length,
    avgDuration: durations.reduce((a, b) => a + b, 0) / durations.length,
    minDuration: Math.min(...durations),
    maxDuration: Math.max(...durations)
  };
}
```

---

## Health Monitoring

### API Health Check

```javascript
// Quick health check
const health = await n8n_health_check();

// Detailed diagnostics
const diagnostics = await n8n_health_check({ mode: "diagnostic" });

// Returns:
{
  status: "healthy",
  apiConnected: true,
  version: "1.x.x",
  environment: {
    nodeCount: 500,
    workflowCount: 150,
    activeWorkflows: 42
  }
}
```

### Workflow Health Dashboard

```javascript
async function getHealthDashboard() {
  const workflows = await n8n_list_workflows();

  const health = {
    total: workflows.length,
    active: 0,
    inactive: 0,
    withErrors: [],
    validationIssues: []
  };

  for (const w of workflows) {
    if (w.active) {
      health.active++;
    } else {
      health.inactive++;
    }

    // Check recent executions for errors
    const executions = await n8n_executions({
      workflowId: w.id,
      limit: 10,
      status: "all"
    });

    const recentErrors = executions.filter(e => e.status === 'error').length;
    if (recentErrors > 3) {
      health.withErrors.push({
        id: w.id,
        name: w.name,
        errorCount: recentErrors
      });
    }

    // Validate workflow
    const validation = await n8n_validate_workflow({ id: w.id });
    if (validation.errors?.length > 0) {
      health.validationIssues.push({
        id: w.id,
        name: w.name,
        issues: validation.errors
      });
    }
  }

  return health;
}
```

---

## Alerting Patterns

### Error Threshold Alert

```javascript
async function checkErrorThreshold(workflowId, threshold = 5, hours = 1) {
  const errors = await n8n_executions({
    workflowId,
    limit: 100,
    status: "error"
  });

  const cutoff = new Date(Date.now() - hours * 60 * 60 * 1000);
  const recentErrors = errors.filter(e => new Date(e.startedAt) > cutoff);

  if (recentErrors.length >= threshold) {
    return {
      alert: true,
      workflowId,
      errorCount: recentErrors.length,
      threshold,
      period: `${hours} hour(s)`,
      message: `Workflow has ${recentErrors.length} errors in last ${hours} hour(s)`
    };
  }

  return { alert: false };
}
```

### Workflow Stuck Detection

```javascript
async function detectStuckWorkflows(maxRunningMinutes = 30) {
  const executions = await n8n_executions({
    limit: 100,
    status: "running"
  });

  const cutoff = new Date(Date.now() - maxRunningMinutes * 60 * 1000);

  const stuck = executions.filter(e =>
    new Date(e.startedAt) < cutoff
  );

  return stuck.map(e => ({
    executionId: e.id,
    workflowId: e.workflowId,
    startedAt: e.startedAt,
    runningFor: Math.round((Date.now() - new Date(e.startedAt)) / 60000) + ' minutes'
  }));
}
```

### Inactive Workflow Detection

```javascript
async function detectInactiveWorkflows(days = 7) {
  const workflows = await n8n_list_workflows();

  const inactive = [];
  for (const w of workflows.filter(w => w.active)) {
    const executions = await n8n_executions({
      workflowId: w.id,
      limit: 1
    });

    if (executions.length === 0) {
      inactive.push({ ...w, lastExecution: 'never' });
      continue;
    }

    const lastExec = new Date(executions[0].startedAt);
    const cutoff = new Date(Date.now() - days * 24 * 60 * 60 * 1000);

    if (lastExec < cutoff) {
      inactive.push({
        ...w,
        lastExecution: executions[0].startedAt
      });
    }
  }

  return inactive;
}
```

---

## Reporting

### Daily Summary Report

```javascript
async function dailySummaryReport() {
  const workflows = await n8n_list_workflows();

  const report = {
    date: new Date().toISOString().split('T')[0],
    totalWorkflows: workflows.length,
    activeWorkflows: workflows.filter(w => w.active).length,
    executions: {
      total: 0,
      success: 0,
      error: 0
    },
    topErrors: [],
    slowestWorkflows: []
  };

  // Aggregate execution stats
  const allExecutions = await n8n_executions({ limit: 1000 });

  const today = new Date().toISOString().split('T')[0];
  const todayExecutions = allExecutions.filter(e =>
    e.startedAt.startsWith(today)
  );

  report.executions.total = todayExecutions.length;
  report.executions.success = todayExecutions.filter(e => e.status === 'success').length;
  report.executions.error = todayExecutions.filter(e => e.status === 'error').length;

  // Top errors by workflow
  const errorsByWf = {};
  todayExecutions.filter(e => e.status === 'error').forEach(e => {
    errorsByWf[e.workflowId] = (errorsByWf[e.workflowId] || 0) + 1;
  });

  report.topErrors = Object.entries(errorsByWf)
    .map(([id, count]) => ({ workflowId: id, count }))
    .sort((a, b) => b.count - a.count)
    .slice(0, 5);

  return report;
}
```

### Workflow Performance Report

```javascript
async function workflowPerformanceReport(workflowId) {
  const workflow = await n8n_get_workflow({ id: workflowId });
  const executions = await n8n_executions({
    workflowId,
    limit: 100,
    status: "success"
  });

  const durations = executions
    .filter(e => e.stoppedAt)
    .map(e => new Date(e.stoppedAt) - new Date(e.startedAt));

  // Calculate percentiles
  durations.sort((a, b) => a - b);
  const p50 = durations[Math.floor(durations.length * 0.5)];
  const p90 = durations[Math.floor(durations.length * 0.9)];
  const p99 = durations[Math.floor(durations.length * 0.99)];

  return {
    workflowId,
    workflowName: workflow.name,
    sampleSize: durations.length,
    performance: {
      min: Math.min(...durations),
      max: Math.max(...durations),
      avg: durations.reduce((a, b) => a + b, 0) / durations.length,
      p50,
      p90,
      p99
    }
  };
}
```

---

## Best Practices

### Do
- Monitor error rates continuously
- Set up alerts for error thresholds
- Track execution duration trends
- Validate workflows periodically
- Log execution IDs for debugging

### Don't
- Query all executions at once (use limits)
- Ignore validation warnings
- Skip health checks before deployments
- Assume workflows are running without verification

---

## Summary

1. **List executions** with `n8n_executions` and filter by status
2. **Track errors** by aggregating failed executions
3. **Calculate metrics** like duration, success rate, throughput
4. **Health check** with `n8n_health_check` for API status
5. **Set up alerts** for error thresholds and stuck workflows
6. **Generate reports** for daily summaries and performance analysis
