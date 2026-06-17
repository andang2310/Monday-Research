# 📅 Monday Schedule Troubleshooting Guide

**Why didn't I receive the research report on Monday?**

---

## 🔍 Diagnosis Flowchart

```
Monday morning came and went...
        ↓
Did you receive ANY Telegram message from the bot?
├─ YES → Skip to "Report Quality Issues"
└─ NO → Did you check GitHub Actions?
    ├─ No → Go to Step 1
    └─ Yes → Did the workflow run?
        ├─ No → Go to Step 2
        └─ Yes → Did it fail? 
            ├─ Yes → Go to Step 3
            └─ No → Go to Step 4
```

---

## ⚙️ Step 1: Check GitHub Actions Workflow Status

### Where to Look

1. Go to: https://github.com/andang2310/Monday-Research
2. Click the **Actions** tab
3. Look for "Psychology Research Report" workflow
4. Find the most recent **Monday** run

### What to Look For

| Status | Meaning |
|--------|---------|
| 🟢 Green checkmark | Workflow succeeded! |
| 🔴 Red X | Workflow failed - check logs |
| ⏭️ Skipped | Workflow didn't run - check schedule |
| ⏳ In progress | Still running - wait 1-2 minutes |

### If Workflow Didn't Run at All

**Check 1: Is the schedule enabled?**

File: `.github/workflows/monday-research.yml`

```yaml
on:
  schedule:
    - cron: '0 8 * * 1'  # Must be exactly Monday
  workflow_dispatch
```

The cron must be:
- `0 8 * * 1` = Monday 8:00 AM UTC
- `0` = minute (0-59)
- `8` = hour (0-23, UTC)
- `*` = day of month (any)
- `*` = month (any)
- `1` = day of week (1=Monday)

**Check 2: Is the branch correct?**

GitHub Actions only runs on the **main** branch (or your default branch).

If you pushed to a different branch, the workflow won't trigger.

**Check 3: Are Actions enabled?**

1. Go to Settings → Actions → General
2. Verify "Actions permissions" is set to "Allow all actions and reusable workflows"

---

## 🔴 Step 2: Workflow Ran But Failed

### View the Error

1. Click on the failed workflow run
2. Click the **"research-report"** job
3. Expand the **"Generate Psychology Research Report"** step
4. Look for error message

### Common Errors & Fixes

#### Error: `curl: (7) Failed to connect to endpoint`

**Cause:** Agent endpoint is down or URL is wrong

**Fix:**
```bash
# Verify endpoint is correct in .github/workflows/monday-research.yml
# Should be: https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/invocations

# Test endpoint manually:
curl https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/health
```

If endpoint doesn't respond, check GreenNode console:
1. Go to GreenNode console
2. Click **Psychology Research Bot**
3. Check if runtime status is **ACTIVE** (green)
4. If not, click **Deploy** to restart it

#### Error: `400 Bad Request`

**Cause:** JSON payload in workflow is malformed, OR endpoint rejected the request

**Fix:**
```bash
# Test the exact request from workflow:
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message":"Research psychology trends for HR and talent development","is_monday":true}' \
  https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/invocations
```

If you get an error, agent might have a bug. Check GreenNode logs.

#### Error: `Request timeout`

**Cause:** Agent takes >30 seconds to generate report

**Fix:**
1. Increase timeout in workflow (add to curl command):
```bash
curl --max-time 120 ...  # 2 minute timeout
```

2. Or optimize agent (reduce number of papers, simplify report, etc.)

#### Error: `401 Unauthorized`

**Cause:** This shouldn't happen - agent uses its own credentials

**If it does happen:**
- Endpoint might be misconfigured
- GreenNode credentials might have expired
- Check GreenNode console for runtime status

---

## ✅ Step 3: Workflow Succeeded But No Telegram Message

Workflow ran successfully (green checkmark) but you didn't receive Telegram message.

### Diagnosis

1. **Did the agent generate a report?**

   Check workflow logs - curl command should return status 200 with JSON response.

2. **Was the report sent to Telegram?**

   Check the JSON response - look for `"telegram_sent": true` or `false`

### If `telegram_sent: false`

**Check 1: Telegram credentials**

In GreenNode console:
1. Click **Psychology Research Bot** → **Edit**
2. Look for these environment variables:
   - `TELEGRAM_BOT_TOKEN` - Should start with `8973554297:`
   - `TELEGRAM_USER_ID` - Should be `8299288537`

If either is missing or wrong:
- Update it
- Click Save & Deploy
- Wait 2-3 minutes for restart
- Run Monday report again (or trigger manually via workflow_dispatch)

**Check 2: Telegram bot is alive**

Bot tokens can become inactive. Test with:

```powershell
$token = "8973554297:AAFm7Rh8e7Rr0tz5aXJxbNiC0VumeaWIfDA"
$userId = "8299288537"

$response = Invoke-WebRequest `
  -Uri "https://api.telegram.org/bot$token/sendMessage" `
  -Method POST `
  -ContentType "application/json" `
  -Body "{`"chat_id`":$userId,`"text`":`"Test message`"}" `
  -UseBasicParsing

Write-Host "Status: $($response.StatusCode)"
```

If you get an error:
- Token might be dead - create a new bot with @BotFather
- Or check if you've started the bot (send `/start` command in Telegram)

**Check 3: Telegram API errors**

If token is valid but message still fails, Telegram API might be rejecting it.

Common reasons:
- Message too long (Telegram max 4096 chars) - Fixed in v31+
- Chat/user ID is wrong
- Bot doesn't have permission to send

If on older version:
```bash
# Update to v31+ which has message chunking
docker push vcr.vngcloud.vn/111480-abp112137/psychology-research-bot:v31
# Update GreenNode runtime to use v31
```

---

## 🎯 Step 4: Report Quality Issues

Report was delivered but something was wrong.

### Missing Content

**Report is empty or says "no findings"**

- First Monday report doesn't have findings yet (by design)
- Second Monday (after first report) should have full report
- If still empty after 2 Mondays, check agent logs in GreenNode Tracing tab

**Report has wrong research papers**

- Agent is using placeholder papers from code
- Papers are hardcoded in `main.py` function `get_research_papers()`
- To change papers, edit main.py and redeploy

### Formatting Issues

**Report is too short or truncated**

- Telegram message limit is 4096 chars
- Large reports are split into multiple messages
- If messages are cut off, might be sending incomplete chunks

Check GreenNode logs:
1. Go to GreenNode console → Tracing
2. Search for "telegram"
3. Look for message count and chunk status

**Report is in English but I wanted Vietnamese**

- Currently reports are English with Vietnam context notes
- To change language, edit `format_academic_report()` function in main.py
- Or add a language parameter to the workflow

---

## 🛠️ Quick Fixes Checklist

If Monday report is missing, try these in order:

- [ ] **Restart the agent:** GreenNode console → Psychology Research Bot → Click restart icon
- [ ] **Check endpoint:** curl endpoint/health should return 200
- [ ] **Update Telegram token:** GreenNode console → Edit → verify TELEGRAM_BOT_TOKEN and TELEGRAM_USER_ID
- [ ] **Restart after env update:** Wait 2-3 minutes for auto-restart
- [ ] **Test manually:** Run workflow_dispatch in GitHub Actions
- [ ] **Check logs:** GreenNode Tracing tab for errors
- [ ] **Update agent version:** Might be on old version, update to v31+
- [ ] **Recreate Telegram bot:** Old token might be dead, create new one with @BotFather

---

## 📊 Testing Monday Report Manually

Don't wait for Monday! Test anytime:

### Option 1: GitHub Actions Manual Trigger

1. Go to https://github.com/andang2310/Monday-Research
2. Click **Actions** tab
3. Click **"Psychology Research Report"** workflow
4. Click **"Run workflow"** button
5. Check logs after 30 seconds

### Option 2: Direct API Call

```bash
# From anywhere (laptop, server, CI/CD):
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"message":"Research psychology trends for HR and talent development","is_monday":true}' \
  https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/invocations

# Response should have "telegram_sent": true
```

### Option 3: From Your Computer (PowerShell)

```powershell
$response = Invoke-WebRequest `
  -Uri "https://endpoint-24b5fa74-deae-4d46-8250-443a06a09292.agentbase-runtime.aiplatform.vngcloud.vn/invocations" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{"message":"Research psychology trends for HR and talent development","is_monday":true}' `
  -UseBasicParsing

$json = $response.Content | ConvertFrom-Json
Write-Host "Sent: $($json.telegram_sent)"
Write-Host "Papers: $($json.papers_count)"

# Then check Telegram - you should see multiple messages arriving
```

---

## 🔐 Advanced: Enable Agent Logging

To see exactly what agent is doing:

**In main.py**, add logging at key points:

```python
def handler(payload: dict, context: RequestContext) -> dict:
    print(f"[HANDLER] Received payload: {payload}")
    print(f"[HANDLER] is_monday: {payload.get('is_monday')}")
    
    # ... rest of handler code ...
    
    print(f"[HANDLER] Telegram result: {tg_result}")
    return result
```

Then rebuild and check GreenNode logs:
1. GreenNode console → Psychology Research Bot → Tracing
2. Look for `[HANDLER]` prefix lines
3. This shows execution flow

---

## 📞 Getting Help

If you're still stuck:

1. **Collect diagnostic info:**
   - GitHub Actions run ID (from Actions tab)
   - GreenNode runtime ID (from console)
   - Error message from logs
   - Telegram user ID (from @userinfobot)

2. **Check this guide again:**
   - Follow diagnosis flowchart from top
   - Test each step manually

3. **Post to team:**
   - Include "Monday Schedule Troubleshooting" tag
   - Share error screenshot from logs
   - Mention which step you got stuck at

---

**Last Updated:** June 17, 2026 | **Agent Version:** v31+
