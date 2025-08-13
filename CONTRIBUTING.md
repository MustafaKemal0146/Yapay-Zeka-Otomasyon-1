# Contributing to N8N Automation Collection

🎉 Thank you for your interest in contributing to the N8N Automation Collection! This guide will help you get started.

## 🌟 Ways to Contribute

### 1. 🐛 Bug Reports
- Use GitHub Issues to report bugs
- Include workflow JSON and error messages
- Provide steps to reproduce the issue
- Add environment details (n8n version, OS, etc.)

### 2. 💡 Feature Requests
- Suggest new automation ideas
- Describe the business use case
- Explain expected behavior
- Tag with `enhancement` label

### 3. 🔧 Code Contributions
- Fork the repository
- Create a feature branch
- Follow our coding standards
- Submit a pull request

### 4. 📝 Documentation
- Improve existing documentation
- Add translations (Turkish/English)
- Create tutorials and examples
- Fix typos and formatting

## 🛠️ Development Guidelines

### Automation Standards

Each automation must include:

1. **workflow.json** - Production-ready n8n workflow
2. **README.md** - Bilingual documentation (TR/EN)
3. **.env.example** - Environment variables template
4. **test-scenarios.md** - Testing instructions
5. **troubleshooting.md** - Common issues and solutions
6. **frontend.html** - UI components (when applicable)

### Code Quality Requirements

✅ **Must Have:**
- Comprehensive error handling
- Input validation
- Rate limiting respect
- Security best practices
- Performance optimization
- Detailed logging
- Environment variable usage

❌ **Avoid:**
- Hardcoded credentials
- Infinite loops without breaks
- Unhandled errors
- Performance bottlenecks
- Security vulnerabilities

### Documentation Standards

#### README.md Structure:
```markdown
# Automation Name

## 🇹🇷 Türkçe Açıklama
[Turkish description]

## 🇬🇧 English Description
[English description]

## ⚙️ Configuration
[Setup instructions]

## 🚀 Usage
[How to use]

## 📊 Features
[Key features]

## 🔧 Troubleshooting
[Common issues]
```

## 📋 Pull Request Process

### Before Submitting

1. **Test Your Automation**
   - Import workflow.json to n8n
   - Test with sample data
   - Verify error handling
   - Check performance

2. **Update Documentation**
   - Write bilingual README
   - Create test scenarios
   - Add troubleshooting guide
   - Update main README if needed

3. **Follow Naming Conventions**
   - Folders: `kebab-case`
   - Files: `kebab-case.md`
   - Variables: `UPPER_SNAKE_CASE`

### Submission Checklist

- [ ] Workflow tested and working
- [ ] All required files included
- [ ] Documentation complete (TR/EN)
- [ ] No hardcoded secrets
- [ ] Error handling implemented
- [ ] Performance optimized
- [ ] Security reviewed

## 📁 Project Structure

```
automation-name/
├── README.md              # Bilingual documentation
├── workflow.json          # N8N workflow file
├── .env.example          # Environment variables
├── test-scenarios.md     # Testing instructions
├── troubleshooting.md    # Common issues
├── frontend.html         # UI (if needed)
└── assets/              # Screenshots, diagrams
    ├── workflow-diagram.png
    └── setup-screenshot.png
```

## 🏷️ Category Guidelines

### 🌐 Social Media & Content
- Content creation and publishing
- Analytics and monitoring
- Engagement automation
- Cross-platform integration

### 🛒 E-commerce & Sales
- Price monitoring
- Inventory management
- Customer analytics
- Sales automation

### ⚡ Productivity & Workflow
- Task management
- Team collaboration
- Document automation
- Time tracking

### 📈 Monitoring & Analytics
- System monitoring
- Performance tracking
- Alert management
- Data analysis

### 🔔 Notifications & Alerts
- Multi-channel notifications
- Alert routing
- Escalation management
- Custom triggers

### 🏠 Smart Home & IoT
- Device control
- Automation scenarios
- Energy management
- Security systems

### 💰 Finance & Crypto
- Portfolio tracking
- Trading automation
- Financial analytics
- Investment monitoring

### 📢 Marketing & CRM
- Lead management
- Campaign tracking
- Customer analytics
- Marketing automation

### 🎓 Education & Learning
- Course management
- Student tracking
- Learning analytics
- Educational tools

## 🌍 Translation Guidelines

### Turkish (Türkçe)
- Use formal tone (`siz` form)
- Technical terms in English with Turkish explanation
- Clear and concise explanations
- Follow Turkish grammar rules

### English
- Use American English spelling
- Professional but friendly tone
- Technical accuracy
- Clear step-by-step instructions

## 🔒 Security Guidelines

### API Keys and Credentials
- Never commit real credentials
- Use environment variables
- Provide .env.example template
- Document required permissions

### Data Privacy
- Minimize data collection
- Secure data transmission
- Clear data retention policies
- GDPR compliance considerations

### Webhook Security
- Validate webhook signatures
- Implement rate limiting
- Use HTTPS endpoints
- Sanitize input data

## 🧪 Testing Guidelines

### Manual Testing
1. Import workflow to clean n8n instance
2. Configure with test credentials
3. Execute with sample data
4. Verify expected outputs
5. Test error scenarios

### Documentation Testing
1. Follow setup instructions exactly
2. Verify all links work
3. Test code examples
4. Check screenshot accuracy

## ❓ Getting Help

### Community Support
- **Discord**: Join our community channel
- **GitHub Discussions**: Ask questions and share ideas
- **GitHub Issues**: Report bugs and request features

### Documentation
- **Installation Guide**: Setup instructions
- **API Keys Guide**: Credential configuration
- **Best Practices**: Optimization tips
- **Troubleshooting**: Common solutions

## 🏆 Recognition

Contributors will be:
- Listed in README acknowledgments
- Tagged in release notes
- Invited to contributor Discord channel
- Featured in community showcases

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for helping make this the best n8n automation collection! 🚀