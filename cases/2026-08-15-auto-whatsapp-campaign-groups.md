# Auto-creating WhatsApp groups at deal-lock instead of fighting off-platform chat

*August 2026*

## The problem

Users disliked the platform's in-app chat. After a job matched, merchants routinely asked the talent for their WhatsApp number and took the conversation off-platform.

That left the marketplace blind to disputes, quality issues, and outcomes — the conversations that matter most to a marketplace were the ones it couldn't see.

## What I built

Rather than fight the behavior, I productized it. When a job locks, the backend auto-creates a WhatsApp group via the Cloud API and invites both merchant and talent, with the platform sitting in the group as facilitator.

- The full pipeline: group-creation call with HMAC-secured webhook confirmation, invite delivery via per-user DM plus in-app chat system messages and push, and group-message mirroring back into the platform's chat logs so ops and support can monitor from the existing admin tools.
- Multi-region handling: region-gated rollout so only markets with a live WhatsApp sender participate, sentinel-number and cross-region skip rules, and a backfill endpoint for jobs that predate the feature.
- The dashboard side, coordinated through a scoped sub-agent: a per-event admin cell with four states (create, pending, ready with join link, failed) inside the existing event admin page.
- End-to-end investigation of the delivery edge cases — why one side sometimes didn't get an invite: region skips, empty phone fields, swallowed provider exceptions — plus a mapped follow-on roadmap of richer per-campaign-type group descriptions and slash-command reactive bots inside the free service window.

## Result

Shipped to production. Matched parties now land in a platform-provisioned WhatsApp group within seconds instead of exchanging numbers in chat, and those conversations mirror into the platform's own logs — turning the single biggest chat-abandonment complaint into a monitored, supportable channel.

**Stack:** Laravel, WhatsApp Cloud API, webhooks (HMAC), MySQL, Next.js, AntD, push notifications
