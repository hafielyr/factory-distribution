# Distribution context for <product>

The weekly growth agent reads this file every run. The owner edits it; the agent never does. Facts here beat anything
the agent remembers or guesses.

## Product and offer

- **<Product>** (<domain>): what it is in one line.
- **Audience:** who it is for first.
- **Hook:** the free thing that gets people in.
- **Paid:** what people buy. Prices come only from `out/catalog.json` (or are written here).

## Calendar

| Event | Dates |
| --- | --- |
| <season, launch or deadline> | <dates> |

## Channels and budget

| Channel | Status | Notes |
| --- | --- | --- |
| <channel> | <live / planned> | <budget, rules> |

## Funnel

<step 1> → <step 2> → <step 3> → <paid>, with the column names from `out/metrics.md`. Say whether traffic-source
tracking exists yet.

## Link pattern

`https://<domain>/<path>?utm_source=<channel>&utm_medium=<medium>&utm_campaign=<week id>&utm_content=<asset id>`

## Asset mix

How many of each asset per week, and their limits.

## Judging

The minimum numbers behind a verdict, for example 30 conversions or 300 ad impressions.

## Voice and rules

- Language and tone of the assets.
- **Never:** claims, promises or names the product must not use.
