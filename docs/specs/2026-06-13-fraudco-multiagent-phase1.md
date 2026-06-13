# FraudCo Multi-Agent System — Phase 1 Spec

## Goal

A manually-triggered multi-agent system in Claude Code that monitors Gmail for FraudCo client incident emails, classifies them by ICP and severity, and automatically creates or escalates Jira tickets.

## Background

FraudCo already has a working 7-step agent logic in `Scheduled/fraudco-incident-monitor/SKILL.md`, running as a Cowork scheduled task every 30 minutes. Phase 1 rebuilds this logic as an orchestrator + 3 subagents in Claude Code. The trigger is manual (`claude -p agents/orchestrator.md`). Phase 2 will replace the trigger with Make.com webhooks — the agent logic will not change.

## Architecture

One orchestrator spawns 3 subagents in sequence. Each subagent has one job. All agents use the Gmail and Jira MCP tools already connected in this Claude Code session.

```
claude -p agents/orchestrator.md
        │
        ▼
   ORCHESTRATOR
   - holds client/ICP data
   - coordinates subagents
   - produces final report
        │
   ┌────┴─────────────────┐
   ▼                      ▼                      ▼
SUBAGENT 1           SUBAGENT 2           SUBAGENT 3
Email Parser         ICP Classifier       Jira Manager
Gmail MCP            (no tools)           Jira MCP + Gmail MCP
```

## Client & ICP Data

Defined in `clients.json`. Same data as SKILL.md.

| Client | Domain | ICP | Nightmare |
|---|---|---|---|
| Nuvio Bank | nuvio.com | Tier-1 Fintech | Fraud slips through |
| PayLater | paylater.io | Tier-1 Fintech | Fraud slips through |
| MarketHive | markethive.com | Marketplace | Good users blocked |
| CoinLedger | coinledger.io | Crypto | Unclear reason codes |

## Agents

### Orchestrator (`agents/orchestrator.md`)
- Loads `clients.json`
- Spawns Subagent 1 to fetch emails
- For each email returned: spawns Subagent 2 (passes email), then Subagent 3 (passes classification)
- Produces final report: tickets created, escalated, skipped

### Subagent 1 — Email Parser (`agents/subagent-email-parser.md`)
- Searches Gmail for unread emails, subject contains `[FraudCo]`, received in last 7 days
- Returns structured list: `[{ email_id, sender_domain, sender_name, subject, body }]`
- If no emails found: returns empty list, orchestrator stops and reports "No new emails"

### Subagent 2 — ICP Classifier (`agents/subagent-icp-classifier.md`)
- Receives one email object from orchestrator
- Matches sender domain against `clients.json`
- Classifies severity: P0 / P1 / P2 based on ICP nightmare + keywords
- Returns: `{ client_name, icp, nightmare, severity, reasoning, email_id }`
- Unknown client: returns `{ client_name: "Unknown", severity: "P1", reasoning: "No match" }`

### Subagent 3 — Jira Manager (`agents/subagent-jira-manager.md`)
- Receives classification from orchestrator
- Searches Jira project FRA for open tickets matching client name
- If open P0 ticket exists, not updated in 24h → adds escalation comment
- If open ticket exists and recently updated → skips
- If no open ticket → creates new ticket (summary, priority, labels, description with ICP reasoning)
- Marks email as read via Gmail MCP
- Returns: `{ action: "created|escalated|skipped", ticket_key, reason }`

## Jira Details
- Workspace: paztoam.atlassian.net
- CloudId: b6804990-cee4-4d29-b659-c3cf88d69558
- Project: FRA (id: 10033)

## Phase 2 Note
When upgrading to Make.com (Phase 2): Subagent 1 is removed. Make.com passes the email content directly to the Orchestrator. Subagents 2 and 3 are unchanged.

## Files
- `clients.json` — client/ICP data
- `agents/orchestrator.md` — orchestrator prompt
- `agents/subagent-email-parser.md` — email parser prompt
- `agents/subagent-icp-classifier.md` — ICP classifier prompt
- `agents/subagent-jira-manager.md` — Jira manager prompt
