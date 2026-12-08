# Check 2 — Internal duplication: S2SRec2 / Sparky / expiry-picking estate

**Idea:** BasketSuperHints v2 (accepted at ~73% novelty, 2026-11-28)
**Status: Awaiting Mark's internal data — no result yet**

## What this check is

v2 claims something new: picking a whole feasible basket as one constrained set (budget, spoilage, allergens), instead of ranking items one by one. But the closest prior work lives inside Walmart itself, so no literature search can settle this — only asking the teams who own those systems can.

The two systems to check are:

- **S2SRec2** — Walmart Global Tech, SIGIR eCom'25. Set-to-set basket completion: given part of a basket, it completes the set.
- **Sparky** — Walmart's occasion basket-building assistant, expanded 30 Oct 2026.

Also check whoever owns the **expiry-picking patent estate** (Walmart Apollo is the #1 filer there, with 24 families).

## Why it matters

If any Walmart team already runs constrained basket selection in production, v2 is not the "first system" — it becomes at most the "first published evaluation". That changes the paper's claim before a single word is written. This is the single most important internal check, because it is the one no outside search can close.

## The exact question it answers

Does any Walmart team already run constrained basket selection — the thing v2 claims is new?

## What internal data to use

No tables. This check is conversations: ask the owners of S2SRec2, the owners of Sparky, and the owner of the expiry-picking patent estate. Record **who was asked and when**.

## Steps

1. **Ask each owner** whether they already run, in production or in development, any of these four things:
   - (a) household-personalised value ranking
   - (b) disagreement-gated ranking
   - (c) a consumption-rate / repurchase-hazard model used in ranking
   - (d) constrained basket selection with budget + spoilage + allergen constraints
2. **Record** yes / no per team per item, with a one-line description of what they actually run if the answer is yes.

## Confirm bar (pass)

No duplicate found. Record who was asked and when.

## Kill bar (fail — as a "first system" claim)

Any of the four items already runs in production at Walmart. v2 then becomes "first published evaluation", not "first system" — adjust the claim before writing anything.

## Status

**Awaiting Mark's internal data — no result yet.** No team has been asked and no answers have been recorded.
