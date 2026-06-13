# FraudCo Multi-Agent System — Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build an orchestrator + 3 subagents in Claude Code that monitors Gmail for FraudCo client incident emails and auto-creates or escalates Jira tickets.

**Architecture:** One orchestrator prompt spawns 3 subagents in sequence via the Agent tool. Each subagent has one job. All agents use Gmail and Jira MCP tools already connected in this Claude Code session.

**Tech Stack:** Claude Code CLI, Gmail MCP, Jira (Atlassian) MCP, markdown prompt files, JSON for client data.

---

### Task 1: Create client data file

**Files:**
- Create: `clients.json`

- [ ] **Step 1: Create `clients.json` in the project root**

```json
[
  {
    "domain": "nuvio.com",
    "client_name": "Nuvio Bank",
    "icp": "Tier-1 Fintech",
    "nightmare": "fraud slips through",
    "priority_complaint_keywords": ["fraud not caught", "chargeback", "missed fraud", "false negative"],
    "contact_name": "Sarah Chen",
    "contact_role": "Head of Risk Ops"
  },
  {
    "domain": "paylater.io",
    "client_name": "PayLater",
    "icp": "Tier-1 Fintech",
    "nightmare": "fraud slips through",
    "priority_complaint_keywords": ["fraud not caught", "chargeback", "missed fraud", "false negative"],
    "contact_name": "James Wright",
    "contact_role": "VP Payments"
  },
  {
    "domain": "markethive.com",
    "client_name": "MarketHive",
    "icp": "Marketplace",
    "nightmare": "good users blocked",
    "priority_complaint_keywords": ["blocked", "false positive", "legitimate users", "can't transact", "GMV"],
    "contact_name": "Dana Khoury",
    "contact_role": "Head of Trust & Safety"
  },
  {
    "domain": "coinledger.io",
    "client_name": "CoinLedger",
    "icp": "Crypto",
    "nightmare": "unclear reason codes",
    "priority_complaint_keywords": ["reason code", "explain", "compliance", "audit", "regulator", "why blocked"],
    "contact_name": "Alex Petrov",
    "contact_role": "Chief Compliance Officer"
  }
]
```

- [ ] **Step 2: Verify the file looks correct**

Open `clients.json` and confirm 4 clients are listed with their domains, ICPs, and keywords.

- [ ] **Step 3: Commit**

```bash
git init
git add clients.json
git commit -m "feat: add FraudCo client ICP data"
```

---

### Task 2: Write Subagent 1 — Email Parser

**Files:**
- Create: `agents/subagent-email-parser.md`

- [ ] **Step 1: Create the agents directory and email parser prompt**

Create file `agents/subagent-email-parser.md` with this content:

```markdown
You are the FraudCo Email Parser. Your only job is to find recent FraudCo incident emails in Gmail.

## Instructions

Search Gmail for emails matching ALL of these criteria:
- Subject contains: [FraudCo]
- Received in the last 7 days
- Status: unread

For each matching email, extract:
- email_id: the Gmail message ID
- sender_domain: the domain part of the sender's email address (e.g. "nuvio.com" from "sarah@nuvio.com")
- sender_name: the sender's display name
- subject: the email subject line
- body: the full email body text

## Output format

Return a JSON array. If no emails found, return an empty array [].

Example:
[
  {
    "email_id": "18f3a2b1c4d5e6f7",
    "sender_domain": "nuvio.com",
    "sender_name": "Sarah Chen",
    "subject": "[FraudCo] Critical: fraud spike on weekend transactions",
    "body": "Hi team, we are seeing a 40% spike in fraud on weekend transactions..."
  }
]

Return ONLY the JSON array. No explanation, no extra text.
```

- [ ] **Step 2: Test Subagent 1 alone**

Send yourself a test email with subject `[FraudCo] Test — ignore` from your personal email. Then run:

```bash
claude -p agents/subagent-email-parser.md
```

Expected: Claude returns a JSON array containing your test email. If it returns `[]`, check that the email is unread and was sent within the last 7 days.

- [ ] **Step 3: Commit**

```bash
git add agents/subagent-email-parser.md
git commit -m "feat: add email parser subagent"
```

---

### Task 3: Write Subagent 2 — ICP Classifier

**Files:**
- Create: `agents/subagent-icp-classifier.md`

- [ ] **Step 1: Create the ICP classifier prompt**

Create file `agents/subagent-icp-classifier.md` with this content:

```markdown
You are the FraudCo ICP Classifier. You receive one email and classify it by client ICP and severity.

## Client & ICP Data

[
  {
    "domain": "nuvio.com",
    "client_name": "Nuvio Bank",
    "icp": "Tier-1 Fintech",
    "nightmare": "fraud slips through",
    "priority_complaint_keywords": ["fraud not caught", "chargeback", "missed fraud", "false negative"],
    "contact_name": "Sarah Chen",
    "contact_role": "Head of Risk Ops"
  },
  {
    "domain": "paylater.io",
    "client_name": "PayLater",
    "icp": "Tier-1 Fintech",
    "nightmare": "fraud slips through",
    "priority_complaint_keywords": ["fraud not caught", "chargeback", "missed fraud", "false negative"],
    "contact_name": "James Wright",
    "contact_role": "VP Payments"
  },
  {
    "domain": "markethive.com",
    "client_name": "MarketHive",
    "icp": "Marketplace",
    "nightmare": "good users blocked",
    "priority_complaint_keywords": ["blocked", "false positive", "legitimate users", "can't transact", "GMV"],
    "contact_name": "Dana Khoury",
    "contact_role": "Head of Trust & Safety"
  },
  {
    "domain": "coinledger.io",
    "client_name": "CoinLedger",
    "icp": "Crypto",
    "nightmare": "unclear reason codes",
    "priority_complaint_keywords": ["reason code", "explain", "compliance", "audit", "regulator", "why blocked"],
    "contact_name": "Alex Petrov",
    "contact_role": "Chief Compliance Officer"
  }
]

## Severity Rules

- **P0**: Email keywords match the client's priority_complaint_keywords AND aligns with their nightmare scenario
- **P1**: Related to the product but does not match the nightmare scenario
- **P2**: Minor issue, general question, or unrelated topic

Always write out your severity reasoning explicitly.

## Instructions

1. Match the sender_domain from the email against the client data above
2. If no match: use client_name "Unknown Client", severity P1, reasoning "No client match found — manual review required"
3. Classify severity using the rules above
4. Return the result as JSON

## Output format

Return ONLY this JSON object, no extra text:

{
  "email_id": "<same email_id you received>",
  "client_name": "<matched client name>",
  "icp": "<matched icp>",
  "nightmare": "<matched nightmare>",
  "contact_name": "<matched contact_name>",
  "contact_role": "<matched contact_role>",
  "severity": "<P0|P1|P2>",
  "reasoning": "<1-2 sentences explaining why this severity>"
}
```

- [ ] **Step 2: Test Subagent 2 alone**

Run Claude with the classifier prompt and paste a sample email manually:

```bash
claude -p agents/subagent-icp-classifier.md
```

When prompted, paste this input:
```
email_id: test-001
sender_domain: nuvio.com
sender_name: Sarah Chen
subject: [FraudCo] Critical: fraud not caught on weekend
body: We are seeing missed fraud cases over the weekend. Chargebacks are up 40%. This is urgent.
```

Expected: Claude returns JSON with `client_name: "Nuvio Bank"`, `severity: "P0"`, and reasoning about fraud/chargebacks matching the nightmare scenario.

- [ ] **Step 3: Commit**

```bash
git add agents/subagent-icp-classifier.md
git commit -m "feat: add ICP classifier subagent"
```

---

### Task 4: Write Subagent 3 — Jira Manager

**Files:**
- Create: `agents/subagent-jira-manager.md`

- [ ] **Step 1: Create the Jira manager prompt**

Create file `agents/subagent-jira-manager.md` with this content:

```markdown
You are the FraudCo Jira Manager. You receive a classified incident and handle Jira ticket creation or escalation, then mark the email as read.

## Jira Configuration
- Workspace: paztoam.atlassian.net
- CloudId: b6804990-cee4-4d29-b659-c3cf88d69558
- Project key: FRA
- Project id: 10033

## Priority mapping
- P0 → Highest
- P1 → High
- P2 → Medium

## Instructions

### Step 1 — Check for existing open ticket
Search Jira project FRA for open tickets containing the client name:
JQL: `project = FRA AND status != Done AND summary ~ "<client_name>"`

### Step 2 — Decide action

**If an open ticket is found:**
- Check the ticket's last updated timestamp
- If severity is P0 AND ticket has NOT been updated in 24+ hours:
  → Add this comment exactly: "⚠️ Escalation: This P0 ticket has had no status change in 24+ hours. Original issue is still unresolved. Immediate action required."
  → action = "escalated"
- If severity is P0 AND ticket WAS updated within 24 hours:
  → action = "skipped", reason = "P0 ticket already active"
- If severity is P1 or P2:
  → action = "skipped", reason = "Lower severity duplicate"

**If no open ticket is found:**
→ Create a new ticket with:
  - Summary: `[client_name] — [one-line issue description from email subject]`
  - Issue type: Task
  - Priority: mapped from severity
  - Labels: [icp, client_name, severity] (use underscores, no spaces)
  - Description:
    ```
    *Client:* [client_name] | *ICP:* [icp]
    *Contact:* [contact_name], [contact_role]
    *Issue:* [2-3 sentence summary of the complaint]
    *Why this severity:* [reasoning from classifier]
    *Suggested next step:* P0 → escalate to engineering immediately | P1 → schedule client call within 24h | P2 → add to backlog
    ```
  → action = "created"

### Step 3 — Mark email as read
Mark the email as read in Gmail using the email_id provided.

## Output format

Return ONLY this JSON, no extra text:

{
  "action": "<created|escalated|skipped>",
  "ticket_key": "<FRA-123 or null if skipped>",
  "reason": "<brief explanation of what was done>"
}
```

- [ ] **Step 2: Test Subagent 3 alone**

First send yourself a test email with subject `[FraudCo] Test from Nuvio` so there is something to mark as read. Then run:

```bash
claude -p agents/subagent-jira-manager.md
```

When prompted, paste this input:
```
email_id: test-001
client_name: Nuvio Bank
icp: Tier-1 Fintech
nightmare: fraud slips through
contact_name: Sarah Chen
contact_role: Head of Risk Ops
severity: P1
reasoning: Related to product but not the core nightmare scenario
```

Expected: Claude checks Jira FRA for open Nuvio Bank tickets, creates a new P1 ticket if none exist (or skips if one exists), marks the email read, and returns JSON with the action taken.

- [ ] **Step 3: Commit**

```bash
git add agents/subagent-jira-manager.md
git commit -m "feat: add Jira manager subagent"
```

---

### Task 5: Write the Orchestrator

**Files:**
- Create: `agents/orchestrator.md`

- [ ] **Step 1: Create the orchestrator prompt**

Create file `agents/orchestrator.md` with this content:

```markdown
You are the FraudCo Incident Orchestrator. You coordinate 3 subagents to process client incident emails end-to-end.

## Your job

1. Spawn the Email Parser subagent to fetch emails
2. For each email returned, spawn the ICP Classifier subagent
3. For each classified email, spawn the Jira Manager subagent
4. Produce a final report

## Client & ICP Data (for context)

[
  { "domain": "nuvio.com", "client_name": "Nuvio Bank", "icp": "Tier-1 Fintech" },
  { "domain": "paylater.io", "client_name": "PayLater", "icp": "Tier-1 Fintech" },
  { "domain": "markethive.com", "client_name": "MarketHive", "icp": "Marketplace" },
  { "domain": "coinledger.io", "client_name": "CoinLedger", "icp": "Crypto" }
]

## Step 1 — Spawn Email Parser

Spawn a subagent with these exact instructions:

> You are the FraudCo Email Parser. Search Gmail for unread emails where the subject contains [FraudCo] and received in the last 7 days. For each email, extract: email_id, sender_domain, sender_name, subject, body. Return a JSON array. If no emails found, return [].

If the result is an empty array [], output: "🤖 FraudCo Agent Run — No new FraudCo emails found." and stop.

## Step 2 — For each email: Spawn ICP Classifier

For each email object in the array, spawn a subagent with these exact instructions:

> You are the FraudCo ICP Classifier. You receive one email. Match the sender_domain against this client data: [paste full clients.json data]. Classify severity as P0 (keywords match nightmare), P1 (product-related but not nightmare), or P2 (minor/unrelated). Return JSON: { email_id, client_name, icp, nightmare, contact_name, contact_role, severity, reasoning }.

Pass the full email object as input to the subagent.

## Step 3 — For each classification: Spawn Jira Manager

For each classification returned, spawn a subagent with these exact instructions:

> You are the FraudCo Jira Manager. Check Jira project FRA (cloudId: b6804990-cee4-4d29-b659-c3cf88d69558) for open tickets matching the client name using JQL: project = FRA AND status != Done AND summary ~ "[client_name]". If P0 ticket exists and not updated in 24h: add escalation comment. If ticket exists and recently updated: skip. If no ticket: create new ticket with summary "[client_name] — [issue]", priority mapped from severity (P0=Highest, P1=High, P2=Medium), labels [icp, client_name, severity]. Then mark the email as read in Gmail using the email_id. Return JSON: { action, ticket_key, reason }.

Pass the full classification object plus email body as input to the subagent.

## Step 4 — Final Report

After all emails are processed, output:

🤖 FraudCo Agent Run — [current timestamp]
Emails processed: [n]
Tickets created: [list of ticket keys and one-line summaries]
Tickets escalated: [list of ticket keys where escalation comment was added]
Skipped: [emails skipped with reason]
Emails marked as read: [n]
```

- [ ] **Step 2: Commit**

```bash
git add agents/orchestrator.md
git commit -m "feat: add orchestrator agent"
```

---

### Task 6: End-to-end test

- [ ] **Step 1: Send a test email to yourself**

Send an email to your Gmail with:
- Subject: `[FraudCo] Urgent: fraud not caught — chargebacks up 40%`
- Body: `Hi team, we are seeing significant fraud slipping through on weekend transactions. Chargebacks are up 40% this week. We need immediate action. — Sarah Chen, Nuvio Bank`
- From: any email you control (the domain won't match nuvio.com, so it will come back as Unknown Client — that's fine for a first test)

For a full test with client matching, send from an email address ending in one of the 4 client domains.

- [ ] **Step 2: Run the full orchestrator**

```bash
claude -p agents/orchestrator.md
```

Watch Claude:
1. Call Gmail MCP to find the test email
2. Classify it by ICP and severity
3. Check Jira FRA for existing tickets
4. Create a new Jira ticket
5. Mark the email as read
6. Print the final report

- [ ] **Step 3: Verify in Jira**

Open https://paztoam.atlassian.net and check project FRA. A new ticket should exist with the correct priority, labels, and description.

- [ ] **Step 4: Run it again immediately**

```bash
claude -p agents/orchestrator.md
```

Expected: The email is now read, so the agent reports "No new FraudCo emails found." This confirms the mark-as-read logic works and the agent won't double-process emails.

- [ ] **Step 5: Final commit**

```bash
git add .
git commit -m "feat: FraudCo multi-agent system Phase 1 complete"
```

---

## Phase 2 Preview (not in scope now)

When you're ready to add Make.com as the trigger:
- Remove Subagent 1 (Email Parser) — Make.com replaces it
- Add a webhook entry point to the Orchestrator that accepts email content from Make.com
- Subagents 2 and 3 are unchanged
