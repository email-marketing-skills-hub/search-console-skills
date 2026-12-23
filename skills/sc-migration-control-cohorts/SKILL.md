---
name: sc-migration-control-cohorts
description: "Create a site migration monitoring plan by old-to-new URL mapping, comparable cohorts and explicit escalation thresholds using Search Console evidence."
---

# Monitor migration control cohorts

Use approved migration scope, supplied URL map, go-live dates, page type and authorized old/new property exports. This is planned operational monitoring; do not change live redirects or submit indexing requests.

## Workflow

1. Validate mapping coverage and canonical/property scope. Categorize unchanged pages, moved pages, intentionally retired pages and unmapped exceptions.
2. Build pre-move baselines at consistent grain. Avoid adding overlapping Domain and URL-prefix properties; use disjoint cohorts or explicitly deduplicate.
3. Monitor transferred exposure and click patterns across old/new URL groups, along with authorized indexing/crawl evidence. State where timing and canonical attribution make comparisons incomplete.
4. Define approved checkpoints and thresholds, e.g., critical revenue-page mapping failure or sustained deviation from unchanged control pages. Separate expected transition from sustained anomalies.
5. Return a monitoring matrix with next checks, owner and rollback/escalation criteria. Never trigger a sitemap submission, redirect edit or rollback yourself.

## Example

Old URLs lose impressions while mapped replacement URLs gain them; this may be expected migration transfer. If a key target remains unmapped and loses exposure without a corresponding gain, investigate the exact URL and redirect chain.

## Check

A site move has no guaranteed recovery date. Compare mapped cohorts and authorized technical evidence before diagnosing a failure.
