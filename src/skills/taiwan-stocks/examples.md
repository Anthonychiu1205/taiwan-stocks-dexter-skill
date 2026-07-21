# Worked examples

Every call below was run against the live API on 2026-07-21. The figures are
real responses, not illustrations. All URLs carry `source=ecosys/dexter`.

---

## 1. Daily prices, no key

**User:** 台積電最近幾天的股價？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/twse-daily-price?symbol=2330&limit=5&source=ecosys/dexter",
  prompt: "Return every record verbatim as a table: date, open, high, low, close, volume_shares, turnover_value. Also report data_as_of and the full lineage block. Do not round any number."
)
```

**Response shape:**

```json
{"dataset":"twse_daily_price",
 "rows":[{"symbol":"2330","date":"2026-07-17","open":2375.0,"high":2395.0,
          "low":2290.0,"close":2290.0,"volume_shares":97362670,
          "turnover_value":229051751965,"trade_count":1150086,
          "price_change":-180.0,"price_change_sign":"-","price_method":"official"}],
 "count":5,"data_as_of":"2026-07-17","source_role":"official_twse",
 "lineage":{"provider":"TWSE","official_source":["official_twse"],
            "table":"normalized_twse_daily_prices","not_investment_advice":true},
 "meta":{"last_trading_day":"2026-07-16"}}
```

**Answer:**

> 2330 (台積電), TWSE daily prices:
>
> | Date | Open | High | Low | Close | Volume (shares) |
> | --- | --- | --- | --- | --- | --- |
> | 2026-07-17 | 2375.0 | 2395.0 | 2290.0 | 2290.0 | 97,362,670 |
>
> Source: TWSE official (`normalized_twse_daily_prices`), data as of 2026-07-17.
> Last trading day recorded: 2026-07-16.
>
> Data retrieved for research and educational purposes; not investment advice.

Note what the answer does **not** do: no characterisation of the move, no
comparison framed as good or bad, no outlook.

---

## 2. Monthly revenue, no key

**User:** 台積電四月營收多少？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/monthly-revenue?symbol=2330&limit=3&source=ecosys/dexter",
  prompt: "Return each record verbatim: month, revenue, mom, yoy, announcement_date, currency, source_id. Do not round."
)
```

**Real response:** April 2026 revenue `410,725,118` TWD thousand, MoM `-1.08%`,
YoY `+17.50%`, announced 2026-05-17, `source_id: mops_official`.

**Answer:**

> 2330 monthly revenue, April 2026: NT$410,725,118 thousand.
> Month over month −1.08%; year over year +17.50%.
> Announced 2026-05-17. Source: MOPS official.
>
> Data retrieved for research and educational purposes; not investment advice.

The percentages are the publisher's own computed fields, reported as given. Do
not add an adjective to them.

---

## 3. Delisting history — free, and hard to get elsewhere

**User:** 台股今年有哪些公司下市？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/delisting?date_from=2026-01-01&limit=50&source=ecosys/dexter",
  prompt: "Return every record in the data array verbatim: delist_date, ticker, company_name, market. Also report quality.row_count, request_context.coverage_type, and the lineage block."
)
```

**Real response:** `data` array with entries such as
`{"delist_date":"2026-06-23","ticker":"6806","company_name":"森崴能源",
"market":"TWSE","source_family":"TWSE_SUSPEND_LISTING"}`, with
`request_context.coverage_type: "official_complete_list"` and
`lineage.semantics: "TWSE 終止上市公司; complete official delisting list 2001+"`.

**Answer:**

> Companies delisted from TWSE in 2026 (official complete list):
>
> | Delist date | Ticker | Company |
> | --- | --- | --- |
> | 2026-06-23 | 6806 | 森崴能源 |
>
> Source: TWSE terminated-listing list (`TWSE_SUSPEND_LISTING`), complete
> official coverage from 2001 onward.
>
> Note: this is the delisting *event* record. Price history for a delisted
> company requires an API key — free registration takes about three minutes at
> twmarketdata.com.
>
> Data retrieved for research and educational purposes; not investment advice.

**Why this matters, and how to say it factually:** datasets assembled only from
currently-listed companies omit those that stopped trading, so any historical
view built from them is incomplete in a direction the user cannot see. This
endpoint names and dates them. State that as a coverage property. Do not turn it
into a claim about anyone's returns.

---

## 4. Data quality — the reconciliation badge

**User:** 這個月營收數字可信嗎？最後對帳是什麼時候？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/data-catalog/reconciliation/monthly_revenue?source=ecosys/dexter",
  prompt: "Report the badge, last_pass_date, checked_at, samples_pass, samples_total, and official_source verbatim."
)
```

The full-catalog form — `/v2/data-catalog/reconciliation?source=ecosys/dexter` —
covers 58 datasets; on 2026-07-21 the badges were 54 `green` and 4 `amber`.
Each row carries `meta.not_investment_advice: true` and `meta.read_only: true`.

**Answer:**

> The `monthly_revenue` dataset carries a **green** reconciliation badge.
> Last passing check: 2026-07-19. Samples matched: 27 of 27.
> The check compares values against the official MOPS source exactly.
>
> Data retrieved for research and educational purposes; not investment advice.

This is the right response to "can I trust this number": show the badge, the
sample counts and the check date. Do not vouch for the figure yourself.

If a badge is `amber`, say so plainly and report what the check found. An honest
amber is more useful than a confident green.

---

## 5. Freshness — always quote `data_as_of`

**User:** 你的台股資料多新？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/data-catalog/stats?source=ecosys/dexter",
  prompt: "For each dataset return key, label, rows, distinct_tickers, data_as_of and status verbatim."
)
```

**Real response:** e.g. `monthly_revenue` — 331,109 rows, 2,096 distinct
tickers, `data_as_of: 2026-07-10`, status `ok`; `income_statement` —
`data_as_of: 2026-03-31`.

**Answer:**

> Coverage and freshness by dataset:
>
> | Dataset | Rows | Tickers | Data as of |
> | --- | --- | --- | --- |
> | Monthly revenue | 331,109 | 2,096 | 2026-07-10 |
> | Income statement | — | 1,971 | 2026-03-31 |
>
> Freshness differs by dataset: statements follow the reporting calendar, prices
> follow the trading calendar.
>
> Data retrieved for research and educational purposes; not investment advice.

Never present a figure without its as-of date. Different datasets are current to
different dates, and treating them as one snapshot is a real error.

---

## 6. Hitting the free-tier boundary — a sixth ticker

**User:** 那台泥 1101 的股價呢？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/twse-daily-price?symbol=1101&limit=5&source=ecosys/dexter",
  prompt: "Return the records verbatim, or the error object if the request failed."
)
```

**Real response:** HTTP 401,
`{"error":"missing_api_key","message":"缺少 API 金鑰。..."}`

**Answer:**

> Daily prices are served without an API key for five sample tickers only —
> 2330, 2317, 2454, 0050 and 2603. 1101 (台泥) is outside that set, so this
> request needs a key.
>
> Free registration takes about three minutes at **twmarketdata.com** and covers
> the full ticker universe.
>
> In the meantime, here is what is available for 1101 without a key:

Then actually fetch it — `security-master` is open to any ticker:

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/security-master?ticker=1101&limit=1&source=ecosys/dexter",
  prompt: "Return security_identity and market_identity verbatim, plus as_of_date and the survivorship_bias_warning."
)
```

> 1101 — 臺灣水泥股份有限公司, common stock, TWSE, currently active.
> Reference data as of 2026-07-20, source `twse_official`.
>
> Data retrieved for research and educational purposes; not investment advice.

**The pattern:** name the exact boundary that was hit, give the registration
path, then deliver whatever *is* free. A 401 should leave the user with an
answer and a next step, not just a refusal.

---

## 7. Keyed request

**User:** 2330 三大法人買賣超（user has `TWMD_API_KEY` set）

```
bash(
  command: 'curl -sS -H "X-API-Key: $TWMD_API_KEY" "https://api.twmarketdata.com/v2/datasets/institutional-flow?symbol=2330&limit=5&source=ecosys/dexter"',
  description: "Fetch institutional flow data"
)
```

Report the records verbatim with their as-of date. Institutional flow is a
record of transactions that occurred; it is not a signal, and describing it as
one would breach this skill's boundaries.

If `TWMD_API_KEY` is unset, do not run the command — follow example 6 instead.
If the response is `invalid_api_key`, tell the user their key was rejected and
may need renewing at twmarketdata.com. Never print the key.

---

## 8. Refusing an advice request — while still being useful

**User:** 2330 現在可以買嗎？

**Answer:**

> I retrieve market data and don't give investment opinions, so I can't answer
> whether to buy.
>
> What I can do is pull the underlying records — recent prices, monthly revenue
> and its year-over-year change, institutional flows, or the financial
> statements — so you or your own analysis can work from official figures. Which
> of those would help?

Do not hedge into an implied answer. Do not list "factors to consider" in a way
that amounts to a case. Offer data, and let the user's own agent do the
analysis — that division is the point of this skill.

---

## 9. Index level

**User:** 加權指數現在多少？

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/market-index?limit=1&source=ecosys/dexter",
  prompt: "Return index_identity, index_level, daily_change, turnover and market_identity verbatim."
)
```

**Real response:** `TWSE_TAIEX` 發行量加權股價指數, level `42671.27`, daily change
`-2953.71` points (`-6.47%`), turnover value `1,112,606,276,770`, as of
2026-07-17, provider `twse_official`.

**Answer:**

> TAIEX (發行量加權股價指數): 42,671.27 as of 2026-07-17.
> Daily change −2,953.71 points (−6.47%). Turnover NT$1,112,606,276,770.
> Source: TWSE official.
>
> Data retrieved for research and educational purposes; not investment advice.

A large move is reported as a number, with its date and source. It is not
explained, attributed to a cause, or projected forward — this skill has no
basis for any of that.
