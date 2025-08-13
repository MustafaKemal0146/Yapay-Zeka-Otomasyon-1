# 🔑 API Keys Setup Guide

This comprehensive guide will help you obtain and configure API keys for all the services used in our automation collection.

## 📚 Table of Contents

- [Social Media APIs](#-social-media-apis)
- [E-commerce APIs](#-e-commerce-apis)
- [Productivity APIs](#-productivity-apis)
- [Monitoring APIs](#-monitoring-apis)
- [Finance & Crypto APIs](#-finance--crypto-apis)
- [AI & ML APIs](#-ai--ml-apis)
- [Notification APIs](#-notification-apis)
- [General Tips](#-general-tips)

## 🌐 Social Media APIs

### LinkedIn API

**Steps to get API access:**

1. **Create LinkedIn App**
   - Go to [LinkedIn Developers](https://developers.linkedin.com/)
   - Click "Create App"
   - Fill in app details (name, description, logo)
   - Select your LinkedIn page as the app owner

2. **Configure App Settings**
   - Add product: "Sign In with LinkedIn using OpenID Connect"
   - Add product: "Share on LinkedIn" (if needed)
   - In "Auth" tab, add redirect URLs for your app

3. **Get Credentials**
   ```
   Client ID: Found in "Auth" tab
   Client Secret: Found in "Auth" tab
   ```

4. **Generate Access Token**
   - Use OAuth 2.0 flow or LinkedIn's token generator
   - Scope required: `r_liteprofile`, `r_emailaddress`, `w_member_social`

**Required Environment Variables:**
```env
LINKEDIN_CLIENT_ID=your_linkedin_client_id
LINKEDIN_CLIENT_SECRET=your_linkedin_client_secret
LINKEDIN_ACCESS_TOKEN=your_linkedin_access_token
```

### Twitter/X API

**Steps to get API access:**

1. **Apply for Developer Account**
   - Go to [Twitter Developer Platform](https://developer.twitter.com/)
   - Apply for a developer account
   - Wait for approval (can take 1-7 days)

2. **Create a Project and App**
   - Create a new project
   - Add an app to the project
   - Choose "Development" environment

3. **Get API Keys**
   ```
   API Key: Found in "Keys and Tokens" tab
   API Secret: Found in "Keys and Tokens" tab
   Bearer Token: Generated in "Keys and Tokens" tab
   Access Token: Generated in "Keys and Tokens" tab
   Access Token Secret: Generated in "Keys and Tokens" tab
   ```

4. **Set Permissions**
   - Set app permissions to "Read and Write" for posting
   - Add callback URLs if using OAuth

**Required Environment Variables:**
```env
TWITTER_API_KEY=your_twitter_api_key
TWITTER_API_SECRET=your_twitter_api_secret
TWITTER_ACCESS_TOKEN=your_twitter_access_token
TWITTER_ACCESS_TOKEN_SECRET=your_twitter_access_token_secret
TWITTER_BEARER_TOKEN=your_twitter_bearer_token
```

### Instagram Basic Display API

**Steps to get API access:**

1. **Create Facebook App**
   - Go to [Facebook Developers](https://developers.facebook.com/)
   - Create a new app
   - Choose "Consumer" app type

2. **Add Instagram Basic Display**
   - In app dashboard, click "Add Product"
   - Find "Instagram Basic Display" and click "Set Up"

3. **Create Instagram App**
   - In Basic Display settings, click "Create New App"
   - Add your Instagram account as a test user

4. **Get Credentials**
   ```
   Instagram App ID: Found in Basic Display settings
   Instagram App Secret: Found in Basic Display settings
   ```

5. **Generate Access Token**
   - Use the User Token Generator
   - Or implement OAuth flow in your app

**Required Environment Variables:**
```env
INSTAGRAM_CLIENT_ID=your_instagram_client_id
INSTAGRAM_CLIENT_SECRET=your_instagram_client_secret
INSTAGRAM_ACCESS_TOKEN=your_instagram_access_token
```

### YouTube Data API

**Steps to get API access:**

1. **Create Google Cloud Project**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one

2. **Enable YouTube Data API**
   - Go to "APIs & Services" → "Library"
   - Search for "YouTube Data API v3"
   - Click "Enable"

3. **Create API Key**
   - Go to "APIs & Services" → "Credentials"
   - Click "Create Credentials" → "API Key"
   - Optionally restrict the key to YouTube Data API

**Required Environment Variables:**
```env
YOUTUBE_API_KEY=your_youtube_api_key
```

## 🛒 E-commerce APIs

### Shopify API

**Steps to get API access:**

1. **Create Private App** (for your own store)
   - Go to Shopify Admin → Apps → "Manage private apps"
   - Click "Create private app"
   - Fill in app details

2. **Configure API Permissions**
   - Enable "Admin API"
   - Set required permissions for each resource
   - Common permissions: Products (read/write), Orders (read), Inventory (read/write)

3. **Get Credentials**
   ```
   API Key: Generated after creating app
   Password: Generated after creating app (use as access token)
   Store URL: your-store.myshopify.com
   ```

**For Partner/Public Apps:**
1. Create partner account at [Shopify Partners](https://partners.shopify.com/)
2. Create app in partner dashboard
3. Implement OAuth flow for access tokens

**Required Environment Variables:**
```env
SHOPIFY_STORE_URL=your-store.myshopify.com
SHOPIFY_ACCESS_TOKEN=your_shopify_access_token
```

### WooCommerce API

**Steps to get API access:**

1. **Generate API Keys**
   - Go to WooCommerce → Settings → Advanced → REST API
   - Click "Add Key"
   - Fill in description and user
   - Set permissions to "Read/Write"

2. **Get Credentials**
   ```
   Consumer Key: Generated key
   Consumer Secret: Generated secret
   Store URL: Your WordPress site URL
   ```

**Required Environment Variables:**
```env
WOOCOMMERCE_URL=https://yourstore.com
WOOCOMMERCE_CONSUMER_KEY=your_woocommerce_consumer_key
WOOCOMMERCE_CONSUMER_SECRET=your_woocommerce_consumer_secret
```

## ⚡ Productivity APIs

### Google Workspace APIs

**Steps to get API access:**

1. **Create Google Cloud Project**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create new project

2. **Enable Required APIs**
   - Gmail API
   - Google Calendar API
   - Google Drive API
   - Google Sheets API
   - Google Docs API

3. **Create OAuth 2.0 Credentials**
   - Go to "APIs & Services" → "Credentials"
   - Click "Create Credentials" → "OAuth 2.0 Client ID"
   - Choose application type
   - Add authorized redirect URIs

4. **Get Credentials**
   ```
   Client ID: From OAuth 2.0 credentials
   Client Secret: From OAuth 2.0 credentials
   ```

5. **Generate Refresh Token**
   - Implement OAuth flow to get authorization code
   - Exchange code for access token and refresh token

**Required Environment Variables:**
```env
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REFRESH_TOKEN=your_google_refresh_token
```

### Microsoft 365 APIs

**Steps to get API access:**

1. **Register App in Azure AD**
   - Go to [Azure Portal](https://portal.azure.com/)
   - Navigate to "Azure Active Directory" → "App registrations"
   - Click "New registration"

2. **Configure App**
   - Set redirect URIs
   - Add API permissions for Microsoft Graph
   - Grant admin consent for permissions

3. **Create Client Secret**
   - Go to "Certificates & secrets"
   - Click "New client secret"
   - Copy the secret value immediately

4. **Get Credentials**
   ```
   Application (client) ID: From app overview
   Directory (tenant) ID: From app overview
   Client Secret: Generated secret value
   ```

**Required Environment Variables:**
```env
MICROSOFT_CLIENT_ID=your_microsoft_client_id
MICROSOFT_CLIENT_SECRET=your_microsoft_client_secret
MICROSOFT_TENANT_ID=your_microsoft_tenant_id
```

### Slack API

**Steps to get API access:**

1. **Create Slack App**
   - Go to [Slack API](https://api.slack.com/apps)
   - Click "Create New App"
   - Choose "From scratch"
   - Select workspace for development

2. **Configure OAuth & Permissions**
   - Add bot token scopes (e.g., `chat:write`, `channels:read`)
   - Add user token scopes if needed
   - Install app to workspace

3. **Get Bot Token**
   - Go to "OAuth & Permissions"
   - Copy "Bot User OAuth Token"

**Required Environment Variables:**
```env
SLACK_BOT_TOKEN=xoxb-your-slack-bot-token
SLACK_SIGNING_SECRET=your_slack_signing_secret
```

## 📈 Monitoring APIs

### Google Analytics 4

**Steps to get API access:**

1. **Enable Google Analytics Reporting API**
   - In Google Cloud Console
   - Enable "Google Analytics Reporting API"

2. **Create Service Account**
   - Go to "APIs & Services" → "Credentials"
   - Create service account
   - Download JSON key file

3. **Add Service Account to GA4**
   - In Google Analytics
   - Go to Admin → Property → Property User Management
   - Add service account email with "Viewer" role

**Required Environment Variables:**
```env
GA_PROPERTY_ID=your_ga_property_id
GA_CLIENT_EMAIL=your_service_account_email
GA_PRIVATE_KEY=your_service_account_private_key
```

## 💰 Finance & Crypto APIs

### Coinbase API

**Steps to get API access:**

1. **Create Coinbase Account**
   - Sign up at [Coinbase](https://coinbase.com/)
   - Complete verification

2. **Generate API Key**
   - Go to Settings → API
   - Create new API key
   - Set permissions based on needs
   - Store secret key securely

**Required Environment Variables:**
```env
COINBASE_API_KEY=your_coinbase_api_key
COINBASE_API_SECRET=your_coinbase_api_secret
```

### Alpha Vantage (Stock Data)

**Steps to get API access:**

1. **Get Free API Key**
   - Go to [Alpha Vantage](https://www.alphavantage.co/)
   - Click "Get your free API key today"
   - Fill out form and verify email

**Required Environment Variables:**
```env
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_key
```

## 🤖 AI & ML APIs

### OpenAI API

**Steps to get API access:**

1. **Create OpenAI Account**
   - Sign up at [OpenAI](https://openai.com/)
   - Verify your account

2. **Generate API Key**
   - Go to [API Keys](https://platform.openai.com/api-keys)
   - Click "Create new secret key"
   - Copy and store securely

3. **Add Billing** (if needed)
   - Add payment method for usage beyond free tier

**Required Environment Variables:**
```env
OPENAI_API_KEY=your_openai_api_key
OPENAI_ORGANIZATION=your_openai_org_id
```

## 📧 Notification APIs

### SendGrid (Email)

**Steps to get API access:**

1. **Create SendGrid Account**
   - Sign up at [SendGrid](https://sendgrid.com/)
   - Complete verification

2. **Create API Key**
   - Go to Settings → API Keys
   - Create new API key
   - Set permissions (Full Access or restricted)

**Required Environment Variables:**
```env
SENDGRID_API_KEY=your_sendgrid_api_key
```

### Twilio (SMS)

**Steps to get API access:**

1. **Create Twilio Account**
   - Sign up at [Twilio](https://twilio.com/)
   - Verify your phone number

2. **Get Credentials**
   - Find Account SID and Auth Token in Console
   - Purchase phone number for SMS

**Required Environment Variables:**
```env
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number
```

## 💡 General Tips

### Security Best Practices

1. **Never Share API Keys**
   - Don't commit keys to version control
   - Use environment variables
   - Rotate keys regularly

2. **Limit Permissions**
   - Use minimum required permissions
   - Create separate keys for different environments
   - Monitor API usage

3. **Test in Development**
   - Use sandbox/test environments when available
   - Test with small data sets first
   - Monitor rate limits

### Rate Limiting

Most APIs have rate limits. Common strategies:

- **Implement delays** between requests
- **Use batch operations** when available
- **Cache responses** when appropriate
- **Monitor quota usage**

### Error Handling

- **Check API status** before using
- **Handle authentication errors** gracefully
- **Implement retry logic** for temporary failures
- **Log errors** for debugging

### Monitoring

- **Track API usage** against quotas
- **Monitor response times**
- **Set up alerts** for failures
- **Regular health checks**

---

🔐 **Remember**: Keep your API keys secure and never share them publicly. When in doubt, regenerate your keys and update your applications.