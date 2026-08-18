# A DevOps assistant I command from WhatsApp

*August 2026*

## The problem

As CTO I get pinged all day: how many talents registered today, check this ticket, this partner's referral code didn't apply. Usually while away from my desk.

Every one of those answers needed a laptop, an SSH session, and a manual SQL query against production.

## What I built

- A headless agent pipeline: WhatsApp message → messaging-API webhook → an AI triage layer → `claude -p` invocations with a purpose-built toolset, with replies flowing back into the same chat.
- Least-privilege access: a read-only MySQL user reached through an SSH tunnel to the production box, plus a separate gated write account for approved fixes. The assistant only responds to my own WhatsApp ID.
- Packaged as a launchd service on my Mac so the listener and the tunnel survive reboots, with error handling for out-of-window WhatsApp replies so a failed send can't cascade.
- Ticket-system access via a Redmine MCP server, so it can read, annotate, and close support tickets as part of an answer.
- Used it for real production support: verifying referral-code signups, diagnosing a bank-code selection bug, resetting a merchant password behind an explicit CONFIRM step with hash verification, and pulling daily registration stats — all from the phone.

## Result

Routine "can you check…" requests are answered in a WhatsApp thread in under a minute, with dangerous operations gated behind explicit per-action confirmation. Extending it across regions with a read replica per market was scoped at about a day of work.

**Stack:** Claude Code (headless), WhatsApp Cloud API, Node.js, SSH tunneling, MySQL (least-privilege accounts), launchd, Redmine MCP
