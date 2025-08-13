# Test Scenarios for LinkedIn Post Scheduler

## 🧪 Testing Overview

This document provides comprehensive test scenarios to validate the LinkedIn Post Scheduler automation. Test each scenario to ensure the workflow operates correctly in various conditions.

## 🔍 Pre-Test Setup

### Environment Preparation
1. ✅ Import workflow to n8n test environment
2. ✅ Configure all required credentials
3. ✅ Set up test LinkedIn profile (use personal account)
4. ✅ Configure OpenAI API with sufficient credits
5. ✅ Set up Slack webhook for notifications
6. ✅ Enable workflow execution logging

### Test Data Preparation
```json
{
  "test_webhook_url": "https://your-n8n-instance.com/webhook/linkedin-scheduler",
  "test_linkedin_profile": "test-profile-id",
  "test_openai_key": "sk-test-key-xxx",
  "test_slack_webhook": "https://hooks.slack.com/test-webhook"
}
```

## 📋 Test Scenarios

### Scenario 1: Basic Content Generation

**Test Case 1.1: Simple Topic Input**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "artificial intelligence trends",
    "tone": "professional"
  }'
```

**Expected Results:**
- ✅ AI generates relevant content about AI trends
- ✅ Professional tone is maintained
- ✅ Content is 150-300 words
- ✅ Post includes engaging hook
- ✅ Ends with call-to-action
- ✅ Posted immediately to LinkedIn
- ✅ Success notification sent to Slack

**Test Case 1.2: Complex Topic with Emojis**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "sustainable business practices in 2024",
    "tone": "thought-leadership",
    "include_hashtags": true
  }'
```

**Expected Results:**
- ✅ Content focuses on sustainability and business
- ✅ Thought-leadership tone is evident
- ✅ 3-5 relevant hashtags included
- ✅ Content is industry-appropriate

### Scenario 2: Hashtag Generation

**Test Case 2.1: Hashtag Inclusion**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "remote work productivity",
    "include_hashtags": true
  }'
```

**Expected Results:**
- ✅ Content includes 3-5 hashtags
- ✅ Hashtags are relevant to remote work
- ✅ Mix of popular and niche hashtags
- ✅ No duplicate hashtags

**Test Case 2.2: No Hashtags**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "leadership skills",
    "include_hashtags": false
  }'
```

**Expected Results:**
- ✅ No hashtags in final content
- ✅ Content flows naturally without hashtags
- ✅ Professional formatting maintained

### Scenario 3: Scheduling Tests

**Test Case 3.1: Immediate Posting**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "innovation in technology",
    "tone": "casual"
  }'
```

**Expected Results:**
- ✅ Post published immediately
- ✅ No scheduling delay
- ✅ Success notification sent promptly

**Test Case 3.2: Future Scheduling**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "quarterly business review",
    "schedule_time": "2024-12-31T15:00:00Z"
  }'
```

**Expected Results:**
- ✅ Workflow waits until scheduled time
- ✅ Content generated immediately but posting delayed
- ✅ Post published at exact scheduled time
- ✅ Time zone handled correctly

**Test Case 3.3: Past Timestamp**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "data analytics insights",
    "schedule_time": "2023-01-01T10:00:00Z"
  }'
```

**Expected Results:**
- ✅ Post published immediately (past time treated as immediate)
- ✅ Warning logged about past timestamp
- ✅ No scheduling delay

### Scenario 4: Error Handling

**Test Case 4.1: Missing Required Fields**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "tone": "professional"
  }'
```

**Expected Results:**
- ❌ Workflow stops at validation
- ✅ Error response returned
- ✅ Error notification sent to Slack
- ✅ No LinkedIn post attempted

**Test Case 4.2: Invalid OpenAI API Key**
```bash
# Temporarily use invalid API key in credentials
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "blockchain technology"
  }'
```

**Expected Results:**
- ❌ OpenAI API call fails
- ✅ Error caught and handled gracefully
- ✅ Detailed error message in logs
- ✅ Error notification sent

**Test Case 4.3: LinkedIn API Rate Limit**
```bash
# Send multiple rapid requests to trigger rate limiting
for i in {1..10}; do
  curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
    -H "Content-Type: application/json" \
    -d "{\"topic\": \"test post $i\"}" &
done
```

**Expected Results:**
- ✅ First few requests succeed
- ✅ Rate limit errors handled gracefully
- ✅ Retry logic activates
- ✅ Some posts delayed but eventually published

### Scenario 5: Content Quality

**Test Case 5.1: Different Tone Styles**
```bash
# Test multiple tones
tones=("professional" "casual" "thought-leadership" "inspirational" "educational")
for tone in "${tones[@]}"; do
  curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
    -H "Content-Type: application/json" \
    -d "{\"topic\": \"digital transformation\", \"tone\": \"$tone\"}"
  sleep 10
done
```

**Expected Results:**
- ✅ Each tone produces distinctly different content
- ✅ Professional tone is formal and structured
- ✅ Casual tone is conversational
- ✅ Thought-leadership shows expertise
- ✅ Inspirational is motivational
- ✅ Educational is informative

**Test Case 5.2: Content Length Validation**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "machine learning applications in healthcare industry transformation and digital innovation strategies"
  }'
```

**Expected Results:**
- ✅ Content stays within 150-300 word limit
- ✅ Complex topic handled appropriately
- ✅ Content is coherent and focused

### Scenario 6: Integration Tests

**Test Case 6.1: Image Attachment**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "company milestone achievement",
    "image_url": "https://example.com/celebration-image.jpg"
  }'
```

**Expected Results:**
- ✅ Image URL properly processed
- ✅ LinkedIn post includes image (if LinkedIn node supports)
- ✅ Fallback to text-only if image fails

**Test Case 6.2: Slack Notification Testing**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "team collaboration tools",
    "slack_webhook_url": "https://hooks.slack.com/your-custom-webhook"
  }'
```

**Expected Results:**
- ✅ Custom Slack webhook used instead of default
- ✅ Success notification sent to specified channel
- ✅ Notification includes content preview

### Scenario 7: Performance Tests

**Test Case 7.1: Load Testing**
```bash
# Test with multiple concurrent requests
ab -n 20 -c 5 -p post_data.json -T application/json \
  https://your-n8n-instance.com/webhook/linkedin-scheduler
```

**Expected Results:**
- ✅ All requests processed successfully
- ✅ Response times under 30 seconds
- ✅ No memory leaks or performance degradation
- ✅ Rate limiting properly enforced

**Test Case 7.2: Large Content Generation**
```bash
curl -X POST https://your-n8n-instance.com/webhook/linkedin-scheduler \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "comprehensive analysis of emerging technologies including artificial intelligence machine learning blockchain quantum computing and their impact on various industries such as healthcare finance education and manufacturing with detailed exploration of implementation challenges opportunities and future prospects"
  }'
```

**Expected Results:**
- ✅ Content appropriately condensed
- ✅ Key points maintained despite long topic
- ✅ Processing completes within reasonable time

## 📊 Test Results Template

### Test Execution Log
```
Test Date: [DATE]
Tester: [NAME]
Environment: [TEST/STAGING/PRODUCTION]
N8N Version: [VERSION]

Scenario 1: Basic Content Generation
├── Test Case 1.1: ✅ PASS
├── Test Case 1.2: ✅ PASS

Scenario 2: Hashtag Generation  
├── Test Case 2.1: ✅ PASS
├── Test Case 2.2: ✅ PASS

[Continue for all scenarios...]

Issues Found:
- [Issue 1]: Description and severity
- [Issue 2]: Description and severity

Performance Metrics:
- Average Response Time: [X] seconds
- Success Rate: [X]%
- Error Rate: [X]%
```

## 🐛 Common Issues & Solutions

### Issue 1: OpenAI Timeout
**Symptoms:** Request timeout after 30 seconds
**Solution:** Increase timeout in HTTP request node

### Issue 2: LinkedIn Authentication
**Symptoms:** 401 Unauthorized error
**Solution:** Refresh LinkedIn access token

### Issue 3: Content Too Long
**Symptoms:** LinkedIn rejects post due to length
**Solution:** Adjust OpenAI max_tokens parameter

### Issue 4: Rate Limiting
**Symptoms:** 429 Too Many Requests
**Solution:** Implement exponential backoff

## ✅ Test Completion Checklist

- [ ] All basic functionality tests pass
- [ ] Error handling scenarios tested
- [ ] Performance benchmarks met
- [ ] Security validations complete
- [ ] Integration tests successful
- [ ] Documentation updated
- [ ] Stakeholder sign-off received

## 🔄 Continuous Testing

### Automated Testing Schedule
- **Daily**: Basic functionality smoke tests
- **Weekly**: Full regression test suite
- **Monthly**: Performance and load testing
- **Quarterly**: Security and compliance testing

### Monitoring Alerts
- Set up alerts for test failures
- Monitor API rate limit usage
- Track content generation quality
- Monitor posting success rates