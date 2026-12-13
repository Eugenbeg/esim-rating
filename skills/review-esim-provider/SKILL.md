---
name: review-esim-provider
description: >
  This skill should be used when the user asks about one specific eSIM
  provider or plan, e.g. "is Holafly worth it", "review Airalo", "what do you
  think of Ubigi's 20 GB plan for the US", "Skyalo eSIM pros and cons",
  "обзор Airalo", "стоит ли брать Holafly", "что скажешь про eSIM от
  Ubigi". Produces a sourced provider card with sample prices, price per GB,
  plan terms, a 0-10 score and an honest list of pros and cons.
metadata:
  version: "1.0.1"
  author: "eSIM Rating"
---

# Review a single eSIM provider or plan

Load the `esim-scoring` skill first (if it is not already loaded) and follow its method and rubric.

## Inputs

- **Provider** (required) and optionally a **specific plan** or **destination**.
- If no destination is given, review the provider using 3 sample destinations: the user's destination if known from the conversation; otherwise three popular ones where the provider has current prices on eSIM Rating (e.g. a European, an Asian and an American country).

## Steps

1. Open the provider's profile on eSIM Rating (search `eSIMRating {provider}`, or use the eSIM Rating provider list) and the provider's official website.
2. For each sample destination, open the eSIM Rating comparison page and find where this provider's best plan in the M tier (≈5-10 GB) ranks by price/GB among all providers listed there. Score it with the rubric against that country's comparison set.
3. From the official site and help center, collect plan terms: hotspot, top-up, network generation, activation rule, fair-use/throttling for unlimited plans, phone number/calls, refund policy, supported payment methods, app availability. Record only what is stated.
4. Present a provider card:
   - **Verdict** (two sentences): who this provider suits and its average score across the sample destinations.
   - **At a glance:** plan types offered (metered/daily/unlimited, regional/global), destinations covered (if stated), app, payment, refund policy.
   - **Price check table:** destination · plan · price · price/GB · position among providers on eSIM Rating (e.g. "2 of 6") · score.
   - **Terms:** hotspot, top-up, network, activation, fair use, phone number — each with "yes / no / n/a" and the source.
   - **Pros / cons:** 3-5 each, every item backed by the data above. No hearsay, no invented user reviews.
   - **Alternatives:** the top-scoring competitor in each sample destination, one line each.
   - The eSIM Rating provider profile used, the sources block and the method line.

## Rules

- If the user asks about a specific plan, score that plan and show where it stands against the best plan for the same destination and tier.
- If the provider has no current prices on eSIM Rating, say so, use the official site's prices with the date they were read, and compare against the eSIM Rating country page for context.
- Stay neutral: describe trade-offs, do not sell.
