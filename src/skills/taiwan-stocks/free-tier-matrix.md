# Free-tier access matrix

Every entry below was measured against the live API on 2026-07-21 by issuing the
request without credentials. Nothing here is inferred from documentation.

Base URL: `https://api.twmarketdata.com`

## The rule

Key-free access is scoped **per dataset**, not globally per ticker. There are
three tiers.

| Tier | Meaning |
| --- | --- |
| **Open** | No key, any ticker |
| **Sample** | No key, but only for the five sample tickers |
| **Key required** | Every request needs `X-API-Key` |

Sample tickers: `2330` `2317` `2454` `0050` `2603`

## Measured results

### Open — no key, any ticker

| Endpoint | Returns |
| --- | --- |
| `/v2/datasets/security-master?ticker=` | Security identity, market identity, coverage flags |
| `/v2/datasets/market-index` | Index level, daily change, turnover |
| `/v2/datasets/delisting` | TWSE terminated-listing list, 2001+ |
| `/v2/datasets/stock-delisting-lifecycle` | Delisting lifecycle events |
| `/v2/datasets` | Catalog of 85 datasets with row counts and freshness |
| `/v2/updates` | Which datasets have recent data |
| `/v2/coverage?symbol=` | Per-symbol coverage |
| `/v2/data-catalog/reconciliation` | Per-dataset reconciliation badges (58 datasets) |
| `/v2/data-catalog/reconciliation/{dataset}` | One dataset's reconciliation detail |
| `/v2/data-catalog/stats` | Row counts, distinct tickers, `data_as_of` per dataset |
| `/v2/product/catalog` | Release-readiness per dataset |

### Sample — no key, five tickers only

| Endpoint | Sixth ticker |
| --- | --- |
| `/v2/datasets/twse-daily-price?symbol=` | 401 `missing_api_key` |
| `/v2/datasets/tpex-daily-price?symbol=` | 401 `missing_api_key` |
| `/v2/datasets/monthly-revenue?symbol=` | 401 `missing_api_key` |

Verified both ways: all five sample tickers return 200 on these; `1101` and
`6806` return 401.

### Key required — 401 even for sample tickers

Measured directly: `institutional-flow`, `technical-indicators`,
`valuation-data`, `market-prices`, `financial-metrics`, `market-snapshot`,
`market-breadth`, `income-statement`.

Declared key-gated in the OpenAPI document but not probed:
`cash-flow-statement`, `balance-sheet`, `financials`.

Any dataset not listed on this page should be assumed key-required until
someone checks. That is the safe default, and an unlisted dataset that turns out
to be open costs nothing — the request still goes out.

## Source marker

Every request from this skill carries `source=ecosys/dexter` so the publisher
can count traffic from this integration.

Verified harmless on 2026-07-21: the API ignores unknown query parameters, the
response is byte-identical with and without it, and on `data`-shaped envelopes
it does not appear in `request_context.filters` — so it cannot be mistaken for a
data filter. It carries nothing about the user.

The header route is not available: `web_fetch` sends a fixed `User-Agent`, so a
UA-based marker cannot be set from a skill. The query parameter is the only
mechanism that works on both the `web_fetch` and `bash` paths.

## Authentication

Header only:

```
X-API-Key: sk_live_...
```

The key is **not** accepted as a query parameter. Verified: sending
`?x-api-key=...` or `?api_key=...` returns `missing_api_key`, while the same
value in the header returns `invalid_api_key` — proving the query form is not
read at all.

Consequence for this skill: `web_fetch` sends a fixed header set and cannot
attach `X-API-Key`, so keyed requests must go through `bash` + `curl`.

## Error contract

| Status | Body | Meaning |
| --- | --- | --- |
| 401 | `{"error": "missing_api_key", ...}` | No key sent, and this dataset/ticker is not key-free |
| 401 | `{"error": "invalid_api_key", ...}` | Key sent but unknown or revoked |
| 422 | validation error | A declared parameter had a bad value |

**There is no 402.** The published OpenAPI document declares 402 on zero
endpoints, and unauthenticated requests to key-gated datasets return 401. The
untested path is a valid-but-unentitled key, which needs live credentials to
exercise. If a 402 ever appears, pass its body through in full.

**Unknown query parameters are silently ignored** — the API returns 200 rather
than 422. So a misspelled or unsupported parameter looks like it worked. Do not
infer that a parameter is supported because the request succeeded.

## Response envelope shapes

Three shapes are in use. Read the right key.

**`rows` / `count`** — `twse-daily-price`, `tpex-daily-price`, `monthly-revenue`

```json
{
  "dataset": "twse_daily_price",
  "rows": [{"symbol": "2330", "date": "2026-07-17", "close": 2290.0, "...": "..."}],
  "count": 2,
  "data_as_of": "2026-07-17",
  "source_role": "official_twse",
  "lineage": {"provider": "TWSE", "official_source": ["official_twse"],
              "table": "normalized_twse_daily_prices", "not_investment_advice": true},
  "meta": {"last_trading_day": "2026-07-16", "market_status": [{"date": "...", "status": "open"}]}
}
```

`monthly-revenue` sends a shorter envelope: `dataset`, `rows`, `count` only.

**`items` / `row_count`** — `security-master`, `market-index`

Records contain nested objects (`security_identity`, `market_identity`,
`index_level`). `security-master` also carries a `survivorship_bias_warning`
stating the master is not point-in-time complete — surface it whenever using
that dataset for anything historical.

**`data` / `quality.row_count`** — `delisting`, `stock-delisting-lifecycle`

```json
{
  "dataset_id": "delisting",
  "request_context": {"scope": "twse_delisted_companies_only",
                      "coverage_type": "official_complete_list",
                      "filters": {"...": "..."},
                      "min_delist_date": "2026-03-27", "max_delist_date": "2026-06-23"},
  "quality": {"row_count": 2, "ticker_count": 2, "sensitive_fields_exposed": false},
  "lineage": {"source_families": ["TWSE_SUSPEND_LISTING"],
              "semantics": "TWSE 終止上市公司; complete official delisting list 2001+"},
  "error": null,
  "data": [{"delist_date": "2026-06-23", "ticker": "6806", "company_name": "森崴能源", "...": "..."}]
}
```

`request_context` reports the filters the server actually applied plus the
min/max dates it holds — useful for confirming a filter took effect.

Catalog endpoints name their list after themselves: `/v2/datasets` returns
`datasets`, `/v2/updates` returns `updates`, `/v2/data-catalog/reconciliation`
returns `reconciliation`, `/v2/data-catalog/stats` returns `stats`.

## Pagination

`limit` and `offset`. **`offset` is ignored on the key-free endpoints** —
`offset=3` returns the same records as `offset=0`. There is no cursor: no
`cursor` or `next_cursor` appears in any response or in the OpenAPI document.

Practical effect: raise `limit` to get more records. Do not build a paging loop
that assumes `offset` advances, and do not present page two as new data without
checking the first record differs.

## `as_of` and point-in-time

`as_of` is declared on exactly four endpoints — `income-statement`,
`cash-flow-statement`, `balance-sheet`, `financials` — all key-gated, so its
behaviour is unverified. On every other endpoint it is undeclared and silently
ignored.

Do not present point-in-time reconstruction as a capability.

`data_as_of` is a different field: it is the freshness date of the data
returned, and it is reliable. Quote it.

## Re-checking this matrix

Anything here can drift. To re-verify a tier, issue the request without
credentials and read the status:

```
curl -s -o /dev/null -w "%{http_code}\n" \
  "https://api.twmarketdata.com/v2/datasets/twse-daily-price?symbol=2330&limit=1&source=ecosys/dexter"
```

`200` means key-free for that dataset/ticker pair; `401` means it is not.
