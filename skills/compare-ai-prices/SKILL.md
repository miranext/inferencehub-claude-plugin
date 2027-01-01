---
name: compare-ai-prices
description: Compare prices for AI model APIs and cloud GPUs. Use when someone asks which provider sells a model for the least, what an AI job would cost, where to rent a GPU, or whether a price changed recently.
---

# Compare AI prices

Use the tools of this plugin's `inferencehub` server. They are read-only and need no account.

## Pick the tool

| Question | Tool |
|---|---|
| Who sells this model, and for how much? | `search_models` if the name is unclear, then `get_model_prices` |
| What is the cheapest model that fits? | `find_cheapest` with filters for context window, open weights or data region |
| How do these models compare? | `compare_models` (two to four models) |
| What would this job cost? | `estimate_cost` with tokens, images or seconds of video |
| Where can I rent this GPU? | `gpu_prices` |
| Which providers have a free tier or don't train on my data? | `list_providers` |
| Is this provider suitable? | `get_provider` |
| Did a price change? | `recent_price_changes` |

## Compare like with like

- **Text models:** prices are per 1 million tokens. The blended price assumes three input tokens for each output token. When the person's mix is different, work out the cost from the separate input and output prices. Name the version or variant of each offer, because one model can have several.
- **Image and video models:** compare at one resolution and say which one. Offers under `other_offers` aren't ranked, because their price isn't at that resolution.
- **GPUs:** compare the same variant and memory size, such as H100 SXM with H100 SXM. Keep on-demand, spot and reserved prices apart.

## Write the answer

1. Give the cheapest suitable offer first, with its price, unit and provider.
2. Add two or three alternatives when they differ in a way that matters, such as data region, retention or free tier. Price results don't include those facts, so look them up with `list_providers` or `get_provider`.
3. Read each offer's `notes` and mention top-up fees, peak-hour prices and routing conditions.
4. Give the date the price was last checked (`price_last_checked`). If there isn't one, say that the price may be older.
5. If an offer has `anomaly` or `big_price_move`, say that the price is unusual and link to the seller's page (`source_url`).
6. Only call a company verified if its status is `verified`.

If a model or GPU isn't found, say so. Don't fill in a price from memory.
