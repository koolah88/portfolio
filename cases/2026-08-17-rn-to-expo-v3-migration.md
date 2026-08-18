# Porting a legacy bare React Native app to Expo with parallel AI workstreams

*August 2026*

## The problem

The consumer-facing mobile app sat on an aging bare React Native 0.74 codebase: brittle CocoaPods installs (a vendor SDK's CDN returning 403 mid-`pod install`), manual framework copies, and painful upgrades.

The open question was whether a wholesale move to Expo was realistic without freezing feature work on the shipping app.

## What I built

- Scoped the migration into a concrete plan, then executed the foundation as parallel AI workstreams: translations/i18n, theme, Redux slices, and shared components ported from the bare-RN app into a fresh Expo scaffold concurrently, with a verification workflow diffing feature coverage against the old app.
- Rebuilt the multi-region story natively in the new project: per-country Xcode schemes and info, region-specific branding with distinct logo marks per market, and a corrected cold-start sequence — the native splash now flows into a centered icon-only startup screen instead of a stretched full-bleed image.
- Scripted repeatable per-region device builds targeting TestFlight, and ran the new build through the automated UAT runner against staging rather than eyeballing it.
- Kept the legacy app shippable in parallel: consolidated stray branches back onto master, worked around the vendor SDK's broken CDN with a local binary source, and triaged archive dSYM warnings so releases weren't blocked.

## Result

A working Expo-based V3 with the foundation modules ported, region-aware builds, and correct branding — built in days rather than the quarter a manual port implied — while the legacy app kept releasing. The parallel-workstream pattern became the template for future large ports.

**Stack:** React Native, Expo, TypeScript, Redux, i18next, Xcode schemes, CocoaPods, TestFlight, AI agent workflows
