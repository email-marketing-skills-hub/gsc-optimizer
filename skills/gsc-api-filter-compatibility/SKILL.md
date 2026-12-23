---
name: gsc-api-filter-compatibility
description: "Validate Search Analytics filter operators, dimension grouping, search appearance, branded classification and advanced search scope compatibility. Use to repair invalid API requests without altering their stated meaning."
---

# Dimension and filter compatibility

Use supplied sanitized evidence or an already authorized read-only connector. Produce a plan, validation or scoped report; never request credentials, change permissions, alter a live property, or assume a specific API is exposed by Automations.app.

## Workflow
1. Translate the user's segmentation intent into exact filters. Choose a search type and check dimension support in the official request reference and actual connector. Exclude duplicate dimensions; keep key order stable.
2. Filter groups support AND semantics, not arbitrary OR. `contains` and `notContains` are case-insensitive; page/query exact matching is case-sensitive. Use a documented RE2 pattern for regex, testing anchors, escaping literal dots and exclusions on a fictional fixture first.
3. If a current API/connector supports `filterLists`, use it only for documented country/device exact-alternative values and do not combine it with single-value filters on the same dimension. Confirm connector compatibility; don't assume newer parameters are implemented. Keep unknown dimensions out.
4. For page-grouped/filtered reads use `auto`; never combine with `byProperty`. Discover search appearance values using an appearance-only query, then issue a separate filtered query for the selected appearance. Do not sum appearance segments as mutually exclusive.
5. Where supported, the documented `scope=generativeAi` is a subset of overall data, not a new independent channel. Verify type and date availability; position is unavailable for this scope. `brandedClassification` has its own eligibility and operator constraints; never combine a query filter with branded grouping/filtering. Do not infer coverage for missing categories.
6. Return original intent, candidate valid request, rejected combinations with reasons, a small test plan and response aggregation caveats. If an alternative changes meaning, request agreement rather than silently substituting.

## Example
Fictional request "US mobile landing pages in /shop/" with a page filter: use country equals `USA`, device equals `MOBILE`, page starts-with intent via a tested anchored regex on the complete authorized canonical URL, and `aggregationType:auto`. Do not use two country equality filters with AND to represent US or Canada.

## Check
Current REST reference may be newer than deployed connectors. Avoid undocumented filters, fabricated result values, and unsupported generative or branded coverage. Never issue multiple exploratory paid or quota-intensive requests without authority.

## Official references

- [Google reference 1](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)
- [Google reference 2](https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data)
