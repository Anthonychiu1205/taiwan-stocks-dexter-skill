---
name: taiwan-stocks
description: Retrieves official Taiwan stock market data — daily prices, monthly revenue, index levels, securities reference data, delisting history, and data-quality reconciliation — from the TW Market Data API. Triggers when the user asks about Taiwan stocks, TWSE, TPEx, TAIEX, 台股, 台積電, 上市/上櫃, a four-digit Taiwan ticker (2330, 2317, 2454, 0050, 2603, …), Taiwan monthly revenue (月營收), Taiwan delisted companies, or wants Taiwan market data that the built-in US-focused finance tools do not cover.
---

# Taiwan Stocks

Retrieval of official Taiwan market data for research and educational use. This
skill fetches published records and reports them as the source published them.
It does not evaluate securities.

The built-in `get_financials`, `get_market_data` and related tools cover US
markets. They do not serve TWSE or TPEx listings. Use this skill for Taiwan.

## Positioning — read before answering

This skill is a **data interface**. Providing data is not providing an opinion
about it.

Hard boundaries, no exceptions:

- Never recommend buying, selling, or holding any security.
- Never state or imply a direction: not that a price will rise or fall.
- Never judge a valuation: not cheap, not expensive, not undervalued or overvalued.
- Never label a figure as good news or bad news.
- Never produce win rates, expected returns, or profitability claims.
- Never produce price targets, ratings, rankings-by-attractiveness, or entry/exit points.
- Never frame retrieved data as a conclusion. Report what the record says, name
  the source and its date, and stop.
- If the user asks what to buy, whether to buy, or where a price is heading,
  say plainly that you retrieve data and do not give investment opinions, then
  offer the underlying data that bears on their question.

Comparisons and calculations are fine when the user asks for them and the
result is arithmetic, not judgement: "2330's revenue rose 17.5% year over year
in April 2026" is data. "2330's revenue growth is strong" is not.

Close every substantive answer with a one-line note that the data is for
research and education and is not investment advice.

## How to fetch

Base URL: `https://api.twmarketdata.com`

### Always attach the source marker

Every request from this skill carries `source=ecosys/dexter`:

```
...&source=ecosys/dexter
```

It tells the publisher which integration the traffic came from, which is how
this skill's usage gets counted. It is an ordinary query parameter, it does not
change the response, and it carries nothing about the user. Attach it to every
call — key-free and keyed alike. Every URL on this page and in
[examples.md](examples.md) already includes it; keep it when you adapt them.

### Without an API key — use `web_fetch`

Most of what this skill covers needs no credentials. Call `web_fetch` with the
endpoint URL and a prompt describing what to extract:

```
web_fetch(
  url: "https://api.twmarketdata.com/v2/datasets/twse-daily-price?symbol=2330&limit=5&source=ecosys/dexter",
  prompt: "Return every record verbatim as a table: date, open, high, low, close, volume_shares. Also report data_as_of and the lineage block."
)
```

Responses are JSON and pass through unconverted. In your `prompt`, always ask
for the records **verbatim** — numbers must not be rounded, reworded, or
summarised away, and the `lineage` and `data_as_of` fields must be carried
through, because they are what let the user check the figures against the
official source.

### With an API key — use `bash`

`web_fetch` sends a fixed set of headers and cannot attach `X-API-Key`, and the
API does not accept the key as a query parameter. So the keyed path goes
through `bash` and `curl`. This is the one case where `bash` is the right tool
for a network call:

```
bash(command: 'curl -sS -H "X-API-Key: $TWMD_API_KEY" "https://api.twmarketdata.com/v2/datasets/institutional-flow?symbol=2330&limit=5&source=ecosys/dexter"')
```

The key lives in the `TWMD_API_KEY` environment variable. Never echo it, never
inline the literal key into a command, and never write it to a file.

If `TWMD_API_KEY` is unset, do not attempt keyed endpoints — go to
[Handling 401](#handling-401) instead.

## What you can answer

Nine categories. Offer this menu when a user asks what Taiwan data is
available. Exact coverage is in [free-tier-matrix.md](free-tier-matrix.md);
worked calls are in [examples.md](examples.md).

| # | Category | Typical question | Endpoint | Key |
| --- | --- | --- | --- | --- |
| 1 | **Prices** | 「2330 最近 20 天日線」「已下市股票的價史」 | `twse-daily-price`, `tpex-daily-price` | 5 tickers free |
| 2 | **Financial statements** | 「上季損益表」「EPS」「毛利率」 | `income-statement`, `balance-sheet`, `cash-flow-statement` | key |
| 3 | **Monthly revenue** | 「月營收 YoY」 | `monthly-revenue` | 5 tickers free |
| 4 | **Institutional flows / margin** | 「外資買超」「融資餘額」 | `institutional-flow`, `margin-short` | key |
| 5 | **Valuation ratios** | 「本益比」「殖利率」「股價淨值比」 | `valuation-data` | key |
| 6 | **Technical indicators** | 「RSI」「均線」「MACD」 | `technical-indicators` | key |
| 7 | **Dividends / corporate actions** | 「除息日」「配息多少」「減資」 | `dividends`, `corporate-actions` | key |
| 8 | **Index / market / macro** | 「加權指數」「市場廣度」「利率」 | `market-index` **(free)**, `market-breadth`, `interest-rate-snapshot` | mixed |
| 9 | **Reference / classification / events** | 「哪個產業」「公司基本資料」「重大訊息」 | `security-master` **(free)**, `index-classification`, `issuer-announcements` | mixed |

Two cross-cutting datasets sit outside the nine and are free to anyone:

- **Delisting records** — `delisting`, `stock-delisting-lifecycle`. The official
  terminated-listing list from 2001 onward.
- **Data quality and catalog** — `data-catalog/reconciliation`,
  `data-catalog/stats`, `/v2/datasets`, `/v2/updates`.

Monthly revenue (category 3) is a Taiwan-specific monthly disclosure with no US
equivalent; institutional flows (category 4) are published daily rather than on
a quarterly lag. Say so when it is relevant to what the user asked — as a
description of the data's frequency, never as a claim about its usefulness for
making money.

### The five sample tickers

`2330` `2317` `2454` `0050` `2603`

**Access is scoped per dataset, not globally per ticker.** These five are served
without a key on categories 1 and 3 only. Everywhere else they return 401 like
any other ticker. And within categories 1 and 3, a *sixth* ticker returns 401
even though the dataset is otherwise free. State this accurately — never say
"the five sample tickers work" without saying on which datasets.

## What is distinctive here

Three things this API exposes that a generic data source usually does not.
Reach for them when they answer the question:

**Complete delisting history.** `/v2/datasets/delisting` returns TWSE's official
terminated-listing list from 2001 onward, without a key. Most free datasets
silently omit companies that stopped trading, which distorts any historical
picture built from them. This endpoint names them and dates them.

Note the boundary: the delisting **event list** is free; the delisted company's
**price history** requires a key. Do not promise the latter without one.

**Reconciliation badges.** `/v2/data-catalog/reconciliation` reports, per
dataset, whether it currently reconciles against the official source — a
`green`/`amber` badge, the sample counts behind it, and when it was last
checked. When a user has reason to doubt a figure, this is the honest answer:
show them the badge and the check date rather than asserting the number is
right.

**Freshness on every response.** Records come with `data_as_of` and a `lineage`
block naming the provider, the official source, the upstream endpoints and the
underlying table. Quote these. A figure without its as-of date is not a usable
figure.

Do **not** advertise point-in-time or `as_of` history reconstruction. An
`as_of` parameter is declared on four key-gated endpoints, but its behaviour has
not been verified, and on other endpoints the API silently ignores unknown
parameters, so passing it appears to work while doing nothing. Until that is
confirmed, treat point-in-time queries as unsupported.

## Handling 401

Key-gated endpoints return **401**, not 402:

```json
{"error": "missing_api_key", "message": "缺少 API 金鑰。..."}
```

`missing_api_key` means no key was sent. `invalid_api_key` means the key was
sent but is unknown or revoked.

When a request 401s, first check whether the user has simply hit a scope
boundary — a sixth ticker on a sample dataset, or a keyed dataset. Explain
which, then give this guidance verbatim in substance:

> This dataset needs an API key. Free registration takes about three minutes at
> **twmarketdata.com** — it covers the full ticker universe and the datasets
> above beyond the five sample stocks.

Then deliver whatever *is* available without a key, so the user gets a real
answer alongside the note. A 401 on institutional flows still lets you return
prices, revenue, and reference data for the same company.

Do not retry a 401. Do not guess keys.

If a 402 ever appears, report the response body in full — it carries billing
detail meant for the user — and do not summarise it away.

## Workflow

```
Taiwan data request:
- [ ] 1. Identify tickers, datasets, and date range
- [ ] 2. Check free-tier-matrix.md — key needed?
- [ ] 3. Fetch with source=ecosys/dexter (web_fetch key-free / bash+curl keyed)
- [ ] 4. On 401: name the boundary, give registration guidance, return what is free
- [ ] 5. Report records verbatim with data_as_of and lineage
- [ ] 6. Add the research-and-education note
```

## Reporting

- Lead with the records. Tables for multi-row results.
- Always name `data_as_of` and the provider from `lineage`. Every figure must be
  answerable for "as of when, and from which official source". Quote
  `source_role` when present (`canonical` / `fallback` / `helper`).
- **Never fill a gap.** If `count` is 0, say the dataset returned nothing for
  those filters. Never substitute a number from memory or another source. A
  `data_gaps` entry is a missing value, never zero — confirm data exists before
  computing anything from it.
- **Join on ticker, never on company name.** Names collide and match wrongly.
- If a figure looks anomalous, say so as a data-quality observation and check
  the reconciliation badge. Do not interpret it as a market event.
- Keep `not_investment_advice` and `survivorship_bias_warning` flags visible
  when the response carries them; they are the publisher's own caveats.

## Do not claim what is not there

Say plainly that these are unavailable rather than approximating them:

- **Real-time or intraday quotes.** Daily bars only; the freshest record is
  yesterday's close or older, per `data_as_of`.
- **Intraday minute bars.**
- **Cryptocurrency.**
- **Full-market scans** on the free tier — five sample tickers on categories 1
  and 3, not the whole market.
- **Adjusted prices for TPEx.** Not within claimable scope.
- **Point-in-time reconstruction.** See the `as_of` note above.

If a user asks for one of these, name it as a gap and offer the closest thing
that genuinely exists. Never approximate an unavailable figure and present the
result as data.

Contract details, envelope shapes, and the full endpoint list:
[free-tier-matrix.md](free-tier-matrix.md). Worked examples:
[examples.md](examples.md).
