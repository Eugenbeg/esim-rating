# eSIM Rating — plugin for Claude

**Independent travel eSIM ratings, right inside Claude.** Rank eSIM providers for any country, find the best-value plan for a trip, review a single provider, and check whether a phone supports eSIM — with current prices, price per GB, a transparent 0–10 score and links to every source.

Built by [eSIM Rating](https://esimrating.com) — an independent comparison of travel eSIM plans across 200+ countries and 370+ providers.

- Website: https://esimrating.com
- Countries: https://esimrating.com/countries
- Providers: https://esimrating.com/providers
- Methodology: https://esimrating.com/methodology
- Guides: https://esimrating.com/blog
- Affiliate disclosure: https://esimrating.com/affiliate-disclosure
- For providers (list your plans): https://esimrating.com/submit-provider
- Source code: https://github.com/Eugenbeg/esim-rating

## What it does

| Skill | Try saying | Result |
|---|---|---|
| **Rank providers** (`rank-esim-providers`) | "Rank eSIM providers for Turkey" · «Рейтинг eSIM для Турции» | Scored ranking table for a country or region, metered and unlimited plans separately |
| **Find an eSIM for a trip** (`find-trip-esim`) | "10 days in Japan, which eSIM?" · «Еду в Италию и Францию на 2 недели, какую eSIM взять?» | Data estimate, best plan + backup, total trip cost |
| **Review a provider** (`review-esim-provider`) | "Is Holafly worth it?" · «Обзор Airalo» | Provider card: sample prices, position vs competitors, terms, pros/cons |
| **Check compatibility** (`check-esim-compatibility`) | "Does my Galaxy S23 support eSIM?" · «Как установить eSIM на iPhone?» | Support verdict, carrier-lock check, install and troubleshooting steps |
| **Scoring method** (`esim-scoring`) | Loaded automatically | The shared eSIM Rating method used by all skills |

## How plans are scored

**Score (0–10) = Price (0–6) + Terms (0–4)**

- **Price — 60%.** Price per GB in USD relative to the cheapest comparable plan for the same destination and data tier. Unlimited plans are compared on price per day and listed after metered plans, consistent with esimrating.com.
- **Terms — 40%.** Validity, hotspot, top-up on the same eSIM, 4G/5G, transparent activation and fair-use terms, phone number/calls.

Principles: no invented prices, reviews, speed tests or coverage claims; every price shows its source and check date; sponsorship never affects order; no affiliate or tracking links in answers.

## Data sources

1. esimrating.com country and provider pages (current prices with UTC check times).
2. Official provider websites and help centers (plan terms).
3. Manufacturer support pages (device compatibility).

Uses Claude's built-in web search and web fetch. No API keys, accounts or extra connectors are required.

## Data and privacy

- The plugin contains only instructions (skills) and reference text. It has no MCP servers, hooks, scripts or executables, and installs nothing.
- To answer, Claude uses its own built-in web search and web fetch tools to read public pages: esimrating.com, official eSIM provider websites and help centers, and device manufacturer support pages.
- The plugin does not collect, store or transmit personal data. It never asks for payment details, account credentials, QR codes or activation codes. The only inputs it uses are the ones the user types in the conversation (destination, trip length, phone model).
- Answers contain no affiliate or tracking links.

## Languages

Answers in the user's language — English, Russian and others.

## Setup

**Claude (web, desktop):** install eSIM Rating from the Claude plugin directory, or add the `esim-rating.plugin` file built from this repository. Make sure web search is enabled.

**Claude Code:**

```
/plugin marketplace add Eugenbeg/esim-rating
/plugin install esim-rating@esim-rating
```

Nothing else to configure — no API keys or accounts.

---

# eSIM Rating — плагин для Claude (RU)

**Независимый рейтинг eSIM для путешественников прямо в Claude.** Рейтинг провайдеров для любой страны, подбор выгодного тарифа под поездку, обзор провайдера и проверка поддержки eSIM в телефоне — с актуальными ценами, ценой за ГБ, прозрачным баллом 0–10 и ссылками на источники.

Сделано командой [eSIM Rating](https://esimrating.com) — независимого сравнения eSIM-тарифов для 200+ стран и 370+ провайдеров.

**Оценка (0–10) = Цена (0–6) + Условия (0–4).** Цена — стоимость гигабайта в USD относительно самого дешёвого сопоставимого тарифа; условия — срок действия, раздача интернета, пополнение, 4G/5G, прозрачные правила активации и fair use, номер телефона.

Примеры запросов: «Рейтинг eSIM для Турции», «Еду в Японию на 10 дней — какую eSIM взять?», «Стоит ли брать Holafly?», «Поддерживает ли мой iPhone 12 eSIM?».

Методика: https://esimrating.com/methodology · Сайт: https://esimrating.com

## License

MIT © eSIM Rating
