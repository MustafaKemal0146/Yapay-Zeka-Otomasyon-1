# 🚀 Installation Guide

This guide will help you set up and configure the N8N Automation Collection in your environment.

## 📋 Prerequisites

### System Requirements
- **N8N Version**: 1.0.0 or higher
- **Node.js**: 18.0.0 or higher
- **RAM**: Minimum 2GB (4GB recommended)
- **Storage**: At least 1GB free space
- **Network**: Internet connection for API integrations

### Required Knowledge
- Basic understanding of n8n workflows
- API key management experience
- Environment variable configuration
- JSON file handling

## 🛠️ Installation Methods

### Method 1: Direct Import (Recommended)

1. **Clone or Download Repository**
   ```bash
   git clone https://github.com/MustafaKemal0146/n8n-automation-collection.git
   cd n8n-automation-collection
   ```

2. **Select Your Automation**
   Browse the `automations/` folder and choose the workflow you need:
   ```
   automations/
   ├── social-media/linkedin-post-scheduler/
   ├── e-commerce/price-monitor/
   ├── productivity/meeting-scheduler/
   └── ...
   ```

3. **Import to N8N**
   - Open your n8n instance
   - Navigate to "Workflows"
   - Click "Import from File" or "Import from URL"
   - Select the `workflow.json` file from your chosen automation
   - Click "Import"

### Method 2: Bulk Import

For importing multiple workflows:

1. **Use N8N CLI** (if available)
   ```bash
   n8n import:workflow --file="./automations/*/workflow.json"
   ```

2. **Manual Bulk Import**
   - Copy all desired `workflow.json` files to a single folder
   - Import each one individually through the n8n interface

## ⚙️ Configuration Setup

### 1. Environment Variables

**Copy the template:**
```bash
cp .env.example .env
```

**Edit the configuration:**
```bash
nano .env  # or use your preferred editor
```

**Fill in your API keys and credentials:**
```env
# Example configuration
OPENAI_API_KEY=sk-your-openai-key-here
SLACK_BOT_TOKEN=xoxb-your-slack-token
GOOGLE_CLIENT_ID=your-google-client-id
```

### 2. N8N Environment Setup

**Option A: Docker Environment**
```bash
# Add to your docker-compose.yml
environment:
  - OPENAI_API_KEY=${OPENAI_API_KEY}
  - SLACK_BOT_TOKEN=${SLACK_BOT_TOKEN}
  # ... other variables
```

**Option B: Local N8N Installation**
```bash
# Set environment variables before starting n8n
export OPENAI_API_KEY="your-key-here"
export SLACK_BOT_TOKEN="your-token-here"
n8n start
```

**Option C: N8N Cloud**
- Go to Settings → Environment Variables
- Add each variable individually
- Save and restart your n8n instance

### 3. Credential Configuration

For each automation, you'll need to configure credentials in n8n:

1. **Go to Credentials** in your n8n interface
2. **Create New Credential** for each required service
3. **Use the API keys** from your `.env` file
4. **Test the connection** to ensure it works
5. **Save the credential** with a meaningful name

## 🔧 Service-Specific Setup

### Social Media APIs

**LinkedIn:**
1. Create a LinkedIn App at https://developers.linkedin.com/
2. Get Client ID and Secret
3. Complete OAuth flow for access token
4. Add to credentials in n8n

**Twitter/X:**
1. Apply for Twitter Developer account
2. Create a new App
3. Generate API keys and tokens
4. Configure in n8n Twitter credentials

**Instagram:**
1. Create Facebook App
2. Add Instagram Basic Display product
3. Get Client ID and Secret
4. Complete OAuth for access token

### E-commerce APIs

**Shopify:**
1. Create Private App in Shopify Admin
2. Generate Admin API access token
3. Configure store URL and token in n8n

**WooCommerce:**
1. Generate API keys in WooCommerce settings
2. Note your store URL
3. Add Consumer Key and Secret to n8n

### Productivity APIs

**Google Workspace:**
1. Create project in Google Cloud Console
2. Enable required APIs (Gmail, Calendar, Drive, etc.)
3. Create OAuth 2.0 credentials
4. Complete authorization flow

**Microsoft 365:**
1. Register app in Azure AD
2. Configure API permissions
3. Generate client secret
4. Complete OAuth flow

## 🧪 Testing Your Setup

### 1. Test Individual Workflows

For each automation you import:

1. **Open the workflow** in n8n
2. **Configure all nodes** with your credentials
3. **Use the test feature** on each node
4. **Execute the workflow** with sample data
5. **Check the output** and logs for errors

### 2. Validation Checklist

- [ ] All credentials configured and tested
- [ ] Environment variables loaded correctly
- [ ] API connections working
- [ ] Webhooks accessible (if applicable)
- [ ] Error handling tested
- [ ] Rate limits respected

### 3. Common Test Scenarios

**Social Media Automation:**
```bash
# Test with a simple post
{
  "content": "Test post from n8n automation",
  "platform": "twitter"
}
```

**E-commerce Automation:**
```bash
# Test with sample product
{
  "product_id": "test-123",
  "price": 29.99,
  "currency": "USD"
}
```

## 🚨 Troubleshooting

### Common Issues

**1. Authentication Errors**
- Verify API keys are correct
- Check if credentials have required permissions
- Ensure OAuth tokens haven't expired

**2. Rate Limiting**
- Check API rate limits for your plan
- Implement delays between requests
- Use webhook triggers instead of polling

**3. Webhook Issues**
- Ensure webhook URLs are accessible
- Check firewall and proxy settings
- Verify webhook signatures if required

**4. Environment Variables Not Loading**
- Restart n8n after adding variables
- Check variable names match exactly
- Verify no extra spaces or characters

### Getting Help

1. **Check the automation's README** for specific setup instructions
2. **Review troubleshooting.md** in the automation folder
3. **Check n8n execution logs** for detailed error messages
4. **Visit our documentation** for additional guidance
5. **Ask the community** on Discord or GitHub Discussions

## 🔐 Security Best Practices

### API Key Management
- Never commit real API keys to version control
- Use environment variables for all secrets
- Rotate API keys regularly
- Limit API key permissions to minimum required

### Webhook Security
- Use HTTPS endpoints only
- Validate webhook signatures
- Implement rate limiting
- Sanitize all input data

### Access Control
- Use separate credentials for different environments
- Implement proper user permissions
- Monitor access logs
- Use temporary credentials when possible

## 📊 Monitoring & Maintenance

### Health Checks
- Monitor workflow execution success rates
- Set up alerts for failed executions
- Check API quota usage regularly
- Monitor system resource usage

### Updates
- Keep n8n updated to latest version
- Update workflow dependencies
- Review API deprecation notices
- Test workflows after updates

## 🎯 Next Steps

After successful installation:

1. **Explore the automations** in each category
2. **Customize workflows** for your specific needs
3. **Set up monitoring** and alerts
4. **Document your configurations** for team members
5. **Consider scaling** to additional use cases

---

🎉 **Congratulations!** You're now ready to leverage the power of automated workflows. Start with simple automations and gradually build more complex solutions as you become comfortable with the system.