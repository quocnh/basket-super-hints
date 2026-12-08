# Check 1 — Basket-shaped superlative query volume

**Idea:** BasketSuperHints v2 (accepted at ~73% novelty, 2026-11-28)
**Status: Awaiting Mark's internal data — no result yet**

## What this check is

Before building anything, we need to know whether shoppers actually search the way this idea assumes. BasketSuperHints is about "best basket" searches — a shopper asking for the best set of items for one trip or one need, not a single product. Examples: "best weekly shop", "cheapest basket for taco night", "groceries for four under $40".

The question is simple: do those searches really happen in Walmart search, or is that only how people talk to a chat assistant? If almost nobody searches that way, the idea is an assistant feature, not a search paper.

## Why it matters

This is the weakest leg of the idea's novelty score (rubric criterion 5, currently 9/20). Everything else in v2 rests on there being real search volume for these multi-item superlative queries. If the volume is near zero, the whole ranking claim has nothing to rank.

## The exact question it answers

Do people actually search for "best basket / best weekly shop" — or is that only a chat/assistant phrasing with ~0 search volume?

## What internal data to use

- **Source:** `[your table: search query logs]` — grocery queries from the last **90 days**, with store and timestamp.
- No table names are assumed here. Fill in the real table when you run the check.

## Steps

1. **Count** the weekly volume of multi-item-intent superlatives: queries containing a superlative word — `best`, `cheapest`, `freshest`, `longest lasting` — **and** a basket / multi-item / occasion intent — `weekly shop`, `basket`, `for taco night`, `for four`, `under $40`, `restock`, `meals for the week`. Record the exact pattern list you used.
2. **Split** the counts by single-item vs multi-item intent, by department (produce / meat / dairy / bakery), and by head vs tail query.
3. **Record** the weekly volume, its share of all grocery superlative queries, and the head-query list (useful later for offline hint caching).

## Confirm bar (pass)

Real, non-trivial weekly volume of multi-item-intent superlatives in the search logs — enough to power an evaluation or an A/B test.

## Kill bar (fail)

Volume ~0 in the search logs. Then v2 is an assistant feature, not a search paper — re-scope or stop.

## Status

**Awaiting Mark's internal data — no result yet.** No volume has been counted and no table has been named.
