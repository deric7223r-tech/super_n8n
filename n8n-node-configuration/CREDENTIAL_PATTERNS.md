# Credential Configuration Patterns

**Purpose**: Guide for configuring authentication and credentials across n8n node types.

---

## Credential Architecture

```
Node Configuration
  └─ credentials (object)
       └─ credentialType (string) → points to stored credential
            └─ Stored Credential (encrypted)
                 └─ type-specific fields (API key, OAuth tokens, etc.)
```

**Key Principle**: Never hardcode secrets in node parameters — always use the credentials system.

---

## Credential Types Overview

### 1. API Key Authentication

The simplest credential type. A single key sent as header, query param, or body.

```javascript
// Node configuration with API Key credential
{
  authentication: "predefinedCredentialType",
  nodeCredentialType: "myApiApi",
  // The credential itself stores: { apiKey: "sk-xxx..." }
}

// HTTP Request node with generic API Key
{
  authentication: "genericCredentialType",
  genericAuthType: "httpHeaderAuth",
  // Credential stores: { name: "X-API-Key", value: "your-key" }
}
```

**Common services**: OpenAI, Anthropic, SendGrid, Airtable, Notion

### 2. OAuth2 Authentication

Two-step flow: user authorizes, n8n stores refresh + access tokens.

```javascript
// Node configuration with OAuth2
{
  authentication: "oAuth2Api",
  // Credential stores:
  // {
  //   clientId: "xxx",
  //   clientSecret: "xxx",
  //   accessToken: "auto-managed",
  //   refreshToken: "auto-managed",
  //   authUrl: "https://provider.com/oauth/authorize",
  //   tokenUrl: "https://provider.com/oauth/token",
  //   scope: "read write"
  // }
}
```

**Common services**: Google (Gmail, Sheets, Drive), Slack, GitHub, Microsoft (Outlook, Teams)

**Setup steps**:
1. Create OAuth app on provider's developer portal
2. Set callback URL to `https://your-n8n.com/rest/oauth2-credential/callback`
3. Enter clientId + clientSecret in n8n credential
4. Click "Connect" to authorize
5. Tokens are auto-managed (refresh on expiry)

### 3. Basic Authentication (Username + Password)

```javascript
// HTTP Request with Basic Auth
{
  authentication: "genericCredentialType",
  genericAuthType: "httpBasicAuth",
  // Credential stores: { user: "username", password: "password" }
  // Sent as: Authorization: Basic base64(user:password)
}
```

**Common services**: Jenkins, Jira (older), SMTP, basic REST APIs

### 4. Header Authentication

Custom header name + value. Flexible for non-standard auth.

```javascript
// HTTP Request with custom header
{
  authentication: "genericCredentialType",
  genericAuthType: "httpHeaderAuth",
  // Credential stores: { name: "X-Custom-Token", value: "token-value" }
}
```

### 5. Query Parameter Authentication

API key sent as URL query parameter.

```javascript
// HTTP Request with query param auth
{
  authentication: "genericCredentialType",
  genericAuthType: "httpQueryAuth",
  // Credential stores: { name: "api_key", value: "key-value" }
  // Results in: ?api_key=key-value
}
```

### 6. Digest Authentication

Challenge-response authentication.

```javascript
{
  authentication: "genericCredentialType",
  genericAuthType: "httpDigestAuth",
  // Credential stores: { user: "username", password: "password" }
}
```

### 7. Bearer Token

Token sent as `Authorization: Bearer <token>`.

```javascript
// Using predefined credential type
{
  authentication: "predefinedCredentialType",
  nodeCredentialType: "serviceBearerApi"
}

// Using generic HTTP Request with custom header
{
  authentication: "genericCredentialType",
  genericAuthType: "httpHeaderAuth",
  // name: "Authorization", value: "Bearer your-token-here"
}
```

---

## Node-Specific Credential Patterns

### HTTP Request Node

The most flexible — supports all authentication types:

```javascript
// Method 1: Predefined credential (recommended for known services)
{
  authentication: "predefinedCredentialType",
  nodeCredentialType: "slackApi"
}

// Method 2: Generic credential (for custom APIs)
{
  authentication: "genericCredentialType",
  genericAuthType: "httpHeaderAuth" // or httpBasicAuth, httpQueryAuth, etc.
}

// Method 3: No authentication
{
  authentication: "none"
}
```

**Selection guide**:
- Use predefined credential if the service is listed in n8n
- Use generic credential for custom/unlisted APIs
- Predefined credentials often handle token refresh automatically

### Database Nodes (Postgres, MySQL, MongoDB)

```javascript
// Postgres credential fields
{
  host: "db.example.com",
  port: 5432,
  database: "mydb",
  user: "readonly_user",
  password: "***",
  ssl: "allow" // disable, allow, require, verify-ca, verify-full
}

// MySQL credential fields
{
  host: "mysql.example.com",
  port: 3306,
  database: "mydb",
  user: "app_user",
  password: "***"
}

// MongoDB credential fields
{
  connectionString: "mongodb+srv://user:pass@cluster.mongodb.net/mydb"
  // OR individual fields:
  // host, port, database, user, password
}
```

### Service Nodes (Slack, Gmail, etc.)

Each service node has a specific credential type with fixed fields:

```javascript
// Slack: OAuth2 or Bot Token
// OAuth2: clientId, clientSecret (auto-manages tokens)
// Bot Token: accessToken (manual)

// Google (Gmail, Sheets, Drive): OAuth2 or Service Account
// OAuth2: clientId, clientSecret, redirectUri
// Service Account: email, privateKey, delegatedEmail

// Notion: API Key (Internal Integration Token)
// { apiKey: "secret_xxx" }
```

---

## Credential Selection Decision Tree

```
Is the service listed as a predefined credential in n8n?
├─ Yes → Use predefinedCredentialType
│   └─ Does it support OAuth2?
│       ├─ Yes → Prefer OAuth2 (auto-refresh, user-friendly)
│       └─ No → Use API Key / Token type
└─ No → Use genericCredentialType
    └─ How does the API authenticate?
        ├─ API key in header → httpHeaderAuth
        ├─ API key in query string → httpQueryAuth
        ├─ Username + password → httpBasicAuth
        ├─ Bearer token → httpHeaderAuth (name: "Authorization", value: "Bearer xxx")
        └─ OAuth2 → oAuth2Api (manual setup)
```

---

## Common Credential Issues

### 1. OAuth2 Token Expiry

**Problem**: Workflow fails with 401 after token expires.

**Solution**: n8n auto-refreshes OAuth2 tokens. If it fails:
- Re-authorize the credential (click "Connect" again)
- Check that the refresh token hasn't been revoked
- Verify the OAuth app is still active on the provider

### 2. Wrong Credential Type Selected

**Problem**: Node shows "Authentication type not supported" or credential fields don't match.

**Solution**:
- Check node documentation for supported credential types
- Use `get_node` MCP tool to see available credential types:
  ```
  get_node({ nodeType: "n8n-nodes-base.slack", mode: "info" })
  ```

### 3. Credential Not Found in Test Mode

**Problem**: Credential works in production but not in test execution.

**Known issue** (#338): Some credential types have test-mode limitations.

**Workaround**: Test with a manual trigger in the actual workflow instead of node-level testing.

### 4. SSL/TLS Certificate Issues

**Problem**: Database connections fail with SSL errors.

**Solution**:
```javascript
// Postgres: Set SSL mode
{ ssl: "require" }

// For self-signed certs, you may need:
{ ssl: "allow" } // or configure CA certificate
```

### 5. Multiple Credentials for Same Service

**Scenario**: Different workflows need different accounts (e.g., dev vs prod Slack).

**Solution**: Create multiple credentials with descriptive names:
- "Slack - Production Bot"
- "Slack - Dev/Test Bot"
- Select the appropriate one per workflow

---

## Security Best Practices

### 1. Principle of Least Privilege
- Create API keys with minimal permissions needed
- Use read-only database users for read workflows
- Limit OAuth2 scopes to what's required

### 2. Credential Naming
- Use descriptive names: "Postgres - Production ReadOnly"
- Include environment: "Stripe API - Sandbox"
- Include scope: "Google Sheets - Project X"

### 3. Credential Rotation
- Rotate API keys periodically
- Re-authorize OAuth2 credentials after scope changes
- Monitor for credential-related failures

### 4. Never Hardcode Secrets
```javascript
// ❌ Wrong: Secret in node parameter
{
  url: "https://api.example.com/data",
  headers: { "Authorization": "Bearer sk-hardcoded-secret" }
}

// ✅ Correct: Use credential system
{
  url: "https://api.example.com/data",
  authentication: "genericCredentialType",
  genericAuthType: "httpHeaderAuth"
  // Secret stored in credential, not in workflow JSON
}
```

### 5. Environment-Specific Credentials
- Use separate credentials for dev/staging/prod
- Never share production credentials with test workflows
- Consider using n8n environment variables for base URLs

---

## Summary

1. **Always use the credential system** — never hardcode secrets
2. **Prefer predefined credential types** — they handle token refresh and validation
3. **Use OAuth2 when available** — more secure and user-friendly than static API keys
4. **Name credentials descriptively** — include service, environment, and scope
5. **Apply least privilege** — minimal permissions, read-only where possible
6. **Monitor credential health** — watch for 401/403 errors indicating credential issues

**Related Files**:
- [OPERATION_PATTERNS.md](OPERATION_PATTERNS.md) — Node configurations that use credentials
- [DEPENDENCIES.md](DEPENDENCIES.md) — How authentication type affects visible properties
- [ERROR_HANDLING_CONFIG.md](ERROR_HANDLING_CONFIG.md) — Handling auth failures
