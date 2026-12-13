# eSIM Rating scoring rubric

## 1. Price score (0-6 points)

| Plan type | Formula | Compared against |
|---|---|---|
| Metered (fixed GB) | `6 × (lowest price/GB in set ÷ plan price/GB)` | Other metered plans in the same data tier |
| Daily (X GB/day) | Same as metered, with `data_gb = daily_gb × days` | Metered plans of a similar total size; flag as "daily" |
| Unlimited | `6 × (lowest price/day in set ÷ plan price/day)` | Other unlimited plans only |

The cheapest plan in the set always gets 6.0. A plan twice as expensive per GB gets 3.0.

Data tiers for grouping: **S** ≈1-3 GB · **M** ≈5-10 GB · **L** ≈15-30 GB · **XL** 50 GB+ · **Unlimited**.

## 2. Terms score (0-4 points)

| Item | Points | How to award |
|---|---|---|
| Validity | up to 1.0 | Standalone ranking: ≥30 days = 1.0; 8-29 days = 0.5; ≤7 days = 0.25. Trip matching: covers the whole trip = 1.0; shorter than the trip = 0 (and flag that a top-up or second plan is needed). |
| Hotspot / tethering allowed | 0.75 | Only if the provider states it for this plan or destination. |
| Top-up on the same eSIM | 0.75 | Only if stated. |
| Network generation | up to 0.5 | 5G available = 0.5; 4G/LTE only = 0.25; not stated = 0. |
| Transparent terms | 0.5 | Award when the provider clearly states BOTH the activation rule (e.g. validity starts on first connection in the destination) AND, for unlimited/daily plans, the fair-use limit and speed after it. For metered plans, the activation rule alone is enough. |
| Phone number / calls / SMS | 0.5 | Plan includes a phone number or call/SMS allowance. |
| **Total** | **4.0** | |

Unknown = 0 points and "n/a" in the table. Never award points from memory.

## 3. Final score and labels

`Score = price + terms`, one decimal.

| Score | Label (EN) | Label (RU) |
|---|---|---|
| 8.5-10 | Excellent value | Отличная цена/условия |
| 7.0-8.4 | Good value | Хороший выбор |
| 5.0-6.9 | Fair | Средне |
| < 5.0 | Weak value | Невыгодно |

Ties: lower total price first, then longer validity.

## 4. Worked example

Comparison set: Japan, 10 GB, metered (prices from esimrating.com/countries/japan).

| Plan | Price | Price/GB | Price score | Terms (val/hot/top/net/transp/num) | Terms score | Score |
|---|---|---|---|---|---|---|
| A: 10 GB, 30 d | $10.99 | $1.10 | 6 × 1.10/1.10 = 6.0 | 1 / 0.75 / 0.75 / 0.25 / 0.5 / 0 | 3.25 | 9.3 |
| B: 10 GB, 7 d | $13.00 | $1.30 | 6 × 1.10/1.30 = 5.1 | 0.25 / 0.75 / 0.75 / 0.5 / 0.5 / 0 | 2.75 | 7.8 |

(Terms values here are illustrative; in real answers they must come from the provider's page.)

## 5. Bilingual table labels

| EN | RU |
|---|---|
| Rank | № |
| Provider | Провайдер |
| Plan | Тариф |
| Validity | Срок |
| Price | Цена |
| Price/GB | Цена за ГБ |
| Key terms | Условия |
| Score | Балл |
| Hotspot | Раздача (хотспот) |
| Top-up | Пополнение |
| Phone number | Номер телефона |
| Unlimited | Безлимит |
| Daily plan | Дневной лимит |
| Checked | Проверено |
| n/a | н/д |
