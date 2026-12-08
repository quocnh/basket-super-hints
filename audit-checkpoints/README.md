# Audit checkpoints — BasketSuperHints v2 (Walmart internal audits)

**Idea:** BasketSuperHints v2, accepted at ~73% novelty on 2026-11-28.
**Rule: no modelling until all four checks have a recorded outcome.**

## The four checks

| # | Check | File | What it decides |
|---|---|---|---|
| 1 | Basket-shaped superlative query volume | [check-1-basket-query-volume.md](check-1-basket-query-volume.md) | Do shoppers actually search for "best basket / best weekly shop", or is that only a chat phrasing? Kill if volume ~0. |
| 2 | Internal duplication (S2SRec2 / Sparky / expiry-picking estate) | [check-2-internal-duplication.md](check-2-internal-duplication.md) | Does any Walmart team already run constrained basket selection? Kill as a "first system" claim if yes. |
| 3 | Household-flip rate (hazard-variance check) | [check-3-household-flip-rate.md](check-3-household-flip-rate.md) | Does the best-value answer actually change by household? Confirm if flip rate ≥15%; kill if ≈ 0. |
| 4 | Disagreement audit (+ Sethi power analysis) | [check-4-disagreement-audit.md](check-4-disagreement-audit.md) | Do the LLM hints and the computed hints disagree often enough, and where one is wrong, for the LLM layer to earn its place? Narrow if gate rate <10% or >60%. |

## Status

All four checks are **awaiting Mark's internal data — no result yet**. They need Mark's Walmart tables and internal contacts; they cannot be run from outside Walmart.

## Ground rules

- No Walmart table or system names are assumed anywhere in these files. Sources are `[your table: …]` placeholders — fill in the real table when you run the check.
- No lot-level expiry date is required for any check. The signal is pack-size × SKU shelf-life × household consumption rate.
- Whether order-history use for ranking personalisation is permitted, and whether it requires opt-in, is a Week 1 question for Mark / legal — do not assume it.
- Stop is still a live possibility: if basket volume is ~0, the hazard is a category constant, S2SRec2/Sparky already owns it, or the solver ties a GBDT top-k, report that honestly and stop v2 as a ranking claim.

## If all four pass

The novelty rubric moves from ~73% to ~82%. Only then does the gated 200-query pilot begin (50 `freshest` / 50 `best value per oz|lb` / 50 `longest-lasting` / 50 out-of-stock substitute, with 50 paired household counterfactuals).

## Source

These files are plain-language versions of `verification/v2-walmart-audit-run-sheet.md` in this repo, written for Mark to work through one check at a time with his internal data.
