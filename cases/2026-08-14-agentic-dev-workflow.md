# Running a 4-repo product as an agentic engineering org

*August 2026*

## The problem

One person maintaining a multi-repo stack — a Laravel API, a Next.js dashboard, two React Native apps, and an MCP server — across 5 markets.

Ad-hoc AI coding sessions kept re-learning the codebase from scratch, reaching across repo boundaries they shouldn't touch, and shipping without consistent test or deploy discipline.

## What I built

- Codified the org into agent definitions: per-repo coding agents (backend, web, talent-mobile, biz-mobile) that halt and flag instead of editing sibling repos, a network agent scoped to DNS/CDN, and cross-repo sequencing rules — backend ships first, additive-only changes, clients parse defensively.
- A `uat-guard` agent that treats the human-maintained UAT spreadsheets as read-only source of truth: mapping code changes to test cases, generating new cases as CSV, and gating sign-off.
- A `uat-runner` agent that actually executes flows against staging — seeds deterministic data via API, drives the dashboard UI and the iOS simulator, verifies outcomes in the staging DB, then cleans up.
- Simulator input that doesn't hijack the machine: a JXA helper that dispatches tap/swipe events at iPhone-point coordinates, auto-discovers the simulator window, and restores the cursor afterwards. When the runner needed typing, I extended the helper rather than bypassing it.
- A config-driven deploy skill wrapping every environment (pre-flight, trigger, pipeline monitor, verify, log), plus safety hooks: PHP lint on edit, credential scrubbing from settings, and a workspace-map routing table.
- Ran the loop for real with a full mobile-suite UAT run against staging — roughly 150 cases planned, executed in phases with checkpoint reports — and folded the orchestration failures I hit (misjudging background-runner liveness, forbidden-input classifier hits) back into the skill rules.

## Result

Feature work now flows scope-check → repo-scoped agent → deploy gate → UAT → sign-off, with the human approving rather than executing. New sessions inherit the whole operating model from checked-in agent definitions instead of needing the stack re-explained each time.

**Stack:** Claude Code (agents/skills/hooks), GitLab CI, JXA/CGEvent macOS automation, iOS Simulator, Laravel, Next.js, React Native, MySQL
