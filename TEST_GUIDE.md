# 🧪 Quick Test Guide - Bidirectional Bot

## 📋 Pre-Deployment Checklist

- [ ] Deploy v13 image to GreenNode runtime
- [ ] Verify endpoint is healthy: `/health`
- [ ] Check .env has TELEGRAM credentials
- [ ] Telegram bot has received at least one message from you

---

## 🚀 Test Sequence

### **Test 1: Health Check** (5 sec)
```bash
curl https://<endpoint>/health
```
Expected: `{"status": "HEALTHY"}`

---

### **Test 2: Monday Report Generation** (10 sec)
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Research psychology trends for HR and talent development",
    "is_monday": true
  }' \
  https://<endpoint>/invocations
```

**Expected response:**
```json
{
  "status": "success",
  "type": "report",
  "papers_count": 2,
  "telegram_sent": true,
  "timestamp": "2026-06-13T..."
}
```

**Check in Telegram:** Should receive formatted report with:
- ✅ 2 research papers
- ✅ Vietnamese headers
- ✅ Summaries (50-100 words each)
- ✅ HR/Talent Dev applications
- ✅ APA citations

---

### **Test 3: Q&A - Ask about Summary** (5 sec)
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What is the summary of the research?"
  }' \
  https://<endpoint>/invocations
```

**Expected response:**
```json
{
  "status": "success",
  "type": "qa",
  "answer": "📚 *Based on Latest Research*...",
  "telegram_sent": true
}
```

**Check in Telegram:** Should receive research summaries

---

### **Test 4: Q&A - Ask about Applications** (5 sec)
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "message": "How can I apply this in HR?"
  }' \
  https://<endpoint>/invocations
```

**Expected response:** `"type": "qa"` with HR applications

**Check in Telegram:** Should receive practical HR/Talent Dev applications

---

### **Test 5: Q&A - Ask about Citations** (5 sec)
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What are the sources?"
  }' \
  https://<endpoint>/invocations
```

**Expected response:** `"type": "qa"` with APA citations

---

### **Test 6: General Question** (5 sec)
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Tell me about the latest research"
  }' \
  https://<endpoint>/invocations
```

**Expected:** Overview + suggestion to ask about summaries/applications/citations

---

## ⚠️ Edge Cases to Test

### Test 7: Q&A Before Monday Report
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "What research was found?"}' \
  https://<endpoint>/invocations
```
**Expected:** "No research findings available yet. Please wait for the Monday report first!"

---

### Test 8: Vietnamese Questions
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "Tóm tắt cái gì?"}' \
  https://<endpoint>/invocations
```
**Expected:** Should detect Vietnamese keywords and respond with summaries

---

### Test 9: GitHub Actions Manual Trigger
1. Go to GitHub repo: https://github.com/andang2310/Monday-Research
2. Actions → "Psychology Research Report"
3. "Run workflow" button
4. Check Telegram in ~30 seconds

---

## 📊 Full Test Scenario (Complete Flow)

```bash
# Step 1: Run Monday report
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "Research psychology trends for HR and talent development", "is_monday": true}' \
  https://<endpoint>/invocations

# Wait 3 seconds for Telegram notification

# Step 2: Ask about summaries
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "What are the main findings?"}' \
  https://<endpoint>/invocations

# Step 3: Ask about applications
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "How can I use this for recruitment?"}' \
  https://<endpoint>/invocations

# Step 4: Ask for citations
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message": "Give me the sources"}' \
  https://<endpoint>/invocations
```

---

## 📈 Expected Sequence

1. **Monday Report** → Telegram receives full report
2. **Q&A Summaries** → Telegram receives paper summaries
3. **Q&A Applications** → Telegram receives HR applications
4. **Q&A Citations** → Telegram receives APA citations

---

## 🔧 Debugging

### Check bot is storing findings
```bash
# After running Monday report, findings should be in:
# Container: /tmp/research_findings.json
# This persists across Q&A requests
```

### Check agent logs
```bash
# In GreenNode console:
# 1. Select "Psychology Research Bot"
# 2. View Logs
# 3. Filter by timestamp of test
```

### Check Telegram messages
```bash
# Bot sends to TELEGRAM_USER_ID from .env
# Default: 8299288537 (your user ID)
```

---

## ✅ Success Criteria

- [ ] Monday report received in Telegram (2 papers + summaries + applications + citations)
- [ ] Q&A questions detected correctly
- [ ] Answers match question type
- [ ] Findings persist across multiple Q&A requests
- [ ] Both Vietnamese and English keywords work

---

**Estimated Total Test Time:** 3-5 minutes  
**Required:** One Monday report run first, then test Q&A
