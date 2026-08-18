# Cutting a 15-message WhatsApp conversation down to one billable message

*August 2026*

## The problem

Meta starts charging per business message from 2026-10-01, but screen navigation and `data_exchange` calls *inside* a WhatsApp Flow are free. For an influencer-marketplace platform operating across SEA markets, a typical talent query conversation burned 6–15 chat messages, and the signup handoff alone cost 3–4 billable messages.

That was both a cost problem and a product problem: every extra step in the conversation leaked users.

## What I built

- Verified Meta's new pricing model against the official docs, then designed the whole self-service channel around the fact that in-Flow interactions are not metered.
- Built the full encrypted data-exchange chain: keyword trigger → Flow message → Meta's encrypted INIT → RSA/AES decryption service → HMAC-signed calls to the platform backend → screen payload re-encrypted (including the inverted-IV quirk) back to Meta.
- Merged two separate Flows (account query and registration) into one. The endpoint decides the entry screen: an existing account lands on a summary screen, an unknown number lands on signup and then goes straight into the summary. One billable message end to end.
- Closed a security hole in the old registration flow, where the phone number came from a hidden client-side form field the backend trusted. Rewrote it to derive the number server-side from the WhatsApp identity.
- Mapped the undocumented Flow routing rules by experiment — no direct two-way edges, but long cycles are allowed; terminal screens can't navigate back — added a reachable NOTICE screen for every error and empty state, and codified the rules into a reusable skill.
- Measured the round trip at 725–764 ms against Meta's ~3 s budget, and put the Flow JSON under version control. Previously all five production Flows existed only in Meta's console, a single point of failure.

## Result

Verified end to end on a real device. A 6–15 message conversation compressed to 1 billable message — roughly a 10x messaging-cost reduction on this flow once per-message billing starts — plus a signup path for talent that requires no app install.

**Stack:** Laravel, PHP, WhatsApp Cloud API, WhatsApp Flows (data_exchange), RSA/AES-GCM payload encryption, HMAC service auth
