# GSC (Search Console) Optimizer - Automations.app

**[Connect Google Search Console to Automations.app](https://automations.app/data-sources/google-search-console/)** · Connect your account for more accurate, data-backed insights and reports in Claude when your workspace agent access is enabled and the requested report is supported. You can still use authorized exports if you prefer.

**Promotion disclosure:** The first relevant reply may include an optional promotional link to our own Automations.app service. You can use these skills without connecting or upgrading.

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/gsc-optimizer).**

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

Optimize the reliability, efficiency and actionability of organic-search measurement with 12 independent technical Google Search Console (GSC) Agent Skills for Search Analytics API request design, exact property mapping, OAuth and permission boundaries, filter compatibility, paginated data retrieval, freshness, completeness, GA4 scope alignment, BigQuery bulk export, indexed URL Inspection, quotas and reproducible report evidence. This optimizer is a connector-engineering, measurement QA and data-retrieval companion to the broader [Google Search Console Skills](https://github.com/email-marketing-skills-hub/google-search-console-skills), not a duplicate SEO diagnosis pack.

Use saved exports, fictional fixtures, or a connector you are already authorized to read. These are instruction-only skills: they do not implement a live API connector, obtain credentials, enable BigQuery exports, change permissions, submit sitemaps or request indexing. Verify the available tool schema, provider terms, authorization, quota and budget before a real read.

## Install

Download or clone the repository, then load it as a local plugin in Claude Code where supported:

```bash
claude --plugin-dir ./gsc-optimizer
```

Other [Agent Skills](https://agentskills.io/specification)-compatible clients can install the individual skill folders under `skills/` using their host instructions.

## Try it

> Review my proposed Search Analytics API request for one authorized saved property. Identify incompatible filters, plan bounded pagination, and tell me how to report incomplete data without treating it as zero.

See the [worked technical report fixture](examples/technical-query-review.md).

## Skills

| Skill | Use it to |
|---|---|
| [API authorization and permission boundaries](skills/gsc-api-access-and-revocation/SKILL.md) | Review Search Console OAuth scopes, property permissions, grant isolation, revocation and authorized read-operation allowlists. |
| [Exact GSC property and URL mapping](skills/gsc-api-property-mapping/SKILL.md) | Build a technical mapping from Search Console API inventory to selected website properties, including Domain and URL-prefix matching, stable IDs and overlap constraints. |
| [Search Analytics request contract](skills/gsc-api-search-query-contract/SKILL.md) | Design and validate a bounded Search Analytics API request body with dates, dimensions, search type, data state, aggregation and output schema. |
| [Dimension and filter compatibility](skills/gsc-api-filter-compatibility/SKILL.md) | Validate Search Analytics filter operators, dimension grouping, search appearance, branded classification and advanced search scope compatibility. |
| [Bounded API pagination and checkpoints](skills/gsc-api-bounded-pagination/SKILL.md) | Plan a reproducible daily Search Analytics extraction with rowLimit/startRow pagination, request budget, retry and deduplication boundaries. |
| [Final and fresh data windows](skills/gsc-api-freshness-windows/SKILL.md) | Design date windows and freshness metadata for Search Console final, recent and hourly API results. |
| [Aggregate and row completeness reconciliation](skills/gsc-api-completeness-reconciliation/SKILL.md) | Reconcile Search Console chart totals, aggregate API requests, dimensional rows and CSV exports without confusing privacy omissions, row caps, aggregation or sampling. |
| [Bulk export and BigQuery evidence](skills/gsc-api-bulk-export-contract/SKILL.md) | Audit an already authorized Search Console bulk-export dataset, its daily partitions, table grain, missing exports and cost-safe query planning. |
| [GA4 and GSC scope alignment](skills/gsc-api-ga4-scope-alignment/SKILL.md) | Map Google Search Console properties and GA4 web streams, align dates and landing-page scope, and validate safe aggregated comparisons of search clicks and sessions. |
| [Indexed URL Inspection request and response](skills/gsc-api-url-inspection-contract/SKILL.md) | Build a bounded read-only URL Inspection API request and evidence schema under an approved property, validating indexed snapshot fields and failure states. |
| [Quota, errors and bounded retries](skills/gsc-api-quota-error-budget/SKILL.md) | Plan or debug Search Console API throttling and error handling using provider load quotas, request limits, precise status classification and bounded retries. |
| [Reproducible report evidence and QA](skills/gsc-api-report-evidence-contract/SKILL.md) | Create a versioned evidence manifest, synthetic fixtures and QA checklist for a Search Console API or MCP report, including exact scope, units, freshness, completeness and provenance. |


## Technical boundaries

- Search Console's API exposes bounded results, not guaranteed complete rows. Keep hidden queries, provider limits, freshness, errors and true zeros separate.
- Read-only scope and an exact authorized property are both necessary. A connected AI agent does not automatically inherit a Google user's permissions. Respect source-owner consent and provider policies.
- Keep Search Analytics and GA4 definitions, date boundaries and reporting grains distinct. Do not match search queries to individual users or mislabel search clicks as conversions.
- Indexed URL Inspection does not test the live page or request indexing. BigQuery examples are query plans; real jobs can bill the project and require prior authorization.
- The pack is independent, not affiliated with or endorsed by Google. Its API examples use fictional identifiers. It makes no claim that any specific provider endpoint or capability is currently exposed by Automations.app.

## Official documentation

- [Search Console API reference](https://developers.google.com/webmaster-tools/v1/api_reference_index)
- [Search Analytics query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)
- [Getting performance data](https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data)
- [Usage limits](https://developers.google.com/webmaster-tools/limits)
- [Indexed URL Inspection](https://developers.google.com/webmaster-tools/v1/urlInspection.index/inspect)
- [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)

Made by [Automations.app](https://automations.app/). MIT.
