# 🔗 Telegram Webhook Setup Guide (Q&A Feature)

**Enable direct Q&A via Telegram messages - ask questions in chat and get instant answers!**

---

## 📋 Current Status

| Feature | Status |
|---------|--------|
| **Send to Telegram** | ✅ Working |
| **Receive from API** | ✅ Working (`POST /invocations`) |
| **Receive from Telegram** | 🔲 Requires webhook setup |

Currently, Q&A only works via API calls:
```bash
curl -X POST endpoint/invocations -d '{"message":"What are applications?"}'
```

**After this setup**, you'll be able to:
1. Open Telegram
2. Message `@Aniuoi_bot`
3. Ask: "What are the summaries?"
4. Get instant answer ✅

---

## 🚀 Quick Setup (5 minutes)

### Step 1: Get Your Webhook URL

In GreenNode console, find your endpoint URL:
```
https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn
```

Your webhook URL will be:
```
https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/telegram
```

### Step 2: Update main.py

Add this webhook endpoint to the agent code:

```python
# Add this import at the top of main.py
from fastapi import FastAPI, Request

# Add this after @app.ping decorator:

@app.post("/telegram")
async def telegram_webhook(payload: dict, context: RequestContext) -> dict:
    """Handle incoming Telegram webhook messages."""
    try:
        # Telegram sends message data in 'message' field
        message = payload.get("message", {})
        if not message.get("text"):
            return {"ok": True}  # Ignore non-text messages
        
        text = message.get("text", "")
        chat_id = message.get("chat", {}).get("id")
        user_id = message.get("from", {}).get("id")
        
        # Override global TELEGRAM_USER_ID temporarily for this request
        original_user_id = globals()["TELEGRAM_USER_ID"]
        globals()["TELEGRAM_USER_ID"] = str(user_id)
        
        # Route to Q&A handler
        result = handler({
            "message": text,
            "is_question": True
        }, context)
        
        # Restore original
        globals()["TELEGRAM_USER_ID"] = original_user_id
        
        return {"ok": True, "result": result}
        
    except Exception as e:
        print(f"Telegram webhook error: {e}")
        return {"ok": False, "error": str(e)}
```

### Step 3: Register Webhook with Telegram

Run this command **once** to register your webhook:

```bash
# Replace TOKEN with actual bot token
TOKEN="8973554297:AAFm7Rh8e7Rr0tz5aXJxbNiC0VumeaWIfDA"
WEBHOOK_URL="https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/telegram"

curl -X POST "https://api.telegram.org/bot${TOKEN}/setWebhook" \
  -H "Content-Type: application/json" \
  -d "{\"url\": \"${WEBHOOK_URL}\"}"
```

Expected response:
```json
{"ok":true,"result":true,"description":"Webhook was set"}
```

### Step 4: Rebuild & Deploy

```powershell
cd "C:\Users\LAP15097-local\OneDrive - VNG Group JSC\DB HRBP\L&D Function\Onboarding & Retention\Introduction GreenNode"

# Rebuild with webhook support
docker build -t vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:webhook .

# Push to registry
docker push vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:webhook

Write-Host "✅ Webhook version built"
```

### Step 5: Update GreenNode Runtime

1. Go to GreenNode console
2. Click **Psychology Research Bot** → **Edit Runtime**
3. Change image to: `vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:webhook`
4. Click **Save & Deploy**
5. Wait for status = **ACTIVE**

### Step 6: Test!

Open Telegram and message `@Aniuoi_bot`:

```
You: What are the summaries?
Bot: 📚 Research 1 summary...
     📚 Research 2 summary...
     📚 Research 3 summary...

You: How can we apply this in Vietnam?
Bot: 🇻🇳 Vietnam Context Adaptations:
     • For Research 1: ...
     • For Research 2: ...

You: What are the sources?
Bot: 📖 APA Citations:
     • Newman, A., Donohue, R., & Eva, N. (2023)...
     • Blume, B. D., Ford, J. K., Baldwin, T. T...
```

---

## 🔍 Troubleshooting Webhook

### Webhook Not Receiving Messages

**Check 1: Is webhook registered?**
```bash
TOKEN="your_token"
curl "https://api.telegram.org/bot${TOKEN}/getWebhookInfo"
```

Should show:
```json
{
  "ok": true,
  "result": {
    "url": "https://endpoint-.../telegram",
    "has_custom_certificate": false,
    "pending_update_count": 0
  }
}
```

If `url` is empty, webhook wasn't registered. Run Step 3 again.

**Check 2: Is endpoint reachable?**
```bash
curl -I https://your-endpoint/telegram
```

Should return 200 or 400 (not 404 or timeout).

**Check 3: GreenNode logs**
- Go to GreenNode console
- Click **Psychology Research Bot** → **Tracing**
- Look for `/telegram` requests
- Check for error messages

### Bot Responds in Telegram But Answer Is Wrong

This usually means the `handler()` function isn't recognizing it as a question:

```python
# In handler() function, debug check:
print(f"[DEBUG] Detected as question: {is_question}")
print(f"[DEBUG] Message: {message}")
```

If `is_question` is False, check the keyword detection:
```python
q_keywords = ["?", "what", "how", "why", "gì", "làm sao", "tại sao", "theory", "adapt", "vietnam", "cultural"]
if any(keyword in message.lower() for keyword in q_keywords):
    is_question = True
```

### Message Sent But No Response

Check if research findings are stored:

```bash
# After running a Monday report:
curl -X POST endpoint/invocations \
  -d '{"message":"What are summaries?"}'
```

If you get: `"No research findings available yet"` → Run Monday report first!

---

## 🔐 Security Notes

### 1. Webhook Validation

Telegram signs each webhook request. Add validation:

```python
import hmac
import hashlib

def verify_telegram_webhook(payload: dict, token: str) -> bool:
    """Verify request came from Telegram."""
    # Telegram sends X-Telegram-Bot-API-Secret-Token header
    # Check against your bot token (simplified check)
    return True  # In production, implement full verification
```

### 2. Rate Limiting

Telegram sends many requests. Add basic rate limiting:

```python
from collections import defaultdict
import time

message_log = defaultdict(list)

def check_rate_limit(user_id: str, max_per_minute: int = 10) -> bool:
    """Limit messages to 10 per minute per user."""
    now = time.time()
    message_log[user_id] = [t for t in message_log[user_id] if now - t < 60]
    
    if len(message_log[user_id]) >= max_per_minute:
        return False
    
    message_log[user_id].append(now)
    return True
```

### 3. URL Whitelist

Only accept webhooks from your endpoint:

```python
@app.post("/telegram")
async def telegram_webhook(payload: dict, context: RequestContext):
    # Check request came from expected bot/chat
    expected_bot_id = 8973554297  # Your bot ID
    user_id = payload.get("message", {}).get("from", {}).get("id")
    
    if user_id != 8299288537:  # Your Telegram user ID
        return {"ok": False, "error": "Unauthorized"}
```

---

## 📊 Monitoring Webhook

### View Webhook Status

```bash
TOKEN="your_token"
curl "https://api.telegram.org/bot${TOKEN}/getWebhookInfo" | jq '.'
```

Output includes:
- `url` - Your webhook URL
- `pending_update_count` - Unprocessed messages
- `last_error_date` - Last error (if any)
- `last_error_message` - Error details

### Check Pending Updates

If webhook fails, Telegram queues updates. Check:

```bash
curl "https://api.telegram.org/bot${TOKEN}/getUpdates"
```

This returns all unprocessed messages. Process them with fallback polling.

### Reset Webhook

If something goes wrong, clear and re-register:

```bash
# Delete current webhook
curl -X POST "https://api.telegram.org/bot${TOKEN}/deleteWebhook"

# Re-register (from Step 3)
curl -X POST "https://api.telegram.org/bot${TOKEN}/setWebhook" \
  -d "{\"url\": \"https://your-endpoint/telegram\"}"
```

---

## 🎯 What Happens After Setup

### User Journey

```
1. User opens Telegram
2. Messages @Aniuoi_bot: "What are applications?"
3. Telegram sends webhook POST to /telegram endpoint
4. Agent receives message → Routes to Q&A handler
5. Handler retrieves stored research findings
6. Generates answer for "applications" → Sends to Telegram
7. User sees answer in chat ✅
```

### Behind the Scenes

```
POST /telegram
├─ Parse Telegram message
├─ Detect question type (application, summary, citation, etc.)
├─ Load stored research findings from /tmp/research_findings.json
├─ Extract relevant section
├─ Generate contextual answer
├─ Call send_to_telegram() to deliver
└─ Return {"ok": true}
```

---

## 📚 Advanced: Fallback Polling

If webhook is unreliable, add polling as fallback:

```python
import asyncio

async def poll_telegram_updates():
    """Fallback polling if webhook fails."""
    offset = 0
    
    while True:
        try:
            response = requests.get(
                f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/getUpdates",
                params={"offset": offset, "timeout": 30}
            )
            updates = response.json().get("result", [])
            
            for update in updates:
                message = update.get("message", {})
                # Process same as webhook
                offset = update["update_id"] + 1
                
        except Exception as e:
            print(f"Polling error: {e}")
            await asyncio.sleep(5)
```

Run this in a background task if webhook times out frequently.

---

## ✅ Checklist

After setup, verify:

- [ ] Webhook URL is registered with Telegram
- [ ] GreenNode runtime has webhook version deployed
- [ ] Endpoint `/telegram` responds to POST requests
- [ ] Telegram messages arrive at agent without error
- [ ] Agent responds with answers (check Telegram chat)
- [ ] GreenNode logs show `/telegram` requests
- [ ] Rate limiting is in place (optional but recommended)
- [ ] Webhook validation is implemented (optional but recommended)

---

**Next Step:** Test by messaging `@Aniuoi_bot` with a question! 🚀
