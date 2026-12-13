---
name: find-trip-esim
description: >
  This skill should be used when the user describes a trip and wants the right
  eSIM for it, e.g. "I'm going to Japan for 10 days, which eSIM should I buy",
  "eSIM for a two-week trip to Italy and France", "how much data do I need in
  Thailand", "еду в Турцию на неделю, какую eSIM взять", "подбери eSIM для
  поездки", "нужен интернет в путешествии по Европе". Estimates data needs,
  finds plans that cover the whole trip, scores them 0-10 and recommends the
  best option with a backup.
metadata:
  version: "1.0.1"
  author: "eSIM Rating"
---

# Find the best eSIM for a trip

Load the `esim-scoring` skill first (if it is not already loaded) and follow its method and rubric. In this skill, score validity in **trip-matching** mode (covers the whole trip = 1.0; shorter = 0 and flagged).

## Inputs

| Input | Required | Default if missing |
|---|---|---|
| Destination(s) | Yes | Ask |
| Trip length (days or dates) | Yes | Ask |
| Data usage | No | Estimate from the profile table below and state the assumption |
| Needs: hotspot, phone number/calls, 5G | No | Not required |
| Phone model | No | Offer the compatibility check at the end |
| Budget | No | None |

If destination or trip length is missing, ask for both in a single short question. Otherwise start immediately and state any assumptions at the top of the answer.

## Estimating data needs

| Profile | Typical use | Per day |
|---|---|---|
| Light | Maps, messengers, email | ≈0.5 GB |
| Moderate | + social media, photos, some video calls | ≈1 GB |
| Heavy | + video streaming, hotspot for a laptop | 2 GB+ |

`Needed GB = per-day × days`, rounded up to the next available plan size. Add ~20% headroom for trips over a week. If the result exceeds ~20-25 GB or the user streams heavily, also consider unlimited plans and compare on price per day.

## Steps

1. **Single country:** open the eSIM Rating comparison page for the destination. **Several countries:** open each country's page AND look for regional plans that cover all of them; compare "one regional plan" against "separate local plans" on total trip cost and convenience (one eSIM vs several).
2. Keep only plans that meet the data need (or allow top-up) and cover the trip length (or allow extension). Prefer one plan over stacked plans unless stacking is clearly cheaper — show both totals if so.
3. Confirm terms for the top 3-5 candidates on official provider pages, focusing on whatever the user said they need (hotspot, number, 5G).
4. Score with the rubric and sort.
5. Present:
   - **Recommendation** (one or two sentences): provider, plan, total cost for the trip, score, and why it fits.
   - **Backup option**: the next-best plan with a different trade-off (e.g. cheaper but no hotspot, or unlimited).
   - Table of the top 3-5 candidates with trip total cost added as a column.
   - Assumptions used (data profile, dates, currency rate).
   - Practical tips: buy and set up the eSIM over Wi-Fi before departure, activation timing per the provider's rule, keep the home SIM's roaming off to avoid charges.
   - The eSIM Rating comparison page(s) used, the sources block and the method line.
   - If the phone model is unknown, end with an offer to check eSIM compatibility.
