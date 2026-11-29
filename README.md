# BasketSuperHints

Feasible-basket, household-aware superlative search for fresh grocery.

This is the accepted v2 version of the hint-augmented re-ranking idea for
Walmart search. It is the best honest claim from the research so far.

## Status

- **Novelty: ~73% confidence, narrowly novel** — on a 5 × 20 rubric
  (no combination prior art 18, mechanism 16, features-only GBDT cannot tie
  17, data plausibly exists 13, internal duplication unlikely + basket
  volume real 9).
- **Did not reach the 80% target.** The remaining gap is empirical and
  internal, not bibliographic — it can only be closed by the four cheap
  internal audits in `verification/v2-walmart-audit-run-sheet.md`.
- **Audits approved 2026-11-28.** No modelling until all four checks have a
  recorded outcome.
- **If all four audits pass, the rubric moves to ~82%.**

## The idea in one paragraph

Instead of re-ranking single items for a superlative query such as
"best milk" or "best weekly shop", the decision object becomes a
**feasible basket (set)**. An LLM generates the slot structure and hard
constraints (budget, allergen, total expected spoilage, no pantry
duplicate); a solver, not a ranker, selects one item per slot, with a
feasibility certificate. Value is measured as **effective price per
consumed ounce** — unit price divided by the quantity the household is
expected to consume before expiry, estimated by a survival / AFT model
from repurchase intervals — so no lot-level expiry date is needed.
The LLM is invoked only on the **disagreement slice**, where LLM hints
and computed features disagree, trained on the meta-label of which
source's top-1 was kept / repurchased.

## Contents

- `discovery/novel-extension-v2.md` — the v2 idea, mechanisms, and design
- `review/novel-extension-v2-review.md` — independent novelty review,
  prior art, and the 73% rubric
- `verification/improvement-summary.md` — how v2 improved on v1 (~55%)
  and why it stopped at ~73%
- `verification/v2-walmart-audit-run-sheet.md` — the four approved
  internal audit checks, with exact steps and kill / confirm thresholds
- `verification/v2-feasibility.md` — feasibility working notes for v2,
  including the audit additions and pilot design

## What this is not

- Not v1 (FreshSuperHints, ~55%), v3 (CausalKeptHints, ~68%), or
  v4 (CausalBasketHints, ~71%). Those were honestly scored below v2 and
  are not included here.
- Not a claim that the audits have passed. They have not run yet.
- No Walmart internal data, table names, or proprietary data is in this
  repository. The audit sheet uses `[your table: …]` placeholders.

## Origin

The core hint-decomposition mechanism this builds on is Zhu, Vedula &
Malmasi, Amazon, IJCNLP-AACL 2025 — LLM decomposition of "best" into
specific attributes for re-ranking. BasketSuperHints is the
Walmart-specific, basket-level extension of that mechanism.
