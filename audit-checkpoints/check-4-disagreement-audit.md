# Check 4 — Disagreement audit (+ Sethi power analysis)

**Idea:** BasketSuperHints v2 (accepted at ~73% novelty, 2026-11-28)
**Status: Awaiting Mark's internal data — no result yet**

## What this check is

v2 uses an LLM only where it is needed: a **disagreement gate**. Two simpler rankers are built first — one using only the LLM's semantic hints (the Zhu et al. approach), one using only computed household features (effective price, spoilage risk, and so on). The LLM is invoked only on the queries where those two rankers disagree.

This check asks whether that gate has anything to do. If the two rankers agree more than 90% of the time, or disagree only where both are right anyway, the gate is decorative and the LLM layer earns nothing a plain feature model cannot do.

## Why it matters

This is the test that decides whether the LLM layer earns its place. A gate can only act where the base ranker was already wrong (Sethi et al., arXiv:2611.21651 — the discordant-pair cap binds). If disagreement is rare or never wrong, the honest verdict is "household features suffice; LLM hints add little".

## The exact question it answers

Do the LLM hints and the computed hints actually disagree often enough — and on cases where one of them is wrong — for the LLM layer to do work a GBDT cannot?

## What internal data to use

- A **sampled query set** (same store × snapshot for both rankers), plus **human labels** on a labelled sample so we can tell which ranker was wrong.
- No table names are assumed here. Fill in the real tables when you run the check.

## Steps

1. **Build the two rankers** on the sampled query set:
   - (a) **Zhu-only** — semantic hints + small pointwise re-ranker, no computed features.
   - (b) **Household-features-only** — re-ranker + computed features including `effective_unit_price(h,d)`, `spoilage_risk(h,d)`, `consumable_fraction`, `days_needed`, `horizon_source`, no LLM hints.
2. **Find the disagreement slice.** A query-candidate set is in the disagreement slice if any of these hold:
   - **D1** — Zhu-only top-1 ≠ household-features-only top-1.
   - **D2** — Household flip (Check 3): top-1 differs between the slow household and the fast household on the same query / store / snapshot.
   - **D3** — Ambiguous superlative: two readings (e.g. "cheapest per oz" vs "cheapest per consumed oz") imply different top-1s.
   - **D4** — Bulk-perishable trap present: the cheapest-$/oz candidate has `spoilage_risk ≥ 0.5` while another candidate has `spoilage_risk < 0.2` and a lower effective unit price. (The 0.5 / 0.2 thresholds are priors, to confirm on pilot labels.)
3. **Power analysis:** count discordant-and-wrong pairs — where the two rankers disagree *and* at least one is wrong against human labels. Apply the Sethi bound: is that count large enough for a paired test to detect a gain? Report the **gate rate** (% of queries gated).
4. **Record** the gate rate, the discordant-pair count, and whether the learned gate recovers most of the oracle gain and beats blending.

## Confirm bar (pass)

Discordant-and-wrong pairs are numerous enough to power a paired test; the gate recovers most of the oracle gain and beats blending.

## Kill / narrow bar (fail)

- **Gate rate <10%** means a niche optimisation.
- **Gate rate >60%** means the gate is not saving cost and the design should be revisited.
- If disagreement is rare or never wrong, the LLM layer does no work the features cannot do — report "household features suffice; LLM hints add little" honestly.

## Status

**Awaiting Mark's internal data — no result yet.** No disagreement slice has been built and no gate rate has been measured.

## Mark's view (2026-12-09, voice call)

Mark noted that Walmart's ranking people usually talk about **L1 / L2 rankers** — first-stage vs second-stage ranking (a fast filter, then a careful re-rank). That is **not** the same split as check 4's two rankers: one that reads the words (LLM hints) vs one that reads the numbers (computed household features). Mark does not think Walmart has that word-vs-numbers split for baskets today. This is his judgement, not a measured result — the team can still confirm with data whether the two approaches would pick different items in practice. A plain-language explanation of this check, in English and Vietnamese with the milk example, is in `check-4-explained-vietnamese.md`.
