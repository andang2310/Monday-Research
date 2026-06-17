# 🚀 Deployment Guide - Version 13 (Bidirectional Bot)

## 📦 What's New in V13

✅ **Bidirectional Telegram Bot** - One bot for both Monday reports AND interactive Q&A
✅ **Session Memory** - Stores research findings so bot can answer follow-up questions  
✅ **Smart Message Detection** - Automatically detects if message is a question or report request
✅ **Two Workflows** - Report generation + Q&A on stored findings

## 🔄 How It Works

### Monday Report (Automatic)
```
GitHub Actions (Monday 8:00 AM) 
→ POST to /invocations with is_monday=true
→ Agent generates & sends report to Telegram
→ Research findings saved for follow-up Q&A
```

### Interactive Q&A (Anytime)
```
User sends question to Telegram (future: webhooks)
→ POST to /invocations with is_question=true or message contains "?"
→ Agent retrieves stored research findings
→ Generates contextual answer based on question
→ Sends answer back via Telegram
```

## 📋 Deployment Steps

### Option A: Update Existing Runtime (Recommended)

1. **Go to GreenNode Console** → Custom Agents
2. **Select "Psychology Research Bot" runtime**
3. **Click "Edit Runtime" or "Update Image"**
4. **Change image URL to:**
   ```
   vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:v13
   ```
5. **Save & Deploy** (wait ~2-3 minutes)

### Option B: Create New Runtime via CLI

If you have agentbase-deploy CLI available:
```bash
# Update existing runtime
/agentbase-deploy update-runtime \
  --image vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:v13 \
  --runtime-id <your-runtime-id>

# Or create new runtime
/agentbase-deploy create-runtime \
  --image vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:v13 \
  --name "Psychology Research Bot V13"
```

## 🧪 Testing

### Test 1: Monday Report
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "Research psychology trends for HR and talent development", "is_monday": true}' \
  https://<your-endpoint>/invocations
```

Expected response:
- `"type": "report"`
- Full psychology research report with summaries, applications, citations

### Test 2: Q&A Question
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "What are the applications for HR?"}' \
  https://<your-endpoint>/invocations
```

Expected response:
- `"type": "qa"`
- Contextual answer based on stored research findings

## 🔍 Q&A Keywords

The bot intelligently detects question types:

| Keyword | Response |
|---------|----------|
| "summary", "tóm tắt", "gì" | Returns research summaries |
| "apply", "ứng dụng" | Returns HR/Talent Dev applications |
| "cite", "citation", "trích dẫn" | Returns APA-formatted citations |
| Any other question | Returns overview + suggestion to ask specific questions |

## 📅 Testing Monday Automation

To test Monday at any time:

1. **Option A - GitHub Actions Manual Trigger:**
   - Go to GitHub repo
   - Actions tab
   - "Psychology Research Report" workflow
   - "Run workflow" button
   - Check Telegram for report

2. **Option B - Direct API Call:**
   ```bash
   curl -X POST \
     -H "Content-Type: application/json" \
     -d '{"message": "Research psychology trends for HR and talent development", "is_monday": true}' \
     https://<your-endpoint>/invocations
   ```

## ⚙️ Configuration

All credentials already configured:
- ✅ TELEGRAM_BOT_TOKEN
- ✅ TELEGRAM_USER_ID  
- ✅ GREENNODE credentials in .env

## 🐛 Troubleshooting

### Q: Agent returns "No research findings available yet"
**A:** This is normal! The bot needs to receive a Monday report first before it has findings to answer questions about. Run the Monday report, then ask questions.

### Q: Telegram messages not being received?
**A:** Currently the bot sends to Telegram but doesn't receive messages from Telegram (requires webhook setup). See Future Setup section.

### Q: Runtime won't start with new image?
**A:** Check:
1. Image exists: `docker pull vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:v13`
2. Container Registry credentials still valid
3. Runtime logs via GreenNode console

## 🔮 Future Enhancements

### Telegram Webhook (Phase 2)
Enable bot to RECEIVE messages from Telegram:
1. Register webhook with Telegram API
2. Add webhook endpoint to agent
3. Route incoming Telegram messages to Q&A workflow

### Real LLM Integration
Currently using placeholder data. To enable real Claude responses:
1. Fix GreenNode MaaS API configuration
2. Update `search_research()`, `generate_summaries()`, etc. to use real LLM

### Persistent Database
Replace `/tmp/research_findings.json` with:
- Redis for session storage
- PostgreSQL for long-term research archive
- Vector DB for semantic search

## 📞 Support

- GreenNode Console: https://console.agentbase.vngcloud.vn
- Runtime endpoint: https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn
- GitHub repo: https://github.com/andang2310/Monday-Research

---

**Version:** 13  
**Updated:** 2026-06-13  
**Status:** Ready for deployment
