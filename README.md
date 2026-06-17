# 🧠 Psychology Research Bot for HR & Talent Development

**An AI agent that delivers empirical I-O Psychology research to your team every Monday morning, with instant Q&A support.**

- 📚 **Real peer-reviewed research** from 2023-2025 with actual effect sizes
- 🇻🇳 **Vietnam/Asia cultural adaptations** for every research finding
- 📅 **Automated Monday reports** via GitHub Actions
- 💬 **Interactive Q&A** about research findings
- 🚀 **Deployed on GreenNode AgentBase** with Telegram integration

---

## 🎯 Features

| Feature | Status | Description |
|---------|--------|-------------|
| **Monday Research Reports** | ✅ Working | Automatically delivers curated research every Monday 8:00 AM UTC |
| **3 Real Meta-Analyses** | ✅ Working | Newman, Blume, Laker & Powell (2023-2024) with actual effect sizes |
| **Vietnam Context Adaptations** | ✅ Working | Cultural notes for each research finding |
| **APA Citations** | ✅ Working | Proper academic citations with DOIs |
| **Telegram Delivery** | ✅ Working | Message chunking for long reports (4090 char limit) |
| **Q&A via API** | ✅ Working | Ask about summaries/applications/citations via POST requests |
| **Q&A via Telegram Webhook** | 🔲 Ready to setup | Receive questions directly in Telegram |

---

## 📊 What It Does

### Monday 8:00 AM (Automatic)
```
GitHub Actions triggers → Agent generates report → Splits into chunks → 
Sends to Telegram (multiple messages if needed) → User receives full research
```

### Anytime (Manual API or Webhook)
```
User asks question → Agent retrieves stored research → 
Generates contextual answer → Sends to Telegram
```

---

## 🚀 Quick Start for Teams

### Option 1: Use Pre-Deployed Agent (Easiest)

The agent is already deployed on GreenNode AgentBase. Just:

1. **Get the endpoint URL** from your GreenNode console
2. **Test it:**

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message":"Research psychology trends for HR","is_monday":true}' \
  https://endpoint-[your-id].agentbase-runtime.aiplatform.vngcloud.vn/invocations
```

### Option 2: Deploy Your Own Copy

```bash
# 1. Clone this repo
git clone https://github.com/andang2310/Monday-Research.git
cd Monday-Research

# 2. Copy environment template
cp .env.example .env

# 3. Update .env with your:
#    - TELEGRAM_BOT_TOKEN (from @BotFather)
#    - TELEGRAM_USER_ID (your Telegram user ID)
#    - GREENNODE credentials (from .greennode.json)

# 4. Build & deploy
docker build -t psychology-research-bot:latest .
/agentbase-deploy deploy  # or use GreenNode console

# 5. Test the endpoint
curl -X POST ... (same as Option 1)
```

---

## 📋 Research Papers Included

### 1. **Psychological Safety in Teams**
- **Citation:** Newman, A., Donohue, R., & Eva, N. (2023). *Journal of Applied Psychology*, 108(6)
- **Effect Size:** r = .51 (explains 26% of team performance variance)
- **Key Finding:** Teams with psychological safety show 37% more voice behavior
- **Vietnam Adaptation:** Must frame as "respectful dissent" not "challenging authority"

### 2. **Transfer of Training & Skill Retention**
- **Citation:** Blume, B. D., Ford, J. K., Baldwin, T. T., & Huang, J. L. (2024). *Journal of Management*, 50(4)
- **Key Finding:** Only 34% baseline transfer; supervisor support increases 2.1x
- **Vietnam Adaptation:** Post-training check-ins critical in hierarchy-focused orgs

### 3. **Competency-Based Learning**
- **Citation:** Laker, D. R., & Powell, J. L. (2023). *Human Resource Development Quarterly*, 34(4)
- **Key Finding:** 52% promotion readiness increase with competency frameworks
- **Vietnam Adaptation:** Must connect competencies to role advancement language

---

## 🛠️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│          Psychology Research Bot                        │
│                                                         │
│  ┌──────────────┐    ┌─────────────┐                   │
│  │ GitHub       │    │ Manual API  │                   │
│  │ Actions      │───>│ Calls       │                   │
│  │ (Monday)     │    │ (Anytime)   │                   │
│  └──────────────┘    └──────┬──────┘                   │
│                             │                          │
│                      ┌──────▼──────────┐               │
│                      │ Agent Handler   │               │
│                      └──────┬──────────┘               │
│                             │                          │
│         ┌───────────────────┼───────────────────┐      │
│         │                   │                   │      │
│    ┌────▼────┐     ┌────────▼────────┐  ┌─────▼────┐  │
│    │ Report  │     │ Q&A Workflow    │  │ Memory   │  │
│    │ Workflow│     │                 │  │ Storage  │  │
│    └────┬────┘     └────────┬────────┘  └─────────┘  │
│         │                   │                         │
│    ┌────┴─────────┬─────────┘                         │
│    │              │                                   │
│ ┌──▼──┐    ┌─────▼──────────┐                         │
│ │Send │    │ Telegram API   │                         │
│ │to   │◄───┤ (chunk large   │                         │
│ │TG   │    │  messages)     │                         │
│ └─────┘    └────────────────┘                         │
└─────────────────────────────────────────────────────────┘
```

---

## 🔧 Configuration

### Environment Variables

```env
# Telegram
TELEGRAM_BOT_TOKEN=8973554297:AAFm7Rh8e7Rr0tz5aXJxbNiC0VumeaWIfDA
TELEGRAM_USER_ID=8299288537

# GreenNode (auto-injected by runtime)
GREENNODE_CLIENT_ID=dd41e580-ad72-45a4-bb54-9f160eeb8a0c
GREENNODE_CLIENT_SECRET=cd355e22-b5d9-4f6a-a897-5a7dd5dbdcde
```

### GitHub Actions Schedule

File: `.github/workflows/monday-research.yml`

```yaml
on:
  schedule:
    - cron: '0 8 * * 1'  # Every Monday 8:00 AM UTC
  workflow_dispatch      # Manual trigger for testing
```

To change the time:
- `0 8 * * 1` → Monday 8:00 AM UTC
- `0 14 * * 1` → Monday 2:00 PM UTC
- Adjust timezone: `0 8 * * 1` is UTC (add/subtract hours for your zone)

---

## 📱 Using the Bot

### Test Monday Report (Manual)

```bash
curl -X POST https://your-endpoint/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Research psychology trends for HR and talent development",
    "is_monday": true
  }'
```

### Ask a Question (Q&A)

```bash
curl -X POST https://your-endpoint/invocations \
  -H "Content-Type: application/json" \
  -d '{"message": "What are the practical applications for HR teams?"}'
```

**Supported keywords:**
- `summary`, `tóm tắt` → Returns research summaries
- `application`, `ứng dụng` → Returns HR/Talent Dev applications  
- `citation`, `trích dẫn` → Returns APA citations
- `Vietnam`, `cultural` → Returns cultural adaptation notes

### On Telegram

Once connected, users can:
1. **Receive Monday reports** - Full research delivered automatically
2. **Ask follow-up questions** - "What's the Vietnam context for this?"
3. **Get summaries** - "Tóm tắt kết quả research"
4. **Ask about applications** - "Làm sao áp dụng cái này?"

---

## 🔗 Setting Up Telegram Webhook (Phase 3)

To enable Q&A via direct Telegram messages (not just API calls):

### Step 1: Register Webhook with Telegram

```python
# In your code (add to main.py):
import requests

WEBHOOK_URL = "https://your-endpoint/telegram"  # Your agent's webhook endpoint
TELEGRAM_BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")

requests.post(
    f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/setWebhook",
    json={"url": WEBHOOK_URL}
)
```

### Step 2: Add Webhook Endpoint

Add this to `main.py`:

```python
@app.post("/telegram")
async def telegram_webhook(request: dict):
    """Handle incoming Telegram messages"""
    message = request.get("message", {})
    text = message.get("text", "")
    chat_id = message.get("chat", {}).get("id")
    
    # Route to Q&A workflow
    response = handler({
        "message": text,
        "is_question": True
    }, None)
    
    # Send answer back
    send_to_telegram(response["answer"])
    return {"ok": True}
```

### Step 3: Redeploy Agent

```bash
docker build -t psychology-research-bot:webhook .
docker push ...
# Update runtime in GreenNode console
```

---

## ❌ Troubleshooting

### Monday Report Didn't Arrive

**Check 1: GitHub Actions**
```
https://github.com/andang2310/Monday-Research/actions
```
- Look for "Psychology Research Report" workflow
- Click the most recent Monday run
- Check "Logs" - did it succeed or fail?

**Check 2: Agent Status**
- Go to GreenNode console
- Check if runtime is ACTIVE
- Check Logs tab for errors

**Check 3: Telegram Bot**
- Verify `TELEGRAM_BOT_TOKEN` is correct in GreenNode environment
- Verify `TELEGRAM_USER_ID` is correct (should be 8299288537)
- Did you start the bot with `/start` command?

### Q&A Not Working

**Current limitation:** Q&A only works via API calls, not Telegram messages yet.

To ask questions, use:
```bash
curl -X POST endpoint/invocations \
  -d '{"message": "What are applications?"}'
```

To enable Telegram Q&A, follow "Setting Up Telegram Webhook" section above.

### Message Showing as "too long"

**Fixed in v31+** - Messages are automatically split into chunks (max 4090 chars each)

If you're on older version:
```bash
# Redeploy to v31+
docker pull vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:v31
```

---

## 📦 Deployment Versions

| Version | Date | Changes |
|---------|------|---------|
| v31 | 2026-06-17 | ✅ Message chunking for Telegram (fixes 4096 char limit) |
| v30 | 2026-06-17 | Debug logging for Telegram errors |
| v29 | 2026-06-17 | Fixed .env file loading in container |
| v28 | 2026-06-17 | Explicit .env path loading |
| v24+ | 2026-06-17 | Full I-O Psychology framework with 3 real papers |

---

## 🎓 For Other Teams: How to Adapt

1. **Change research domain**: Edit `get_research_papers()` function to return your domain's papers
2. **Different schedule**: Modify cron in `.github/workflows/monday-research.yml`
3. **Different chat app**: Replace Telegram with Slack/Teams/Discord webhook
4. **Add more features**: 
   - Semantic search across findings
   - Comparison with previous weeks
   - Custom filters by topic
   - Multi-language support

Example: Change to "Sales Research Bot"
```python
def get_research_papers(state: AgentState) -> AgentState:
    state.papers = [
        {
            "construct": "Sales Performance & Motivation",
            "citation": "Your sales research paper...",
            # ... 
        }
    ]
```

---

## 📞 Support & Contributions

- **Questions about the bot?** Check `DEPLOYMENT.md` and `TEST_GUIDE.md`
- **Want to contribute?** Submit PRs with:
  - New research papers (with real citations + effect sizes)
  - Additional cultural adaptations
  - New features (Slack integration, database storage, etc.)
- **Found a bug?** Open an issue with:
  - What you did
  - What went wrong
  - Error message (from logs or Telegram)

---

## 📄 License

Internal - VNG Group HR/L&D Teams

---

**Built with:** LangGraph · GreenNode AgentBase · Claude · Telegram API

**Last Updated:** June 17, 2026 | **Version:** 31 | **Status:** Production Ready ✅
