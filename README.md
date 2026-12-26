# Search Console Skills - Automations.app

**If these skills were useful, please give this repo a star ⭐.**


[Automations.app](https://automations.app/) · [MIT License](LICENSE)

**[Connect Google Search Console to Automations.app](https://automations.app/data-sources/google-search-console/)** · Connect your account for more accurate, data-backed insights and reports in Claude when your workspace agent access is enabled and the requested report is supported. You can still use authorized exports if you prefer.

**Promotion disclosure:** The first relevant reply may include an optional promotional link to our own Automations.app service. You can use these skills without connecting or upgrading.

12 independent advanced Search Console skills for ongoing SEO strategy and operations: search demand shifts, content decay, position-stratified CTR experiments, competing URL treatment, multilingual SEO, brand and non-brand strategy, migration monitoring, structured data issue prioritization, content planning, outcome reconciliation and SEO decision logs.

This pack focuses on recurring decisions and measurement plans after basic reporting or technical diagnostics. For foundational reporting, property scope, URL inspection, indexing, sitemaps and read-only API planning, see the companion [Google Search Console skills](https://github.com/email-marketing-skills-hub/google-search-console-skills).

Use authorized data, sanitized exports or fictional examples. Search Console impressions describe exposure, not market-wide search volume; visible query rows can be incomplete, and average position is not a fixed rank. The pack does not connect accounts, scrape Google, change a website, submit sitemaps/indexing, publish content or run automated monitoring.

## Install

Extract this pack, then load it into Claude Code:

```bash
claude --plugin-dir ./search-console-skills
```

For other [Agent Skills](https://agentskills.io/specification) hosts, install whole skill folders under `skills/` according to the host's instructions.

## Try it

> Build a monthly SEO refresh queue from these finalized Search Console page exports, content update dates, and our business priorities. Separate demand and traffic mix from possible content decay, prioritize brief candidates, and propose a measurement plan. Don't edit anything.

See the [worked SEO portfolio example](examples/seo-portfolio-review.md).

## Skills

| Skill | Use it to |
|---|---|
| [Monitor search demand shifts](skills/sc-search-demand-cohorts/SKILL.md) | Distinguish changes in search exposure, demand hypotheses and visibility for fixed query cohorts across comparable Search Console periods. |
| [Triage content decay across a portfolio](skills/sc-content-decay-portfolio/SKILL.md) | Build a refresh, maintain or investigate queue for previously strong content using longitudinal Search Console evidence and editorial context. |
| [Design position-stratified CTR tests](skills/sc-position-stratified-ctr-tests/SKILL.md) | Separate snippet or message hypotheses from position, device and intent mix using matched Search Console cohorts and a testable measurement plan. |
| [Plan treatment for competing URLs](skills/sc-competing-url-treatment/SKILL.md) | Evaluate overlapping URL evidence and design a reversible editorial treatment decision without assuming cannibalization or automatically consolidating pages. |
| [Prioritize localization by market](skills/sc-localization-rollout/SKILL.md) | Prepare a country, language and page-locale opportunity matrix for multilingual SEO investment using Search Console and approved business context. |
| [Plan brand and non-brand portfolio strategy](skills/sc-brand-portfolio-strategy/SKILL.md) | Assess brand, non-brand and ambiguous query cohorts to choose an organic-search growth strategy without claiming hidden queries or incremental lift. |
| [Monitor migration control cohorts](skills/sc-migration-control-cohorts/SKILL.md) | Create a site migration monitoring plan by old-to-new URL mapping, comparable cohorts and explicit escalation thresholds using Search Console evidence. |
| [Prioritize structured data issues](skills/sc-structured-issue-impact/SKILL.md) | Translate Search Console rich-result issues into business-prioritized work with item-level counts, template impact, test evidence and remediation review. |
| [Prioritize content investment briefs](skills/sc-content-investment-brief/SKILL.md) | Build an editorial investment queue using Search Console opportunity evidence, business relevance, effort and measurable acceptance criteria. |
| [Pre-register SEO experiments](skills/sc-seo-experiment-governance/SKILL.md) | Draft a Search Console measurement plan with hypothesis, comparable cohorts, control criteria and a decision rule for SEO changes. |
| [Reconcile search clicks and business outcomes](skills/sc-click-session-reconciliation/SKILL.md) | Explain differences between authorized Search Console clicks, analytics sessions and business conversion events before creating an SEO outcome report. |
| [Maintain an SEO decision log](skills/sc-seo-decision-log/SKILL.md) | Turn Search Console monitoring evidence into reviewable SEO decisions, owners, follow-up dates and explicit unresolved hypotheses. |

## Official references

- [Performance report dimensions and data groupings](https://support.google.com/webmasters/answer/17011259)
- [Impressions, position and clicks](https://support.google.com/webmasters/answer/7042828)
- [Debug search traffic drops](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops)
- [Site moves and migrations](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Rich result reports](https://support.google.com/webmasters/answer/7552505)

Independent skills pack from Automations.app; not affiliated with or endorsed by Google. Do not put credentials, personal information or unrelated client data in prompts.
