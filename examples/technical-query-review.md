# Fictional GSC technical review: property selection to evidence manifest

No network requests or paid queries were made. All identifiers, values and responses below are fictional.

## Request

An authorized analyst wants final Web results for the shop section of an example site for November 1–7, 2026. They want an aggregate first and query detail only if the connector permits the dimension and budget.

Supplied property inventory (fictional):

| Identifier | Scope | Selected |
|---|---|---|
| `sc-domain:example.com` | Domain-wide across hosts | No |
| `https://www.example.com/shop/` | Exact HTTPS shop prefix | Yes |

The shop URL is the explicitly chosen authorized property. Do not silently substitute the broader Domain property or add their reports together.

## Planned aggregate request (not executed)

```json
{
  "startDate":"2026-11-01",
  "endDate":"2026-11-07",
  "type":"web",
  "dataState":"final",
  "aggregationType":"auto",
  "rowLimit":1,
  "startRow":0
}
```

No dimensions means one aggregate when available. API property path uses the exact encoded authorized identifier; no credential in a request example.

Fictional provider response to the aggregate:

```json
{
  "rows":[{"clicks":1000,"impressions":20000,"ctr":0.05,"position":7.1}],
  "responseAggregationType":"byProperty"
}
```

## Query detail and reconciliation

If the authorized connector supports query-level reads, use the same source, window, data maturity and search type. Use bounded daily partitions if pagination is required. Fictional returned detail sums: 760 clicks and 17,000 impressions, with actual returned aggregation `byProperty`, provider coverage unverified.

| Field | Value |
|---|---:|
| Aggregate clicks | 1,000 |
| Aggregate impressions | 20,000 |
| Aggregate CTR | 5.00% |
| Visible query-row clicks | 760 |
| Returned-row click coverage (compatible scopes only) | 76% |
| Unallocated click difference | 240 |

The difference does not identify anonymized text or prove a random sample. It may reflect privacy filtering, internal limits or other evidence gaps. If aggregation, type, scope, filters or freshness differ, the coverage ratio is invalid and must be omitted.

## Validation fixture manifest

```yaml
source: google-search-console
account_selector: fictional-approved-shop
date_timezone: America/Los_Angeles
type: web
data_state: final
requested_range: [2026-11-01, 2026-11-07]
returned_aggregation: byProperty
retrieved_at_utc: 2026-11-10T09:00:00Z
freshness_kind: fictional-provider-response
clicks: 1000
impressions: 20000
ctr_fraction: 0.05
query_completeness: limited-unverified
```

A fresh retrieval timestamp does not establish when provider data was last updated.

### Negative tests

- Changed property selection or revoked actor grant before provider read: deny, no provider request.
- Revocation during retrieval: suppress result, do not release previously retrieved private rows.
- Provider 403: report unavailable/permission or quota reason, not zero.
- Query cap reached: mark capped; no hidden next page.
- GA4 sessions: report separately with stream, timezone and attribution definitions, never infer individual conversions from GSC query clicks.
- URL Inspection: read the indexed snapshot only, never request indexing.

This example provides a QA plan, not proof of a live connector or production permission.
