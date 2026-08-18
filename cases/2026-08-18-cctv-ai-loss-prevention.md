# A CCTV + AI loss-prevention design for a 40-store retail chain

*August 2026*

## The problem

A retail client operating 40+ mini-markets struggled with staff management: unreliable attendance, cash theft where checkouts bypassed the POS, and no practical way to monitor work across dozens of stores.

They wanted to know whether CCTV plus AI could actually solve it, or whether it was a pitch that falls apart on cost.

## What I built

This was solution design and a pitch package, not shipped software.

- Researched the open-source video-AI landscape — Frigate NVR as the leading local real-time detection platform, plus alternatives — and mapped each of the client's pain points to a feasible detection approach.
- Designed a two-stage detection funnel: cheap deterministic rules (zone and object events such as "cash drawer opened with no customer present") do the bulk filtering, and a vision LLM reviews only the survivors. That turns roughly 214 raw triggers into 3 AI-confirmed events a manager reviews in about 90 seconds.
- Defined the product surface: an HQ dashboard with KPIs and trends, per-store risk ranking and a live alert feed; a camera view with color-coded detection zones and rule-trigger chains; and a human review queue with AI confidence scores and confirm/dismiss/escalate actions.
- Produced three pitch-ready high-fidelity mockup screens on a shared design system in a dark security-SaaS aesthetic, iterated through a design-agent workflow.

## Result

A complete pitch package — research report, solution architecture, and a 3-screen product showcase — ready to present to the client, produced in roughly a day. The rules-first, LLM-second funnel keeps inference cost near zero while making the human review workload trivial.

**Stack:** Frigate NVR, open-source CV detectors, vision LLM review layer, rule-engine design, HTML/SVG prototyping
