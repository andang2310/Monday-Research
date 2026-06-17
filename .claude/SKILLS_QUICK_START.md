# GreenNode AgentBase Skills - Quick Start Guide

**10 skills imported** into `.claude/skills/` from [vngcloud/greennode-agentbase-skills](https://github.com/vngcloud/greennode-agentbase-skills).

## What You Can Do Now

Type `/` in Claude Code and you'll see:
- `/agentbase-wizard` — Guided A-to-Z lifecycle: scaffold → configure → code → test → deploy → monitor
- `/agentbase` — Platform reference & architecture
- `/agentbase-identity` — Agent identities & external auth (OpenAI, Google, Slack, etc.)
- `/agentbase-llm` — Platform LLM keys & model management
- `/agentbase-memory` — Conversation & semantic memory stores
- `/agentbase-deploy` — Build, push, deploy agents + Container Registry
- `/agentbase-monitor` — Logs, metrics, runtime dashboard
- `/agentbase-gateway` — Resource Gateway (MCP) CRUD
- `/agentbase-policy` — Authorization policies
- `/agentbase-teardown` — Delete all resources (supports `--dry-run`)

## Prerequisites

Before any skill that hits the platform, set credentials:

```bash
export GREENNODE_CLIENT_ID="<service-account-client-id>"
export GREENNODE_CLIENT_SECRET="<service-account-secret>"
```

Store in `.env` (never commit) or your shell profile.

## Get Started in 3 Steps

### 1. Start the Wizard
```
/agentbase-wizard
```
Prompts you through: scaffold → configure → code → test → deploy → verify.

### 2. (Optional) Set Up Identity & Memory
```
/agentbase-identity   # Register external API keys (OpenAI, Slack, etc.)
/agentbase-memory     # Create conversation history stores
```

### 3. Deploy & Monitor
```
/agentbase-deploy     # Build Docker image, push, deploy runtime
/agentbase-monitor    # Watch logs & metrics
```

## Quick Reference

| Skill | Use When |
|-------|----------|
| `/agentbase-wizard` | First time / full lifecycle |
| `/agentbase-llm` | Manage platform LLM keys & models |
| `/agentbase-identity` | Register agent identities + external auth |
| `/agentbase-memory` | Set up conversation/semantic memory |
| `/agentbase-deploy` | Build & deploy agents |
| `/agentbase-monitor` | Check logs & metrics |
| `/agentbase-gateway` | MCP resource gateway CRUD |
| `/agentbase-policy` | Define authorization policies |
| `/agentbase-teardown` | Clean up resources |
| `/agentbase` | Read platform docs & troubleshoot |

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Skill not showing | Restart Claude Code; confirm `SKILL.md` files exist in `.claude/skills/` |
| `401 Unauthorized` | Check `GREENNODE_CLIENT_ID` / `GREENNODE_CLIENT_SECRET` are set and valid |
| Want to resume | State is saved in `.agentbase-state.json` — run `/agentbase-wizard resume` |

## More Info

- Full docs: See README.md in the [repo](https://github.com/vngcloud/greennode-agentbase-skills)
- Example: `/agentbase-wizard init my-chatbot --langgraph` then `/agentbase-deploy deploy`
