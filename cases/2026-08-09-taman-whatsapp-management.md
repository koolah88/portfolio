# Scoping a WhatsApp-native micro-SaaS for residential communities

*August 2026*

## The problem

The idea was a deliberately dead-simple WhatsApp-based service for residential communities: collect monthly management fees and register visitors, priced as a micro-subscription per household, on a number that only ever replies rather than blasting marketing — which keeps ban risk low.

The open question wasn't technical. It was who to sell to first, and how to land the first pilots with near-zero budget.

## What I built

This was a product-scoping and go-to-market exercise, not a shipped product.

- Designed the product around WhatsApp's trust rules: a hybrid whatsapp-web.js and Cloud API setup, reply-only behavior to protect the number, and a deliberately tiny scope — fees and visitors, nothing else.
- Did the legal homework most competitors skip. Strata high-rises fall under statutory management law, with registered property managers acting as gatekeepers. Gated landed communities run on *voluntary* resident-association fees with no regulator — meaning a chairman can decide in days, and "who has paid" is an existential problem for them rather than a nice-to-have.
- Picked a landed-first go-to-market from that asymmetry, at roughly a third of incumbent pricing, with the incumbents mapped.
- Wrote a zero-ad first-month playbook: 40 target communities within a 45-minute radius, guardhouse envelope drops addressed to the association chairman, and a 90-second demo run inside the committee's own WhatsApp group where the chairman approves a mock receipt live, no laptop required.
- Structured the first pilot as a written trade: locked pilot pricing in exchange for a named quote, a testimonial, two referrals, and AGM speaking time.
- Flagged a cost-model landmine rather than papering over it: sources disagreed on WhatsApp service-message pricing ahead of a platform billing change, so the assumption was marked "verify against the official rate card before launch" instead of being baked into the model.
- Produced a one-page pitch with a designed visual identity.

## Result

A launch-ready niche product plan where segmentation, pricing, and channel were all derived from a regulatory asymmetry, plus bilingual outreach letters and a print-ready pitch one-pager.

**Stack:** WhatsApp Cloud API, whatsapp-web.js, market and regulatory research, GTM design, pitch design
