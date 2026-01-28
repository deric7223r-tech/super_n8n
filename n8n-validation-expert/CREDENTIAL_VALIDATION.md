# Credential Validation

**Purpose**: Diagnose and fix credential-related validation errors, authentication issues, and credential type mismatches.

---

## Common Credential Errors

### 1. Missing Credential

**Error**: `Credentials not found` or `No credential with that ID`

**Causes**:
- Credential was deleted but workflow still references it
- Credential ID changed (reimported workflow)
- Credential not shared with the workflow owner

**Fix**:
```
1. Open the node configuration
2. Click on the credential dropdown
3. Select an existing credential or create a new one
4. Re-save the node
```

**In API/MCP**:
```javascript
// Check if credential reference exists
{
  credentials: {
    slackApi: {
      id: "invalid-id",  // This ID doesn't exist
      name: "Slack"
    }
  }
}

// Fix: Use a valid credential ID or remove to create new
```

---

### 2. Wrong Credential Type

**Error**: `Credential type 'X' not supported by this node`

**Causes**:
- Node expects `slackOAuth2Api` but has `slackApi`
- Upgraded node version requires different credential type
- Copy-pasted configuration from different node type

**Fix**:
```
1. Check node documentation for supported credential types
2. Use get_node to see supported credentials:
   get_node({ nodeType: "n8n-nodes-base.slack", mode: "info" })
3. Create the correct credential type
4. Update the node to use the new credential
```

---

### 3. Invalid Credential Fields

**Error**: `Invalid credential: missing required field 'X'`

**Causes**:
- Incomplete credential setup (e.g., OAuth2 not authorized)
- Required field left empty
- Credential schema changed in n8n update

**Common missing fields by type**:

| Credential Type | Required Fields |
|-----------------|-----------------|
| API Key | `apiKey` |
| OAuth2 | `clientId`, `clientSecret`, (tokens after auth) |
| Basic Auth | `user`, `password` |
| Header Auth | `name`, `value` |
| Database | `host`, `database`, `user`, `password` |

---

### 4. Expired/Revoked Tokens (OAuth2)

**Error**: `401 Unauthorized` or `Token expired`

**Note**: This is a runtime error, not a validation error, but often confused with credential issues.

**Causes**:
- OAuth2 access token expired and refresh failed
- User revoked app access on the provider
- OAuth app credentials changed on provider side

**Fix**:
```
1. Open the credential in n8n
2. Click "Connect" to re-authorize
3. Complete the OAuth flow again
4. Tokens will be refreshed automatically
```

---

### 5. Credential Test Mode Limitation

**Known Issue** (#338): Some credentials cannot be tested in certain execution modes.

**Symptoms**:
- Credential works in production but fails in test/manual execution
- "Credential could not be tested" warning

**Workaround**:
```
1. Create a simple test workflow
2. Use Manual Trigger → Node with credential
3. Execute the workflow (not node-level test)
4. Check if the credential works in actual execution
```

---

## Validation by Credential Type

### API Key Credentials

```javascript
// Validation checks:
// 1. apiKey field exists and is non-empty
// 2. apiKey format matches expected pattern (if known)

// Example: OpenAI API Key
{
  apiKey: "sk-..."  // Must start with "sk-"
}

// Common issues:
// - Including "Bearer " prefix in the key
// - Trailing whitespace
// - Using test key in production
```

### OAuth2 Credentials

```javascript
// Validation checks:
// 1. clientId and clientSecret exist
// 2. accessToken exists (after authorization)
// 3. refreshToken exists (for auto-refresh)

// States:
// - "Not connected" — needs authorization
// - "Connected" — has valid tokens
// - "Expired" — needs re-authorization

// Common issues:
// - Callback URL mismatch
// - Wrong scopes requested
// - App not approved on provider
```

### Database Credentials

```javascript
// Validation checks:
// 1. Host is valid hostname/IP
// 2. Port is valid number
// 3. Database name exists
// 4. User/password provided

// Cannot validate at config time:
// - Whether credentials actually work (requires connection)
// - SSL certificate validity
// - Network accessibility

// Common issues:
// - Firewall blocking connection
// - SSL mode mismatch
// - User doesn't have required permissions
```

---

## Debugging Credential Issues

### Step 1: Verify Credential Exists

```
1. Go to Settings → Credentials in n8n
2. Search for the credential by name
3. Verify it exists and is the right type
```

### Step 2: Check Credential Sharing

```
1. Open the credential
2. Check "Sharing" tab
3. Ensure the workflow owner has access
```

### Step 3: Test the Credential

```
1. Open the credential
2. Click "Test" button (if available)
3. Check for error messages
4. For OAuth2: Re-authorize if status shows "Not connected"
```

### Step 4: Check Node Configuration

```
1. Open the node in the workflow
2. Verify the credential dropdown shows the correct credential
3. Check "Authentication" type matches the credential type
```

---

## Credential-Related Validation Messages

| Message | Meaning | Fix |
|---------|---------|-----|
| `Credentials not found` | ID doesn't match any credential | Re-select credential |
| `Credential type mismatch` | Node expects different auth type | Change auth type or credential |
| `Authentication required` | Node needs credentials but none set | Add credentials |
| `Could not test credential` | Test endpoint unavailable | Use workflow execution to test |
| `Token expired` | OAuth2 needs refresh | Re-authorize the credential |
| `Invalid API key` | Key format wrong or revoked | Check key, regenerate if needed |

---

## Best Practices

1. **Name credentials descriptively**: "Slack - Production Bot" not "Slack"
2. **Use separate credentials** for dev/staging/production
3. **Test credentials** after creation before using in workflows
4. **Re-authorize OAuth2** after scope changes
5. **Monitor for 401 errors** — often indicates credential issues
6. **Don't hardcode secrets** — always use the credential system

---

## Summary

1. **Missing credential** — re-select or create new credential in node
2. **Wrong type** — check node docs for supported credential types
3. **OAuth2 expired** — re-authorize via credential settings
4. **Test mode issues** — test via workflow execution, not node-level test
5. **Validation can't catch** actual connection/auth failures — those are runtime errors
