---
name: sc-seo-experiment-governance
description: "Draft a Search Console measurement plan with hypothesis, comparable cohorts, control criteria and a decision rule for SEO changes."
---

# Pre-register SEO experiments

Use supplied proposed SEO changes and already authorized baseline data. Do not deploy changes. Search Console observational comparisons can support decisions but generally do not establish causal effects on their own.

## Workflow

1. State one intervention, exact affected URL cohort, proposed date, primary outcome, mechanism and potential confounders.
2. Select unaffected comparable control URLs or matched strata before seeing post-change results. Record seasonality/position/device/query mix and data completeness constraints.
3. Specify measurement windows, inclusion rules, minimum usable exposure, practical effect threshold and guardrails (e.g., qualified traffic or indexing health). Note how concurrent site changes will be handled.
4. Define an analysis plan using click/impression totals and weighted CTR at compatible grain. If using difference-in-differences, state parallel-trends and non-interference assumptions; do not present results as causal if not plausible.
5. Return pre-registration and decision criteria: continue, investigate, revert proposal or no conclusion. No automatic website action.

## Example

Test revised titles on a matched cohort, exclude migration pages, wait for finalized data and predefined minimum impressions. If clicks rise but the control rises similarly, avoid attributing the full increase to title changes.

## Check

Do not redefine outcomes, cohorts or thresholds after seeing results without clearly labeling the analysis exploratory.
