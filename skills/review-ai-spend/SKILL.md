---
name: review-ai-spend
description: Find the AI models a codebase calls and compare what each one costs at other providers. Use when someone asks to cut their AI API bill, review model costs in a project, or check whether they are overpaying for a model.
---

# Review AI spend in a project

Find which models the project calls, then compare their prices with the tools of this plugin's `inferencehub` server.

## 1. Find the models

Search the code and its config files for model names and provider base URLs. Record the model, the provider and the file for each one. Don't open `.env` files or other secret stores, and never print a key.

## 2. Send only model and provider names

The price tools need a model name, a provider name and, for an estimate, token, image or second counts. Don't put code, prompts, file names, keys or customer data in a tool call.

## 3. Compare

For each model, call `get_model_prices`. If it doesn't know the name used in the code, find the model with `search_models` first. Compare the current provider's price with the cheapest offers for the same model. If the person knows their monthly usage, call `estimate_cost` or work it out from the separate input and output prices. If they don't, give the price difference per 1 million tokens and don't guess a monthly saving.

If the current provider isn't among the offers, call `recent_price_changes` with the model, the provider and `days` set to 92 to see whether it stopped selling the model. If it did, say that first. Otherwise say that its price isn't listed. Don't fill in a price from memory.

Read each offer's `notes` for fees and conditions, and check `price_last_checked`. To compare data policies, call `list_providers` once instead of `get_provider` for each provider, because lookups have a daily limit. An empty value means unknown.

## 4. Report

Show a table with the model, where it's used, the current provider and price, the cheapest suitable offer, and the difference. Then list what could stop a switch:

- a different version or a quantized build of the model (look in `notes` and `model_id_at_provider`)
- a smaller context window, or an output limit, which the person should check with the provider
- data region, retention, or training on API data
- features the code relies on, such as tool calls or prompt caching, which the person should check with the provider

Suggest a different model only as a separate option, and say that its output quality needs testing. Don't change any code unless the person asks.
