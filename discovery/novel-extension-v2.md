# Novel Extension v2 — BasketSuperHints: Household-Aware Superlative Baskets as Constrained Set Optimisation

**Date:** 2026-11-28
**For:** Mark, Data Scientist, Walmart
**Parent idea (ALREADY DONE — not claimed as novel):** Hint-Augmented Re-ranking for Superlative Queries, Zhu, Vedula & Malmasi, Amazon, IJCNLP-AACL 2025. Decomposes superlative queries ("best", "most popular") into structured attribute-value hints with an LLM, generated concurrently with retrieval, distilled to a lightweight re-ranker. +10.9 MAP / +5.9 MRR, 21k queries / 470k products. https://aclanthology.org/2025.ijcnlp-short.19.pdf — Code: https://github.com/yilunzhu/superhints (still a stub, 1 commit, README only, as of 2026-11-28)
**v1 (superseded as the claim, NOT deleted):** FreshSuperHints, `discovery-agent/novel-extension.md` — superlative hints for fresh grocery that are computed, time-bound and stock-bound (freshness remaining, unit price, substitute ladder). First review: NOVEL narrowly and conditionally. Double-check 2026-11-28: NOVEL narrowly/borderline, **~55% confidence**. See `reviewer-agent/novel-extension-review.md` and `verification-agent/double-check-summary.md`.
**v2 status:** a redesigned claim, built from three independent angles on 2026-11-28 — gap-hunter/designer (`discovery-agent/v2-gap-hunter.md`), adversarial prior-art checker (`reviewer-agent/v2-adversarial.md`), feasibility/data designer (`verification-agent/v2-feasibility.md`). **Independent v2 review verdict: NOVEL narrowly, ~73% confidence — below the 80% target.** See `reviewer-agent/novel-extension-v2-review.md` and `verification-agent/improvement-summary.md` for the rubric and what would push it over 80%.

## The v2 idea in one paragraph

**BasketSuperHints.** "Best" in grocery is usually a property of a *basket*, not an item: the best weekly shop, the best basket for taco night for four under $40, the best restock given what is already in the pantry. v2 reframes the superlative query as a **constrained set optimisation**: the LLM generates a *slot structure* (the jobs the basket must do — e.g. protein, vegetable, starch, plus a use-by horizon) and the *hard constraints* (budget cap, allergen/dietary exclusions, total expected spoilage, no duplicate of an item the household already holds), and a **solver — not a ranker — selects one item per slot**, maximising summed hint-scored utility subject to those constraints. Spoilage enters as a **set-level budget** (total expected wasted quantity across the basket), computed from pack sizes × remaining shelf life × a **household consumption hazard** (see §2). The output is a basket with a feasibility certificate (total cost, expected wasted quantity, earliest expiry in the basket) and, when infeasible, the *binding constraint* and the cheapest relaxation ("no basket under $30 meets the gluten-free + fresh-fish slots; $34 does"). Ranking quality is measured on basket-level outcomes (completion, cost, waste), not NDCG@10 alone.

## What changed from v1 — and why

| v1 weakness (double-check) | v2 response | Honest limit |
|---|---|---|
| **Computed-features-only suffices.** Unit price is division, stock is a boolean, freshness is subtraction — a GBDT could tie the LLM-hint model. | The decision object changes from a ranked list to a **feasible set**. A pointwise GBDT scores items independently; it cannot enforce that the *set* costs ≤ $X, represent complementarity / diminishing returns, avoid pantry duplicates, or guarantee feasibility. The GBDT becomes a component scorer *inside* the solver; the decisive test is solver-over-GBDT-scores vs GBDT-top-k on basket metrics. | A GBDT *handed* the household effective-price feature could tie on the per-item part (see §2). The GBDT defence lives in the set, not in the feature. If the evaluation is run on NDCG@10 instead of basket metrics, v2 collapses back to v1. |
| **Search ranks SKUs, freshness lives at lots.** Loose produce has no expiry date (USDA); FSMA 204 lot codes unenforced until Jul 2028. | v2 stops trying to rank lots. Its freshness signal is pack-size × SKU shelf-life × **household consumption rate** — all SKU- or household-level, no lot field needed for the ranking to move. Two identical packs differing only by lot age still cannot be distinguished; that remains a picking/FEFO problem, stated in the paper. | If shelf-life is a category constant *and* pack sizes do not vary, the freshness signal is still constant; only pack-size personalisation varies. Then narrow the claim to "household value", not "freshest". |
| Snapshot-bound evaluation is established IR practice; bulk-perishable trap is EPA/NIST guidance. | Neither is claimed as a contribution in v2. Snapshot-bound labelling is the evaluation *protocol*; the bulk-perishable trade-off is cited as prior art (EPA, NIST SP 1181). | — |
| Patent prospects do-not-pursue on any single leg; "first system" framing closed. | v2 claims **no patent on any single leg and no "first system"**. Paper (method + dataset + evaluation) is the vehicle. | — |
| Behaviour-learned hints (Candidate B) were a near-miss on Kaur/Dai GRPO. | Behaviour learning is used in its **dense** form only: basket/order history estimates the household consumption *rate* (days to finish a pack), not a kept/return reward. Fresh returns are rare, lagged, and reflect the picked lot, not the ranked SKU — kept/return is a diagnostic metric only. | Repurchase intervals conflate consumption with stockpiling, sharing, waste, seasonality and promos. The hazard-variance check (§5) must show the rate predicts repurchase/waste out of sample. |

## 1. The three mechanisms (all three must be present; none alone is v2)

### 1a. Set optimisation — the decision object (mechanism 1)

- The LLM's job is **constraint generation**: slots + hard constraints from the query and session/basket context. The solver's job is **feasibility** (greedy / Lagrangian set optimisation over hint-scored candidates per slot, not exact MIP at serving time). LLM proposes the optimisation problem; code solves it.
- This is not "rank then filter": filtering a top-k list cannot recover a feasible set once the top-k has double-counted substitutes as complements, blown the budget, or picked two items that spoil on the same day.
- Spoilage as a set-level budget: total expected wasted quantity = Σ over basket items of (pack quantity − expected consumption before expiry). A single item's spoilage risk is a feature; a basket's *total* spoilage load is a constraint no item-level model can express.
- Output: basket + feasibility certificate + binding constraint / cheapest relaxation when infeasible.

### 1b. Household consumption hazard — the latent parameter (mechanism 2)

For household `h`, SKU `d`, snapshot `t`:

```
days_needed(h, d)        = servings_per_pack(d) / daily_use(h, d)
days_available(d, t)     = days_to_expiry(d, t)          # SKU-level date or implied
consumable_fraction(h,d) = clip(days_available / days_needed, 0, 1)
effective_unit_price(h,d)= unit_price(d) / consumable_fraction(h,d)   # $ per consumed unit
spoilage_risk(h,d)       = 1 - consumable_fraction(h,d)
```

- `daily_use(h, d)` is a **latent per-(household, item/category) hazard**, estimated by a **survival / accelerated-failure-time (AFT) model from repurchase intervals with censoring** (a household that has not yet repurchased may still do so; one that never repurchases may have wasted the item or switched). Sources, in priority order: (1) behaviour-estimated from basket/order history — median over last 3–6 repeat orders, shrunk ≥50% toward the department mean when n < 3; (2) household-size tier, if size is known and consent covers it; (3) department default (v1 priors: produce 4d, dairy 7d, meat 3d, to be fitted). Always carry `horizon_source ∈ {behaviour_estimated, household_size_tier, department_default}` as a first-class feature.
- The hint is not a number but a distribution: effective $/oz-eaten with an uncertainty interval and P(waste > 30%). A bulk pack cheapest per ounce but with a 40% chance of spoiling before this household finishes it is *not* best value for that household, while the same pack *is* best value for a larger / faster-consuming household.
- **Why this is an estimand, not a feature:** effective price per *consumed* ounce is a counterfactual quantity — expected consumption under a pack size the household has not bought is never observed for that household-item; it is identified by the survival model + shelf life, not by a ranking label. Purchase-labelled rankers optimise the wrong objective (they reward buying the bulk pack); this optimises consumed value and waste.
- **Privacy / consent (flag, do not assume):** household consumption estimation uses order history. Whether that use is permitted for ranking personalisation, and whether it requires opt-in, is a Week 1 audit question for Mark / legal. If consent does not cover it, the behaviour-estimated slice is limited to whatever is permitted.

### 1c. Disagreement-gated LLM arbitration — the source-selection policy (mechanism 3)

- The LLM hint layer (Zhu semantic hints + superlative interpretation: which unit, which trade-off — per-oz vs per-serving vs per-usable-lb after trim/waste; "ripe now" vs "ripe in days") is invoked **only on the disagreement slice**, defined (pre-registered) as any of:
  - **D1** — semantic vs computed top-1 differ (Zhu-only top-1 ≠ household-features-only top-1);
  - **D2** — household flip: household-features-only top-1 for H-slow (1-person, 25th-percentile rate) ≠ top-1 for H-fast (5-person, 75th-percentile) on the *same* query, store and snapshot (paired counterfactual);
  - **D3** — ambiguous superlative: teacher interpretation confidence low, or two readings ("cheapest per oz" vs "cheapest per consumed oz") imply different top-1s;
  - **D4** — bulk-perishable trap present: cheapest-$/oz candidate has `spoilage_risk(h,d) ≥ 0.5` while another has `spoilage_risk < 0.2` and lower effective unit price. (Thresholds are priors, to confirm on pilot labels.)
- Elsewhere the computed-features ranker decides. The gate is trained on a meta-label — "which source's top-1 was kept/repurchased on held-out sessions" — not on ranking labels, with doubly-robust / IPW debiasing for position, price, promo and stock exposure, so "best" does not collapse to "what we already ranked top and therefore sold".
- **Why selection, not blending:** averaging two disagreeing hint sets produces a hint set neither source endorses (e.g. "premium brand + cheapest per oz"). Disagreement is a property of the query and the two models, not of any item — a GBDT cannot learn from it.
- Gate rate (% of queries gated) is a reported metric: <10% means a niche optimisation; >60% means the gate is not saving cost.

### 1d. What is *not* the mechanism (dropped or demoted)

- **Superlative-as-constrained-optimisation for single items: BLOCKED, dropped as a standalone claim.** Momma et al., Amazon, SIGIR eCom 2019 / WWW 2020 (Augmented Lagrangian constrained ranking in LambdaMART) already do "best subject to constraints". It survives only as the *serving rule inside the solver* (§3), not as novelty.
- **Verified / abstaining hints: demoted to a guardrail layer, not a paper claim.** MACS (Huang et al., arXiv:2608.14068, Aug 2026) + Zeng et al. (arXiv:2503.04830, Mar 2025) already own deterministic verification + relaxation + cited grounding. In v2, every surfaced hint carries provenance (`value, source_field, source_level, snapshot_ts, store_id`); the verifier recomputes unit price / days-to-expiry / stock from the live snapshot; on mismatch the claim is dropped or corrected. Abstention rule: if `expiry_source_level ∈ {category_constant_only, missing}` and the query is a `freshest` query, no freshness claim is surfaced; if `horizon_source = department_default`, the effective price is not presented as personalised.
- **Counterfactual / causal hinting: parked.** Perturbing a feature and watching the rank flip is post-hoc sensitivity analysis with no causal identification from observational logs (a GBDT does the same for free). It needs an RCT / online experiment as a precondition, not a 1–2 week audit. The counterfactual *certificate* survives only inside the solver output ("X is best unless lot Y's remaining life is < 2 days, in which case Z wins") — computed by re-solving under perturbations, not generated as text.
- **Session ledger (Candidate C as written): dropped.** Sparky (occasion-based shopping, Jun 2025; expanded 30 Oct 2026), Instacart Clementine and Shipt "Ask Shipt" (both 9 Sep 2026) already do occasion/basket building in chat. v2 takes only the basket-implied burn rate (current basket contents imply a burn rate) as a tie-breaker inside the disagreement slice — and only if the pilot has basket context joined to queries.

## 2. How v2 differs from Zhu et al. 2025

| Zhu 2025 | BasketSuperHints v2 |
|---|---|
| Decision object: ranked list of items | Decision object: **feasible basket (set)** |
| Hints: LLM-generated brand/feature strings, generated offline once | Hints: per-slot constraints + household-personalised computed hints (effective price per consumed oz, spoilage risk) + disagreement-gated semantic interpretation |
| Labels: global per query–product pair (Relevant-and-Best / Relevant-but-not-Best / Irrelevant) | Labels: (query, store, snapshot, candidate, **household profile**) + basket-level labels (completed basket, cost vs budget, expected waste, slot coverage) |
| Assumes a static catalog | Assumes stock-outs and expiry are the normal case; solver re-solves under the live snapshot |
| "Best" is a property of an item for a query | "Best" is a property of a **basket for a household**, under a budget and a spoilage budget |

## 3. Serving rule (constrained optimisation, stated plainly — formulation, not the claim)

```
Rank / solve by re-ranker score s(q, d, h), subject to:
  HARD (never relaxed): allergen/dietary compatible (catalog tags only);
                        not expired at serving time; substitute is a catalog SKU.
  SOFT, relaxed in order (logged per query):
    1. in-stock at this store;  2. days_to_expiry >= days_needed(h,d);
    3. effective_unit_price(h,d) <= 1.5x cheapest effective price in set;
    4. total basket spoilage <= spoilage budget;  5. total basket cost <= budget.
  If no candidate satisfies all soft constraints, relax in that order and label
  the stage reached. Never surface an OOS or expiring item as purchasable top-1.
```

## 4. Closest prior art for v2 (each leg narrowed; the combination is unoccupied)

- **S2SRec2, Walmart Global Tech, SIGIR eCom'25** — "Set-to-Set Recommendation for Basket Completion with Recipe", arXiv:2507.09101 (12 Jul 2025), https://arxiv.org/abs/2507.09101 — set-to-set basket completion with a Set Transformer, recipe knowledge, basket completeness prediction. *Closest on set structure, and inside Walmart — internal-duplication check required.* Gap: recommendation/completion, not superlative search; no budget/spoilage/pantry constraints, no LLM hint decomposition, no "best basket" query semantics.
- **StoBasket, arXiv:2610.22768, Oct 2026** — joint stochastic basket editing, upsell + cross-sell coupled, +10.2% of attainable margin on Instacart. https://arxiv.org/html/2610.22768v1 — Gap: margin objective, not a superlative query; no "best" semantics, no hints, no freshness/spoilage, no search ranking. Sets the bar: v2 must show the *superlative* objective changes the basket, not just the margin objective.
- **DualAgent-Rec, arXiv:2601.19121, Jan 2026** — LLM-orchestrated constrained multi-objective recommendation, 100% constraint satisfaction, Pareto hypervolume +4–6%. https://arxiv.org/abs/2601.19121 — Gap: constraints are seller fairness / coverage / new-item exposure, not budget/spoilage/pantry; recommendation, not superlative search; no basket/set semantics.
- **Kekuda et al., arXiv:2608.28393, Aug 2026** — "Timing-Aware Repurchase Prediction", single AFT survival model replacing three per-horizon binary classifiers on a major grocery platform. https://arxiv.org/abs/2608.28393 — *Closest on the estimator.* Gap: repurchase *timing* for recommendation surfaces, not price, not superlative search, no spoilage/waste, no effective price, no hint decomposition. Note authors include Walmart-affiliated researchers — internal-proximity check needed.
- **Kaur et al., Amazon, USRW 2026, "From Clicks to Carts" (IDLQR)** — teacher→student→GRPO, ATC > click, +7.9% MAP@1. https://usrw-workshop.github.io/2026/papers/88-from-clicks-to-carts-reinforcement-learning-for-intent-driven-personalized-product-search-in-e-commerce.pdf — Gap: general queries, free-text rewrites (not structured hints), stops at add-to-cart, no gate, no disagreement, no freshness.
- **Dai et al., JD.com/Tsinghua, ICDE 2026, arXiv:2603.02555** — GRPO query rewriting optimised for purchase conversion, deployed Aug 2025. https://arxiv.org/html/2603.02555v1 — Same gaps as Kaur, plus no superlative scope.
- **EvidentialRAG, arXiv:2607.10491, Jul 2026** — Dempster–Shafer conflict → direct / conflict-aware / abstain routing. https://arxiv.org/abs/2607.10491v1 — Closest *disagreement-gated* mechanism. Gap: QA/RAG, disagreement between retrieved passages, not between LLM and computed hints; no superlatives, no freshness.
- **Sethi, arXiv:2611.21651, Oct 2026, "Consistency Is Not Correction"** — a gate can only act where the base was already wrong; discordant-pair cap binds. https://arxiv.org/abs/2611.21651v1 — Methodological bound on the gate: the discordant-and-wrong count must be large enough for a paired test to detect a gain. The disagreement audit must pass this power analysis before building.
- **Smart Cart, Jagtap et al., Nov 2026** — expiry-risk score trading spoilage against consumption, pantry-side, synthetic evaluation only. https://www.academia.edu/181200857/Smart_Cart_An_AI_Assisted_Household_Pantry_Management_Framework_with_Expiry_Aware_Waste_Reduction_and_Customer_Approved_Retailer_Integration — Gap: pantry-side framework, no field study, no search / superlative / unit-price ranking. Closest statement of the *idea* — which is why v2 must be evaluated on real repurchase data, not simulation.
- **Momma et al., Amazon, SIGIR eCom 2019 / WWW 2020** — constrained ranking via Augmented Lagrangian in LambdaMART. https://cdn.amazon.science/3b/6b/a6ba5edd4237b1bbbf94f07e7beb/scipub-1378.pdf — Blocks single-item constrained optimisation as a claim (see §1d).
- **MACS, arXiv:2608.14068, Aug 2026; Zeng et al., arXiv:2503.04830, Mar 2025** — deterministic verification + progressive relaxation (87.1% pass); cited grounding (+13.83%). https://arxiv.org/abs/2608.14068 ; https://arxiv.org/abs/2503.04830v1 — Own the verification halves; v2 uses them as a guardrail only.
- **Cao et al., Walmart, arXiv:2608.30333, Aug 2026** — next-basket repurchase features (cadence/frequency/recency); LLM scores lose to supervised rankers. https://arxiv.org/abs/2608.30333 — Repurchase cadence is already a featurised, evaluated signal at Walmart. v2 must beat a cadence-feature GBDT, and must heed Cao's warning (LLM as ranker loses; LLM as explainer / constraint generator may win).
- **Production basket builders, Sep–Oct 2026:** Instacart Clementine and Shipt "Ask Shipt" (both 9 Sep 2026); Walmart Sparky expansion (30 Oct 2026, healthier substitutions, in-store availability, OOS flagging). None discloses a constrained set-optimisation *ranking* method with spoilage/budget feasibility — that is the gap, and also the internal-duplication risk.

## 5. Risks (honest)

1. **Internal duplication is the binding risk.** S2SRec2 (Walmart) does set-to-set basket completion; Sparky does occasion basket-building. If either already does constrained basket selection, v2 becomes "first published evaluation", not "first system". The internal check (audit Check B5, widened to S2SRec2 owners + Sparky + expiry-picking estate owner) must come *before* modelling.
2. **Basket-shaped query volume may be ~0 in search logs.** "Best basket / best weekly shop" may be a chat/assistant phrasing, not a search query. If so, v2 is an assistant feature, not a search paper. Measure multi-item-intent superlative volume before building.
3. **Household hazard may be a category constant.** If per-household-item repurchase hazard variance ≈ category-level hazard, personalisation adds nothing and v2 collapses to v1's bulk rule. The hazard-variance check kills this in days, before modelling.
4. **The gate may have nothing to arbitrate on.** If LLM and computed hints agree >90% of the time, or disagree only where both are right, the gate is decorative (Sethi bound). The disagreement audit + discordant-pair power analysis decides this before building.
5. **GBDT-with-survival-features may tie the full model on the per-item part.** That is why the decisive test is the *basket* test (solver-over-GBDT vs GBDT-top-k), not a per-item ranking test — and why Arms 3 and 4 (global features-only, household-features-only) are both mandatory baselines in the ablation.
6. **Freshness data may still be a category constant at SKU level.** Then the claim narrows to "household value / pack-size personalisation", not "freshest" — report it as such.
7. **Allergen/dietary risk from substitutes** — substitutes grounded in catalog attributes + allergen tags, never free-text LLM invention; hard filters before ranking; violation rate must be 0.

## 6. Evidence that would prove v2 (summary — full design in `verification-agent/v2-feasibility.md`)

- **Four cheap, days-scale tests first, before any modelling:** (1) disagreement audit + Sethi power analysis; (2) basket-shaped superlative query volume + S2SRec2/Sparky internal check; (3) hazard-variance check (per-household-item repurchase hazard vs category constant); (4) 500-query hint-validity check for the abstention layer. Each can kill its part outright.
- **200-query pilot (gated on the audit):** 50 `freshest` / 50 `best value per oz|lb` / 50 `longest-lasting` / 50 OOS-substitute, 2–3 stores, 2 weeks, labels per (query, store, snapshot, candidate, household profile), plus **50 paired household counterfactuals** (same query×store×snapshot under H-slow 1-person 25th-percentile vs H-fast 5-person 75th-percentile). Kill: household-flip rate <10% by human label, or Zhu comparable on fresh queries, or κ < 0.4. Confirm: flip ≥20% and Zhu wrong on ≥30% of fresh/value/OOS cases concentrated on D1–D4.
- **Pre-registered ablation (full dataset ~2–5k snapshot-bound queries):** 0 BM25/dense → 1 Zhu-only → 2 rules-only → **3 computed-features-only (global)** → **4 household-features-only (no LLM)** → **5 Full v2** → 6a–d leave-one-out → 7 disagreement-only + paired-flip evaluation → 8 interaction-out. **Success: 5 beats both 1 and 4 significantly, gains concentrated on D1–D4 and on paired-flip cases; solver-over-GBDT beats GBDT-top-k on basket completion / waste / cost at equal item quality.** If Arm 4 ties, report "household features suffice; LLM hints add little" honestly.
- **Metrics beyond MAP/MRR:** basket completion, cost vs budget, total expected waste / spoilage-risk rate, effective-price regret (raw *and* spoilage-adjusted), household-flip accuracy, substitute acceptance (Laporte +6.5pp baseline), kept/return rate (diagnostic only), allergen/dietary violation rate (**must be 0**), false-"best" rate, gate rate + gate precision, hint staleness, p95 latency.
- **Dataset artefact:** query → slot structure → feasible basket triples, with household-profile labels and feasibility certificates — claim only the dataset + graded label scheme as the artefact, not snapshot-bound evaluation as a method.

## Sources

- v1 files: `discovery-agent/novel-extension.md`, `reviewer-agent/novel-extension-review.md`, `verification-agent/double-check-summary.md`, `verification-agent/data-audit-brief.md`, candidates A–E.
- v2 working notes: `discovery-agent/v2-gap-hunter.md`, `reviewer-agent/v2-adversarial.md`, `verification-agent/v2-feasibility.md` (full citations and URLs there; key ones repeated in §4 above).
- Zhu et al. 2025 — https://aclanthology.org/2025.ijcnlp-short.19.pdf
