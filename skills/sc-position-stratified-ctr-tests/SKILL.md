---
name: sc-position-stratified-ctr-tests
description: "Separate snippet or message hypotheses from position, device and intent mix using matched Search Console cohorts and a testable measurement plan."
---

# Design position-stratified CTR tests

This is experiment planning after a potential CTR opportunity has been identified. Use compatible query–page rows from finalized periods and an internal reference cohort.

## Workflow

1. Define the candidate and comparison cohort at the same search type, country, device, intent, brand classification and comparable average-position ranges. Treat position bands as approximations, not exact ranks.
2. For each stratum calculate CTR as clicks / impressions. Establish a baseline expected CTR from comparable internal observations, not universal rank curves.
3. Compare baseline versus current with fixed baseline impression weights when enough matched strata exist. Distinguish change in stratum CTR from change in exposure mix. Keep unmatched rows separate.
4. Propose one specific snippet/title hypothesis, a measurement window after known deployment, minimum impressions, guardrails and a comparable holdout. Google may display a different title/snippet.
5. Return test plan and uncertainty; propose copy only if requested. Do not edit the site or guarantee uplift.

## Example

If two strata have equal baseline weights and CTR changes from 4%/2% to 3%/3%, the matched weighted CTR remains 3%. A property-wide drop can be driven by more low-CTR exposure, not necessarily worse snippets.

## Check

Don't average row CTRs or compare branded desktop queries to unbranded mobile queries without stratifying. No inference when data is sparse.
