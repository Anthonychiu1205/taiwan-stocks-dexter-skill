# taiwan-stocks — a Taiwan market data skill for Dexter

Ask [Dexter](https://github.com/virattt/dexter) about Taiwan-listed companies
and get official TWSE and TPEx records back.

Dexter's built-in finance tools cover US markets. This skill adds Taiwan: daily
prices, monthly revenue, index levels, securities reference data, delisting
history, and per-dataset reconciliation badges — sourced from the
[TW Market Data](https://twmarketdata.com) API.

It is a **data interface**. It retrieves published records and reports them as
published. It does not evaluate securities, and it produces no recommendations,
forecasts, or directional views of any kind.

## Try it without registering

Five sample tickers are served with no API key and no signup:

```
2330 (台積電)   2317 (鴻海)   2454 (聯發科)   0050 (元大台灣50)   2603 (長榮)
```

Install the skill, then ask:

> 台積電最近五天的股價？

Real data comes back — no key, no configuration.

Some datasets are open to **any** ticker without a key, including company
reference data, index levels, the complete TWSE delisting list, and the data
catalog.

## What it answers

| | Question type | Key needed |
| --- | --- | --- |
| 1 | Daily prices, volume, turnover (TWSE) | Free for the five sample tickers |
| 2 | Daily prices (TPEx / OTC) | Free for the five sample tickers |
| 3 | Monthly revenue, MoM, YoY | Free for the five sample tickers |
| 4 | Company and security reference data | Free, any ticker |
| 5 | Index levels and turnover (TAIEX etc.) | Free, any index |
| 6 | Delisting events and lifecycle | Free, complete list from 2001 |
| 7 | Data quality badges, freshness, catalog | Free |
| 8 | Institutional flows, valuation, technicals | Key |
| 9 | Financial statements | Key |

Exact per-dataset coverage, measured against the live API:
[free-tier-matrix.md](src/skills/taiwan-stocks/free-tier-matrix.md).

## Three things you get here that are hard to get elsewhere

**The companies that are no longer listed.** `/v2/datasets/delisting` returns
TWSE's official terminated-listing record from 2001 onward, free. Datasets built
only from currently-listed companies leave these out, which makes any historical
view incomplete in a direction you cannot see from inside the data. (The
delisting *event* list is free; a delisted company's price history needs a key.)

**Whether the number reconciles.** `/v2/data-catalog/reconciliation` reports a
green/amber badge per dataset, the sample counts behind it, and when it was last
checked against the official source. When you want to know whether a figure can
be trusted, that is a better answer than someone asserting it is correct. On
2026-07-21, 54 of 58 datasets were green.

**When the data is from.** Every response carries `data_as_of` and a `lineage`
block naming the provider, official source, upstream endpoints and underlying
table. Freshness differs by dataset — statements follow the reporting calendar,
prices the trading calendar — and the skill is instructed to always say which
date a figure is current to.

## Getting a key

Free registration takes about three minutes at
**[twmarketdata.com](https://twmarketdata.com)**. It covers the full ticker
universe and the keyed datasets above.

Set it in your environment:

```bash
export TWMD_API_KEY="sk_live_..."
```

The skill picks it up from there and sends it as an `X-API-Key` header. The key
is never printed, inlined into a command, or written to a file.

## Install

Copy the skill directory into your Dexter project:

```bash
cp -r src/skills/taiwan-stocks /path/to/dexter/.dexter/skills/
```

Dexter discovers any directory containing a `SKILL.md` under `.dexter/skills/`
(project scope) and loads it by frontmatter `name` and `description`. No
registration step, no code changes.

```
src/skills/taiwan-stocks/
├── SKILL.md              # instructions, workflow, boundaries
├── free-tier-matrix.md   # measured access matrix, envelope shapes, error contract
└── examples.md           # nine worked examples against live responses
```

## Scope and limits

- **Data retrieval only.** The skill is instructed never to recommend buying,
  selling or holding, and never to state a direction.
  It does not produce win rates, price targets, ratings or entry/exit points.
  Analysis is your agent's job; supplying official data is this skill's.
- **Educational and research use.** Verify figures against the original sources
  before relying on them. Use of the underlying API is governed by TW Market
  Data's terms.
- **No point-in-time claims.** An `as_of` parameter exists on four key-gated
  endpoints but its behaviour is unverified, and elsewhere the API silently
  ignores unknown parameters. Point-in-time reconstruction is not presented as a
  capability until that is confirmed.
- **Not affiliated with Dexter.** This is an independent skill for it.

Requests carry `source=ecosys/dexter` so the publisher can count traffic from
this integration. It is an ordinary query parameter, it does not change the
response, and it carries nothing about you.

## License

MIT
