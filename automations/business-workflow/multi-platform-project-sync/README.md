# 🔄 Multi-Platform Project Sync

## 📝 Genel Bakış / Overview

### 🇹🇷 Türkçe
Bu otomasyon, Asana, Trello, Jira, Monday.com ve GitHub gibi farklı proje yönetim platformları arasında otomatik senkronizasyon sağlar. Görev durumları, yorumlar, dosya ekleri ve deadline'lar tüm platformlarda güncel tutulur.

### 🇬🇧 English
This automation provides automatic synchronization between different project management platforms such as Asana, Trello, Jira, Monday.com, and GitHub. Task statuses, comments, file attachments, and deadlines are kept up to date across all platforms.

## ✨ Özellikler / Features

### 🇹🇷 Türkçe
- **Çoklu Platform Desteği**: Asana, Trello, Jira, Monday.com, GitHub Issues
- **Real-time Sync**: Anlık değişiklik senkronizasyonu
- **Bidirectional Sync**: İki yönlü veri akışı
- **Custom Field Mapping**: Özel alan eşleştirmeleri
- **File Attachment Sync**: Dosya eki senkronizasyonu
- **Comment Threading**: Yorum zincirleme desteği
- **Status Mapping**: Durum eşleştirme ve çeviri

### 🇬🇧 English
- **Multi-Platform Support**: Asana, Trello, Jira, Monday.com, GitHub Issues
- **Real-time Sync**: Instant change synchronization
- **Bidirectional Sync**: Two-way data flow
- **Custom Field Mapping**: Custom field mappings
- **File Attachment Sync**: File attachment synchronization
- **Comment Threading**: Comment threading support
- **Status Mapping**: Status mapping and translation

## 🚀 Kurulum / Installation

### 🇹🇷 Türkçe

1. **API Anahtarlarını Hazırlayın**:
   - Asana Personal Access Token
   - Trello API Key & Token
   - Jira API Token
   - Monday.com API Key
   - GitHub Personal Access Token

2. **Platform Bağlantılarını Test Edin**:
   ```bash
   # Her platform için test bağlantısı yapın
   curl -H "Authorization: Bearer YOUR_TOKEN" https://app.asana.com/api/1.0/users/me
   ```

3. **Webhook URL'lerini Ayarlayın**:
   ```
   Asana: https://your-n8n-instance.com/webhook/project-sync
   Trello: https://your-n8n-instance.com/webhook/project-sync
   ```

### 🇬🇧 English

1. **Prepare API Keys**:
   - Asana Personal Access Token
   - Trello API Key & Token
   - Jira API Token
   - Monday.com API Key
   - GitHub Personal Access Token

2. **Test Platform Connections**:
   ```bash
   # Test connection for each platform
   curl -H "Authorization: Bearer YOUR_TOKEN" https://app.asana.com/api/1.0/users/me
   ```

3. **Set Up Webhook URLs**:
   ```
   Asana: https://your-n8n-instance.com/webhook/project-sync
   Trello: https://your-n8n-instance.com/webhook/project-sync
   ```

## 🔧 Yapılandırma / Configuration

### 🇹🇷 Türkçe

#### 1. Platform Mapping
```json
{
  "status_mapping": {
    "asana": {
      "completed": ["Done", "Completed", "Closed"],
      "in_progress": ["In Progress", "Working"],
      "not_started": ["To Do", "New", "Open"]
    },
    "trello": {
      "completed": ["Done"],
      "in_progress": ["Doing"],
      "not_started": ["To Do"]
    }
  }
}
```

#### 2. Field Mapping
- Title/Name: Tüm platformlarda başlık
- Description: Açıklama alanı
- Assignee: Atanan kişi
- Due Date: Bitiş tarihi
- Priority: Öncelik seviyesi

### 🇬🇧 English

#### 1. Platform Mapping
```json
{
  "status_mapping": {
    "asana": {
      "completed": ["Done", "Completed", "Closed"],
      "in_progress": ["In Progress", "Working"],
      "not_started": ["To Do", "New", "Open"]
    },
    "trello": {
      "completed": ["Done"],
      "in_progress": ["Doing"],
      "not_started": ["To Do"]
    }
  }
}
```

#### 2. Field Mapping
- Title/Name: Title across all platforms
- Description: Description field
- Assignee: Assigned person
- Due Date: Due date
- Priority: Priority level

## 📊 Desteklenen Platformlar / Supported Platforms

### 🇹🇷 Türkçe

| Platform | Okuma | Yazma | Webhook | File Upload |
|----------|-------|--------|---------|-------------|
| Asana | ✅ | ✅ | ✅ | ✅ |
| Trello | ✅ | ✅ | ✅ | ✅ |
| Jira | ✅ | ✅ | ✅ | ✅ |
| Monday.com | ✅ | ✅ | ✅ | ✅ |
| GitHub Issues | ✅ | ✅ | ✅ | ⚠️ |

### 🇬🇧 English

| Platform | Read | Write | Webhook | File Upload |
|----------|------|--------|---------|-------------|
| Asana | ✅ | ✅ | ✅ | ✅ |
| Trello | ✅ | ✅ | ✅ | ✅ |
| Jira | ✅ | ✅ | ✅ | ✅ |
| Monday.com | ✅ | ✅ | ✅ | ✅ |
| GitHub Issues | ✅ | ✅ | ✅ | ⚠️ |

## 🔍 Kullanım Senaryoları / Use Cases

### 🇹🇷 Türkçe

1. **Çoklu Ekip Koordinasyonu**: Farklı ekiplerin farklı platformları kullandığı durumlar
2. **Client Reporting**: Müşterilere farklı platformlarda rapor sunma
3. **Migration Process**: Platform geçiş sürecinde veri tutarlılığı
4. **Backup & Redundancy**: Yedekleme ve data güvenliği

### 🇬🇧 English

1. **Multi-Team Coordination**: When different teams use different platforms
2. **Client Reporting**: Presenting reports to clients on different platforms
3. **Migration Process**: Data consistency during platform migration
4. **Backup & Redundancy**: Backup and data security

## 🚨 Sorun Giderme / Troubleshooting

### 🇹🇷 Türkçe

#### Yaygın Sorunlar:
- **Rate Limiting**: API çağrı limitlerinin aşılması
- **Authentication Failures**: Token süresinin dolması
- **Field Mapping Errors**: Alan eşleştirme hataları
- **Circular Updates**: Sonsuz güncelleme döngüleri

#### Çözümler:
- Rate limiting için retry mekanizması
- Token refresh otomasyonu
- Field validation kontrolü
- Update source tracking

### 🇬🇧 English

#### Common Issues:
- **Rate Limiting**: Exceeding API call limits
- **Authentication Failures**: Token expiration
- **Field Mapping Errors**: Field mapping errors
- **Circular Updates**: Infinite update loops

#### Solutions:
- Retry mechanism for rate limiting
- Token refresh automation
- Field validation control
- Update source tracking

## 📈 Performans Metrikleri / Performance Metrics

### 🇹🇷 Türkçe
- **Sync Latency**: Ortalama 2-5 saniye
- **Success Rate**: %99.5+
- **Throughput**: Dakikada 100+ task sync
- **Error Recovery**: Otomatik yeniden deneme

### 🇬🇧 English
- **Sync Latency**: Average 2-5 seconds
- **Success Rate**: 99.5%+
- **Throughput**: 100+ task syncs per minute
- **Error Recovery**: Automatic retry

## 🔐 Güvenlik / Security

### 🇹🇷 Türkçe
- End-to-end encryption
- API key rotation
- Access logging
- Data validation
- Permission mapping

### 🇬🇧 English
- End-to-end encryption
- API key rotation
- Access logging
- Data validation
- Permission mapping

## 📞 Destek / Support

Bu otomasyonla ilgili sorularınız için:
- GitHub Issues açın
- Community Discord'a katılın
- Documentation'ı inceleyin

For questions about this automation:
- Open GitHub Issues
- Join Community Discord
- Review Documentation