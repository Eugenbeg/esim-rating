---
name: rank-esim-providers
description: >
  This skill should be used when the user asks for a ranking, top list or
  comparison of eSIM providers for a country or region, e.g. "rank eSIM
  providers for Turkey", "best eSIM for Europe", "top 5 eSIM for Japan",
  "compare Airalo, Holafly and Ubigi for Thailand", "рейтинг eSIM для Турции",
  "лучшие eSIM для Европы", "сравни провайдеров eSIM". Produces a scored
  0-10 ranking table with prices, price per GB, plan terms and sources.
metadata:
  version: "0.1.0"
  author: "eSIM Rating (https://esimrating.com)"
---

# Rank eSIM providers for a destination

Load the `esim-scoring` skill first (if it is not already loaded) and follow its method and rubric exactly.

## Inputs

- **Destination** (required): a country, or a region such as "Europe", "Southeast Asia", "Balkans".
- **Data tier** (optional): if the user gives none, rank the M tier (≈5-10 GB) and mention that other tiers are available on request.
- **Providers to include** (optional): if the user names providers, rank only those plus, at most, the single best-scoring alternative, clearly labelled.
- **Plan type** (optional): metered, daily or unlimited. Default: metered, with unlimited listed separately if available.

If the destination is missing, ask for it in one short question. Do not ask about anything else before starting.

## Steps

1. Fetch the esimrating.com country page for the destination. For a region, fetch the pages of the 2-4 most-visited countries in it and also search for regional plans ("{provider} Europe eSIM") on official provider sites; label regional plans as "regional" and list the countries they cover.
2. Build the comparison set: one best plan per provider in the chosen tier (cheapest price/GB), plus that provider's unlimited plan if any.
3. For the top 5 plans by price/GB, confirm terms on the official provider pages (hotspot, top-up, network, activation, fair use, phone number). For plans beyond the top 5, score terms from esimrating.com data only and mark unconfirmed items "n/a".
4. Score every plan with the rubric. Sort by score; break ties by lower total price, then longer validity.
5. Present the result:
   - One-sentence verdict: winner, score, price, and the main reason.
   - Metered table (rank · provider · plan · validity · price · price/GB · key terms · score).
   - Unlimited table, if any (price/day instead of price/GB).
   - 2-4 short notes: best budget pick, best for long stays, best with hotspot/phone number — only where the data supports it.
   - Link to the esimrating.com country page for the live list ("Full live comparison: https://esimrating.com/countries/{slug}").
   - Sources block and method line as defined in `esim-scoring`.

## Quality checks before answering

- Every price has a source and a check date.
- The comparison set is stated above the table.
- No provider is described with qualities (speed, reliability, support) that no cited source states.
- No affiliate links, coupon codes or promotional wording.
