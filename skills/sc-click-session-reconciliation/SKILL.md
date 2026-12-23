---
name: sc-click-session-reconciliation
description: "Explain differences between authorized Search Console clicks, analytics sessions and business conversion events before creating an SEO outcome report."
---

# Reconcile search clicks and business outcomes

Use supplied or already-authorized reports for each source. Never assume access to web analytics or conversion records, and do not join individual search users to identities.

## Workflow

1. Compare matching landing-page scope, date boundaries/timezone, search surface, campaign/source attribution and data completeness. Keep GSC clicks, sessions and conversions as distinct definitions.
2. Map URLs carefully: canonical reporting, redirects, parameter normalization and host variants can cause mismatch. Define transformation rules, duplicates and unknown mappings.
3. Diagnose differences from measurement consent, tagging, redirects, multiple clicks per session, attribution, timezones or incompatible date filters. Do not force one-to-one reconciliation.
4. Report aggregate differences by page cohort; where a compatible business metric is available, state its formula, source and attribution limitations. Do not infer revenue or conversions from clicks alone.
5. Return a reconciliation table, missing data and next validation steps.

## Example

Search Console reports 1,000 clicks and analytics reports 760 organic sessions for comparable-looking periods. This is a measurement difference, not automatically 240 lost visitors. Check timezone, attribution, tag coverage and landing-page mapping.

## Check

Avoid multiplying clicks by an assumed conversion rate to claim actual organic revenue. Use separately supplied authorized outcome data or label unavailable.
