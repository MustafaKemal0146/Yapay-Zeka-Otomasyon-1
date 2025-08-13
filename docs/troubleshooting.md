# 🚨 Troubleshooting Guide

This comprehensive troubleshooting guide helps you diagnose and resolve common issues with n8n automations.

## 🔍 Quick Diagnosis

### Common Symptoms and Solutions

| Symptom | Likely Cause | Quick Fix |
|---------|--------------|-----------|
| Workflow won't start | Trigger configuration | Check webhook URL/cron syntax |
| 401/403 errors | Authentication issues | Refresh API credentials |
| Timeout errors | Long-running operations | Increase timeout settings |
| Memory errors | Large data processing | Implement data pagination |
| Rate limit errors | Too many API calls | Add delays between requests |

## 🛠️ Authentication Issues

### OAuth Token Problems
```bash
# Check token expiration
curl -H "Authorization: Bearer YOUR_TOKEN" \
  https://api.service.com/me

# If expired, refresh token
curl -X POST https://oauth.service.com/token \
  -d "grant_type=refresh_token" \
  -d "refresh_token=YOUR_REFRESH_TOKEN" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET"
```

### API Key Validation
1. **Verify key format**: Check for extra spaces or characters
2. **Test permissions**: Ensure key has required scopes
3. **Check rate limits**: Verify you haven't exceeded quotas
4. **Validate endpoints**: Confirm API URLs are correct

### Common Authentication Errors

**Error: "Invalid credentials"**
- ✅ Check API key is correctly entered
- ✅ Verify no trailing spaces in credentials
- ✅ Ensure credentials are for correct environment (prod/staging)
- ✅ Check if credentials have expired

**Error: "Insufficient permissions"**
- ✅ Review required API scopes
- ✅ Check user account permissions
- ✅ Verify OAuth consent is granted
- ✅ Ensure proper role assignments

## 🌐 Network and Connectivity

### Webhook Issues
```javascript
// Test webhook connectivity
const testWebhook = async (webhookUrl) => {
  try {
    const response = await fetch(webhookUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ test: true })
    });
    
    if (response.ok) {
      console.log('Webhook accessible');
    } else {
      console.error('Webhook failed:', response.status);
    }
  } catch (error) {
    console.error('Network error:', error.message);
  }
};
```

### Firewall and Proxy Issues
- **Check n8n instance accessibility** from external networks
- **Verify proxy settings** don't block outbound requests
- **Whitelist n8n IP addresses** in external services
- **Test with curl** from the n8n server directly

### SSL/TLS Certificate Problems
```bash
# Test SSL certificate
openssl s_client -connect api.service.com:443 -servername api.service.com

# Check certificate expiry
echo | openssl s_client -connect api.service.com:443 2>/dev/null | \
  openssl x509 -noout -dates
```

## ⚡ Performance Issues

### Slow Execution Times
1. **Identify bottlenecks** using execution logs
2. **Optimize data processing** with efficient algorithms
3. **Reduce API calls** by batching operations
4. **Use pagination** for large datasets
5. **Implement caching** for repeated operations

### Memory Issues
```javascript
// Memory-efficient data processing
const processLargeDataset = (data) => {
  const batchSize = 100;
  const results = [];
  
  for (let i = 0; i < data.length; i += batchSize) {
    const batch = data.slice(i, i + batchSize);
    const batchResult = processBatch(batch);
    results.push(...batchResult);
    
    // Clear intermediate variables
    batch.length = 0;
  }
  
  return results;
};
```

### Database Connection Issues
- **Check connection strings** for accuracy
- **Verify database permissions** for n8n user
- **Monitor connection pool** usage
- **Test connectivity** from n8n server
- **Check firewall rules** for database access

## 🔄 Workflow Execution Problems

### Failed Executions
```javascript
// Enhanced error logging
const debugExecution = (context) => {
  console.log('Execution Debug Info:', {
    workflowId: context.workflow.id,
    executionId: context.execution.id,
    nodeName: context.node.name,
    inputData: context.inputData,
    timestamp: new Date().toISOString(),
    memoryUsage: process.memoryUsage(),
    environment: process.env.NODE_ENV
  });
};
```

### Data Transformation Errors
- **Validate input data structure** before processing
- **Handle null/undefined values** gracefully
- **Check data types** match expected formats
- **Use try/catch blocks** around transformations
- **Log intermediate results** for debugging

### Infinite Loops
```javascript
// Safe loop with circuit breaker
const safeLoop = (data, maxIterations = 1000) => {
  let iterations = 0;
  let current = data;
  
  while (shouldContinue(current) && iterations < maxIterations) {
    current = processItem(current);
    iterations++;
    
    if (iterations >= maxIterations) {
      throw new Error(`Circuit breaker: Max iterations (${maxIterations}) reached`);
    }
  }
  
  return current;
};
```

## 📊 Data Issues

### JSON Parsing Errors
```javascript
// Safe JSON parsing
const safeJsonParse = (jsonString, defaultValue = null) => {
  try {
    return JSON.parse(jsonString);
  } catch (error) {
    console.error('JSON parse error:', error.message);
    console.error('Invalid JSON:', jsonString.substring(0, 100));
    return defaultValue;
  }
};
```

### Date/Time Issues
```javascript
// Robust date handling
const parseDate = (dateInput) => {
  // Handle various date formats
  const formats = [
    'YYYY-MM-DD',
    'MM/DD/YYYY',
    'DD-MM-YYYY',
    'ISO string'
  ];
  
  for (const format of formats) {
    try {
      const date = moment(dateInput, format);
      if (date.isValid()) {
        return date.toISOString();
      }
    } catch (error) {
      continue;
    }
  }
  
  throw new Error(`Unable to parse date: ${dateInput}`);
};
```

### Character Encoding Issues
- **Ensure UTF-8 encoding** for all text data
- **Handle special characters** properly
- **Validate email addresses** before processing
- **Sanitize user input** to prevent injection

## 🔒 Security Issues

### CORS Problems
```javascript
// CORS configuration for webhooks
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
  'Access-Control-Max-Age': '86400'
};
```

### Webhook Security
```javascript
// Webhook signature validation
const validateWebhookSignature = (payload, signature, secret) => {
  const crypto = require('crypto');
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
};
```

## 📱 Platform-Specific Issues

### Google APIs
**Common Issues:**
- **Quota exceeded**: Check daily API limits
- **Invalid scope**: Verify OAuth permissions
- **Deprecated API version**: Update to current version

**Solutions:**
```javascript
// Google API error handling
const handleGoogleApiError = (error) => {
  switch (error.code) {
    case 403:
      if (error.message.includes('quota')) {
        return 'API quota exceeded. Try again later.';
      }
      return 'Insufficient permissions. Check OAuth scopes.';
    
    case 404:
      return 'Resource not found. Check IDs and permissions.';
    
    case 429:
      return 'Rate limit exceeded. Implement exponential backoff.';
    
    default:
      return `Google API error: ${error.message}`;
  }
};
```

### Microsoft Graph
**Common Issues:**
- **Tenant configuration**: Incorrect tenant ID
- **App registration**: Missing permissions
- **Token scope**: Insufficient access rights

### Social Media APIs

**Twitter/X API:**
```javascript
// Twitter API rate limiting
const twitterRateLimit = {
  search: { limit: 300, window: 900 }, // 15 minutes
  posts: { limit: 25, window: 86400 }, // 24 hours
  
  checkRateLimit: function(endpoint) {
    const limits = this[endpoint];
    if (!limits) return true;
    
    // Implementation of rate limit checking
    return this.isWithinLimit(endpoint, limits);
  }
};
```

## 🔧 Development Environment Issues

### Local Testing Problems
```bash
# Test workflow locally
curl -X POST http://localhost:5678/webhook/test \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'

# Check n8n logs
docker logs n8n-container --tail 100 -f

# Verify environment variables
docker exec n8n-container env | grep API_KEY
```

### Version Compatibility
- **Check n8n version** compatibility with node types
- **Update outdated nodes** to current versions
- **Test after n8n upgrades** for breaking changes
- **Maintain compatibility matrix** for integrations

## 📋 Systematic Debugging Approach

### Step-by-Step Debugging
1. **Reproduce the issue** in a controlled environment
2. **Check execution logs** for error messages
3. **Isolate the problem** to specific nodes
4. **Test individual components** separately
5. **Verify credentials and permissions**
6. **Check external service status**
7. **Review recent changes** to workflow or environment

### Debug Information to Collect
```javascript
// Comprehensive debug info
const collectDebugInfo = () => ({
  timestamp: new Date().toISOString(),
  n8nVersion: process.env.N8N_VERSION,
  nodeVersion: process.version,
  environment: process.env.NODE_ENV,
  memoryUsage: process.memoryUsage(),
  uptime: process.uptime(),
  
  workflow: {
    id: $workflow.id,
    name: $workflow.name,
    active: $workflow.active
  },
  
  execution: {
    id: $execution.id,
    mode: $execution.mode,
    startedAt: $execution.startedAt,
    retryCount: $execution.retryCount
  },
  
  node: {
    name: $node.name,
    type: $node.type,
    parameters: $node.parameters
  },
  
  error: {
    message: $error?.message,
    stack: $error?.stack,
    code: $error?.code
  }
});
```

## 🆘 Getting Help

### Community Resources
- **n8n Community Forum**: https://community.n8n.io/
- **Discord Server**: Real-time help and discussions
- **GitHub Issues**: Report bugs and feature requests
- **Documentation**: https://docs.n8n.io/

### Creating Effective Bug Reports
```markdown
## Bug Report Template

**Environment:**
- n8n version: [version]
- Node.js version: [version]
- Operating system: [OS and version]
- Installation method: [Docker/npm/etc.]

**Steps to Reproduce:**
1. Step one
2. Step two
3. Step three

**Expected Behavior:**
What you expected to happen

**Actual Behavior:**
What actually happened

**Error Messages:**
```
[Copy exact error messages here]
```

**Additional Context:**
- Workflow JSON (if relevant)
- Screenshots
- Logs
```

### Escalation Paths
1. **Community forum** - General questions and discussions
2. **GitHub issues** - Bug reports and feature requests
3. **Professional support** - For enterprise customers
4. **Emergency contacts** - For critical production issues

---

## 🎯 Prevention Strategies

### Proactive Monitoring
- **Set up health checks** for critical workflows
- **Monitor execution success rates**
- **Track performance metrics**
- **Alert on error patterns**

### Regular Maintenance
- **Update credentials** before expiration
- **Review and test workflows** monthly
- **Monitor API usage** against quotas
- **Keep documentation** up to date

Remember: Most issues can be prevented with proper monitoring, testing, and maintenance procedures.