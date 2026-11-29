# Improvement Summary — FreshSuperHints v1 → BasketSuperHints v2

**Date:** 2026-11-28
**For:** Mark, Data Scientist, Walmart
**v1:** FreshSuperHints — `discovery-agent/novel-extension.md` — double-check verdict NOVEL narrowly/borderline, **~55% confidence** (`verification-agent/double-check-summary.md`)
**v2:** BasketSuperHints — `discovery-agent/novel-extension-v2.md` — independent review verdict NOVEL narrowly, **~73% confidence** (`reviewer-agent/novel-extension-v2-review.md`)
**Target:** >80% — **not reached. Honest score: 73%.**

## v1 55% → v2 73%: what changed

v1 was a combination claim (Zhu hints + freshness + unit price + substitute ladder) that a GBDT could tie, because every leg was per-item arithmetic. v2 redesigns the claim around **three mechanisms that a pointwise GBDT cannot do**:

1. **The decision object changes: ranked list → feasible basket (set).** The LLM generates a slot structure + hard constraints (budget, allergen, total expected spoilage, no pantry duplicate); a solver, not a ranker, selects one item per slot. A GBDT scores items independently and cannot enforce set feasibility, complementarity, or a total spoilage budget.
2. **A latent parameter, not a feature: household consumption hazard.** Effective price per *consumed* ounce = unit price ÷ expected quantity the household will consume before expiry, with the household's consumption rate estimated by a survival/AFT model from repurchase intervals with censoring. This needs no lot expiry date — it sidesteps v1's SKU-vs-lot kill shot (loose produce has no expiry date; FSMA 204 unenforced until Jul 2028).
3. **Source selection, not blending: disagreement-gated LLM arbitration.** The LLM hint layer is invoked only where LLM and computed hints disagree (D1–D4: semantic vs computed top-1 differ; household flip; ambiguous superlative; bulk-perishable trap present), trained on the meta-label "which source's top-1 was kept/repurchased". Averaging disagreeing hints is the wrong operation; selection is the mechanism.

Demoted / dropped in v2 (honest record): single-item constrained optimisation — **blocked** by Momma et al. 2019; verified/abstaining hints — near-blocked by MACS + Zeng, kept as a guardrail layer only; counterfactual/causal hinting — parked (needs an RCT); session ledger — dropped (Sparky/Clementine already do occasion baskets); kept/return as a training reward — dropped (fresh returns are rare and reflect the picked lot, not the ranked SKU); kept only as a diagnostic metric.

## Rubric (5 × 20 = 100)

| Criterion | v2 score |
|---|---|
| No combination prior art | 18 / 20 |
| Mechanism novelty | 16 / 20 |
| Features-only GBDT cannot tie (decisive basket test) | 17 / 20 |
| Data plausibly exists / testable in 1–2 week audit | 13 / 20 |
| Internal duplication unlikely + basket query volume real | 9 / 20 |
| **Total** | **73 / 100** |

## Strongest threat remaining

**Internal duplication + unproven basket query volume — not a literature threat anymore.** Walmart's own S2SRec2 (SIGIR eCom'25, set-to-set basket completion) and Sparky (occasion basket-building, expanded 30 Oct 2026) may already own constrained basket selection, and "best basket / best weekly shop" may have ~0 volume in *search* logs (it may be a chat/assistant phrasing, not a search query). No literature search can close either risk — only the internal check and the log-volume test can.

Close second: **household-features-only (Arm 4) ties Full v2.** A GBDT handed the survival-derived effective-price feature could tie the full model on the per-item part. That is why the decisive test is the *basket* test (solver-over-GBDT vs GBDT-top-k on completion / waste / cost), with Arms 3 (global features-only) and 4 kept separate in the ablation.

## What would push it over 80%

All four cheap, days-scale tests passing — no modelling needed to find out:

1. **Disagreement audit + Sethi power analysis** — discordant-and-wrong pairs numerous enough to power a paired test; learned gate recovers most of oracle gain and beats blending.
2. **Basket-shaped superlative query volume real** in search logs (multi-item intent, not just chat phrasing).
3. **Hazard-variance check** — per-household-item repurchase hazard varies beyond a category constant, predicts repurchase/waste out of sample, and the paired household-flip rate is ≥20%.
4. **Internal check clears S2SRec2 / Sparky / expiry-picking estate** — no constrained basket superlative solver already runs.

If all four pass, the rubric moves to ~82% (criterion 5: 9 → ~16; criterion 4: 13 → ~15). If any fails, the score falls as specified in the v2 review §5 — and the fallback is the disagreement-gated behaviour × fresh fusion (~60–65%), not household-effective-price alone.

## Next step (updated audit or not)

**Yes — updated audit, but do the four cheap tests first.** The v1 1–2 week audit stands; v2 adds Checks B1–B5 + A1 (`verification-agent/v2-feasibility.md` §3): consumption-rate estimability (≥3 repeat orders / 90 days), household-size availability + **consent to use order history for ranking**, servings coverage, shelf-life variance decomposition *plus* across-household variance of effective price and the household-flip rate, kept/return density (diagnostic only), and the widened internal check (S2SRec2 owners + Sparky + expiry-picking estate owner). The 200-query pilot is gated on the audit, with 50 paired household counterfactuals (H-slow 1-person vs H-fast 5-person, same query×store×snapshot) as its core. **No modelling until the audit + pilot pass. Stop is still a live possibility** — if basket volume is ~0, or the hazard is a category constant, or S2SRec2/Sparky already owns it, or solver-over-GBDT ties GBDT-top-k.

## Files

- v2 idea: `discovery-agent/novel-extension-v2.md`
- v2 independent review: `reviewer-agent/novel-extension-v2-review.md`
- v2 working notes: `discovery-agent/v2-gap-hunter.md`, `reviewer-agent/v2-adversarial.md`, `verification-agent/v2-feasibility.md`
- v1 files untouched: `discovery-agent/novel-extension.md`, `reviewer-agent/novel-extension-review.md`, `verification-agent/double-check-summary.md`, `verification-agent/data-audit-brief.md`
