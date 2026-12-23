---
name: sc-search-demand-cohorts
description: "Distinguish changes in search exposure, demand hypotheses and visibility for fixed query cohorts across comparable Search Console periods."
---

# Monitor search demand shifts

Use authorized Search Console exports, preferably finalized Web data with query, date, device and country. Impressions are exposure on Google Search, not a complete measure of market demand.

## Workflow

1. Define a fixed set of queries visible in a baseline period, grouped by topic and intent. Keep emerging and disappearing visible queries in separate cohorts; missing rows are not confirmed zeros.
2. Compare equivalent weekday counts and, where data permits, the same season last year. Keep property, search type, country, device and filtering fixed.
3. Calculate clicks, impressions and weighted CTR by cohort. Compare shifts in average position only at matching grain; an averaged position is not a continuous rank history.
4. Cross-check demand hypotheses against supplied Google Trends or independent market evidence; compare relative interest, not raw volumes. If impressions fall while position/mix stays similar, label demand decline plausible, not proven.
5. Return cohort contribution, exposure/rank/CTR evidence, uncertainty and one next check per leading explanation.

## Example

An established query cohort loses 30% of impressions while its position bands remain broadly similar. A separate authorized Trends series also falls. This supports a demand hypothesis, but changes in search features and our eligibility still need checking.

## Check

Anonymized queries and export truncation can change visible cohort coverage. Reconcile against comparable property totals and state the residual instead of treating it as lost demand.
