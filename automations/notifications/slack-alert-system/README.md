# Multi-Channel Smart Alert System

## 🇹🇷 Türkçe Açıklama

Akıllı çok kanallı uyarı sistemi, kritik olayları otomatik olarak tespit eder ve en uygun kanal üzerinden ilgili kişilere bildirim gönderir. Öncelik seviyelerine göre eskalasyon yönetimi yapar.

### 🎯 Özellikler
- ✅ Çoklu kanal desteği (Slack, Discord, SMS, Email)
- ✅ Akıllı önceliklendirme
- ✅ Otomatik eskalasyon
- ✅ Takım bazlı yönlendirme
- ✅ Şablon yönetimi

---

## 🇬🇧 English Description

Smart multi-channel alert system that automatically detects critical events and sends notifications to relevant people through the most appropriate channel. Manages escalation based on priority levels.

### 🎯 Features
- ✅ Multi-channel support (Slack, Discord, SMS, Email)
- ✅ Smart prioritization
- ✅ Automatic escalation
- ✅ Team-based routing
- ✅ Template management

## ⚙️ Configuration

### Required APIs
```env
SLACK_WEBHOOK_URL=your_slack_webhook
DISCORD_WEBHOOK_URL=your_discord_webhook
TWILIO_ACCOUNT_SID=your_twilio_sid
SENDGRID_API_KEY=your_sendgrid_key
```

### Alert Routing Rules
```json
{
  "routing_rules": {
    "critical": {
      "channels": ["sms", "slack", "email"],
      "escalation_time": 300,
      "recipients": ["on_call_engineer", "team_lead", "manager"]
    },
    "warning": {
      "channels": ["slack", "email"],
      "escalation_time": 1800,
      "recipients": ["team_lead", "responsible_engineer"]
    },
    "info": {
      "channels": ["slack"],
      "escalation_time": null,
      "recipients": ["team_channel"]
    }
  }
}
```

## 🚀 Usage

Send alert via webhook:
```json
{
  "title": "Database Connection Failed",
  "message": "Unable to connect to production database",
  "severity": "critical",
  "service": "user-authentication",
  "tags": ["database", "production", "auth"],
  "metadata": {
    "server": "db-prod-01",
    "error_code": "CONNECTION_TIMEOUT",
    "timestamp": "2024-01-15T14:30:00Z"
  }
}
```

## 📊 Smart Features

### Intelligent Routing
- **Team expertise matching**: Routes alerts to relevant specialists
- **Time-based routing**: Considers working hours and time zones
- **Severity escalation**: Automatic priority-based routing
- **Channel preferences**: User-specific notification preferences

### De-duplication
- **Similar alert grouping**: Prevents notification spam
- **Time-based batching**: Groups related events
- **Acknowledgment tracking**: Prevents duplicate responses
- **Resolution tracking**: Monitors alert lifecycle

---

## 🔗 Related Automations
- [Emergency Broadcaster](../emergency-broadcaster/)
- [Team Notification Coordinator](../team-coordinator/)
- [Status Page Updater](../status-page-updater/)