# FreshSuperHints v2 — Feasibility / Data Design

**Date:** 2026-11-28
**For:** Mark, Data Scientist, Walmart
**Role:** Walmart feasibility / data designer (not the gap-hunter — that sibling's strengthened proposals were not seen; the five hypotheses below are assessed as specified in the task)
**Built from:**
- `discovery-agent/novel-extension.md` — FreshSuperHints v1
- `implementation-agent/novel-extension.md` — v1 implementation, esp. §6 data audit, §7–9 training / ablation / evaluation
- `reviewer-agent/novel-extension-review.md` — first review: NOVEL narrowly and conditionally
- `verification-agent/double-check-summary.md` — double-check: NOVEL narrowly, borderline, ~55% confidence
- `verification-agent/data-audit-brief.md` — tightened 1–2 week audit (5 checks, kill/confirm, scope table, Week 1/Week 2)

**Status:** Design only. No modelling, no Walmart internal data accessed, no emails, no purchases. No v1 file overwritten.

## 0. Bottom line

**Strongest v2 proposal: (b) household-personalised, spoilage-adjusted effective unit price — tested inside a (c) disagreement-gated harness.**

Reason in one sentence: (b) is the only one of (a)–(e) that **survives the v1 kill shot** (freshness is a category constant / a picking problem, not a ranking signal), because its ranking signal is the *interaction* pack-size × SKU shelf-life × household consumption rate, which is computable from fields Walmart already exposes at SKU level, without any per-lot expiry date — while (c) disagreement-gating is adopted as the *test mechanism* that proves the LLM layer does work the features cannot, not as a standalone claim (gating alone has nothing to arbitrate on once lot data fails).

The other four are not dead — (a) supplies the consumption rate for (b) in a dense form, (d) is adopted as a guardrail, (e) is not recommended — but none of them alone is the v2 to build first. See §1 and §2.

**What v2 does NOT claim:** that per-lot freshness ranking is solved. It is not. If two identical packs differ only by lot age, v2 cannot distinguish them — that remains a picking / FEFO problem. V2 changes *which* freshness signal is ranked on, and *for whom*, so that a ranking gain is possible even when lot data is unavailable. That limitation must stay in the paper.

---

## 1. Per-hypothesis feasibility table

| # | Hypothesis (as tasked) | Data it needs | Plausibly exists at Walmart? | SKU-vs-lot problem |
|---|---|---|---|---|
| (a) | Behaviour-learned hint semantics from kept/return purchases, fused with fresh/spoilage hints | Kept/return logs (order delivered, returned, refunded, spoilage complaint), linked to query → SKU → store → snapshot; repeat-purchase / basket history to define "kept"; teacher hints + behaviour reward per (query, SKU) | **Partially / sparsely.** Order + return/refund logs plausibly exist. *Kept* (= delivered and not returned) is a weak, lagged, low-base-rate signal for fresh: most fresh is never returned even when it spoils; complaints go through refunds / customer service, not a clean per-SKU label. Attribution is confounded (see §1a). **Assumption, not fact — verify Week 1.** | **Mitigated, not solved.** Behaviour aggregates at SKU level, so it can learn SKU/brand/supplier quality (which SKUs get returned) without lot data. But a return usually reflects the *picked lot*, not the *ranked SKU* — the ranker gets blamed/credited for the picker's lot. Cannot rank lots. |
| (b) | Household-consumption / spoilage-adjusted effective unit price, personalised per household **[STRONGEST — §2]** | Household consumption rate per SKU/department (servings/day or days-to-finish a pack); household size or a behaviour-estimated equivalent; pack servings + SKU shelf-life + price + net qty (all v1 fields); basket/order history to estimate the rate | **Plausibly, with coverage limits.** Pack servings, SKU shelf-life ("Shelf life: 7 days" is already on Walmart.com), price and net qty are SKU-level and plausibly available. Household size is *not* directly known; consumption rate must be estimated from repeat-purchase intervals in basket/order history for logged-in / delivery customers, with guest / in-store / cash gaps. Coverage is unknown until audited. **Assumption — verify Week 1 (Checks B1–B3, §3).** | **Mitigated substantially, not solved.** The signal shifts from per-lot expiry (unavailable) to pack-size × shelf-life × household rate (available). Two identical packs differing only by lot age still cannot be distinguished. But cross-SKU / cross-pack ranking *can* move: the same query has a different correct top-1 for a 1-person vs a 5-person household, with no lot data needed. If shelf-life itself is a category constant, cross-SKU freshness is still constant — only pack-size/horizon varies (§3, Check B4). |
| (c) | New mechanism: disagreement-gated hint fusion; counterfactual/causal hinting; superlative-as-constrained-optimisation | (c1) Disagreement-gating: Zhu semantic hints + computed fresh hints on the same candidates, plus labels on the disagreement subset only. No new data beyond v1. (c2) Counterfactual/causal: interventions, randomised exposure, or a causal graph + confounders — needs an experiment, not logs. (c3) Constrained optimisation: freshness floor, price ceiling, allergen constraints — computable from v1 fields. | (c1) **Yes — cheapest of the five.** Uses only v1 fields. (c2) **No, not in 1–2 weeks.** No RCT exists; causal claims from logs alone would be confounded by price/promo/stock. (c3) **Yes for the constraints;** the optimisation itself is a formulation, not data. | (c1/c3) **Mitigated as a diagnostic, not solved.** Gating / constraints do not create lot data; they route or bound decisions given whatever computed features exist. If computed features are constants, disagreement vanishes and there is nothing to gate on. (c2) **Still lethal** — causal identification needs lot-level variation that does not exist. |
| (d) | Verified / abstaining hints with provenance | Provenance per computed value: `{value, source_field, source_level, snapshot_ts, store_id}` (already v1 §1.1/§5.3); verifier that recomputes unit price / days-to-expiry / stock from the live snapshot (v1 §1.3); a confidence / abstention threshold and a fallback (rank without the unverified hint, or say so) | **Yes, conditional on v1 fields.** Provenance is a pipeline property, not a new source system — it exists if the v1 joins exist. Abstention calibration needs labelled cases where the hint was wrong, which the pilot can supply. Prior art is close (MACS; Zeng et al. "Cite Before You Speak") — this is a trust layer, not a ranking mechanism. | **Mitigated as safety, not solved as ranking.** Abstaining when `source_level ∈ {category_constant_only, missing}` converts a lethal hallucination into an honest refusal. It does not make freshness ranking work where data is missing; it stops the system claiming it does. Adopt as a guardrail (§6), not as the v2 claim. |
| (e) | Session / basket-level superlatives ("best for this basket / this week's meals") | Session + basket/cart history, meal/occasion context, cross-turn state (a session slot ledger), query logs linked to baskets | **Plausibly exists, but duplication risk is highest.** Basket/order history plausibly exists; a persistent session ledger is a *build*, not a field. Walmart Sparky (occasion-based shopping, launched Jun 2025; expanded 30 Oct 2026 with healthier substitutions, in-store availability, OOS flagging) is the most likely internal duplicate of exactly this. **Must check internally before any work — see §3, Check B5.** | **Still lethal.** Basket context does not create lot expiry data. It also inherits Zhu's single-query use-case handling — novelty requires persistence across turns, which is precisely the Sparky overlap. Not recommended as v2. |

### 1a. (a) Behaviour-learned hints — detail

**What would have to be true:** a per-(query, SKU) reward that is (i) dense enough to train on, (ii) attributable to the *ranking* decision rather than the *picking* decision, and (iii) not already explained by price/stock features.

**Why kept/return is the wrong primary reward for fresh:**
- *Sparsity.* Fresh returns/refunds are rare relative to fresh orders; a per-SKU kept/return rate estimated on tens of events is noise. Power it in the audit (Check A1, §3) before assuming it trains anything.
- *Confounding by picking.* The shopper returns the *unit they received* (a lot), not the SKU the ranker surfaced. A SKU can have a high return rate because one store's picker ships near-expiry lots, while the same SKU elsewhere is fine. Without lot linkage, behaviour reward misattributes picking quality to ranking quality.
- *Lag and selection.* Kept/return is observed days after the query; spoilage complaints arrive later still, and only from shoppers who bother. The shoppers who complain are not a random sample.
- *Prior art is closest here.* Kaur et al., Amazon, USRW 2026 ("From Clicks to Carts": teacher→student→GRPO, conversion over clicks, +7.9% MAP@1) already does the general recipe; Dai et al., JD.com, ICDE 2026 deploys GRPO conversion rewriting. V1's candidate-B brief already rated this "uncertain — leaning likely-novel only narrowly". A behaviour v2 must show the *kept/return + spoilage* reward, fused with fresh hints, does work conversion-only GRPO does not — a narrower gap than (b)'s.

**Where (a) *does* help v2 — in a denser form:** do not use kept/return as the reward. Use **basket history to estimate the consumption rate** for (b): repeat-purchase interval per household × SKU/department is observed on *every* repeat order, not only on returns. That is behaviour learning, but its output is a *rate* (days to finish a pack), not a *reward*. It is dense, it is directly the input (b) needs, and it avoids the picking confound (interval reflects how fast the household uses the product, not which lot they got). This is the only part of (a) adopted into the strongest proposal. Kept/return itself is retained only as a *diagnostic* metric (kept/return rate by arm, §5), not as a training reward, until Check A1 shows it is dense and attributable enough to be more.

**SKU-vs-lot verdict for (a): mitigated.** SKU-level behaviour can learn brand/supplier quality without lot data, but it cannot rank lots and it inherits picking confounds. Do not build v2 on kept/return alone.

### 1b. (b) Household spoilage-adjusted effective unit price — detail (strongest; full design in §2)

**Formalism (v1 §2.3, personalised):** for household `h`, SKU `d`, snapshot `t`:

```
days_needed(h, d)        = servings_per_pack(d) / daily_use(h, d)   # days to finish
days_available(d, t)     = days_to_expiry(d, t)                      # SKU-level date or implied
consumable_fraction(h,d) = clip(days_available / days_needed, 0, 1)
effective_unit_price(h,d)= unit_price(d) / consumable_fraction(h,d) # $ per consumed unit
spoilage_risk(h,d)       = 1 - consumable_fraction(h,d)
```

The v1 version already had this formula with a department-default horizon. V2 makes `daily_use(h, d)` household-specific and *estimated from that household's basket history* (repeat interval), falling back to household-size tiers, then to department defaults — with `horizon_source ∈ {behaviour_estimated, household_size_tier, department_default}` as a first-class feature so the model can down-weight the noisier sources (v1 §2.3 already requires this flag; v2 makes it load-bearing).

**Why this is the strongest:**
1. **Survives the lot kill shot.** Pack size, servings, SKU shelf-life and price are SKU-level. The household rate is household-level. No lot field is needed for the ranking to move. The audit can *confirm* this in Week 1 without waiting for lot data that may never come.
2. **Creates paired counterfactuals the features-only arm cannot pass — if the test is designed right.** Same query, same store, same snapshot, same SKU set; two household profiles (1-person, slow use vs 5-person, fast use) have *opposite* correct top-1s (small fresh pack vs bulk cheap pack). A global features-only ranker (one ranking per query) cannot pass both; a household-features-only GBDT *can* — which is why the ablation must include that arm as the real threat (§4), and the LLM's job must be defined as *interpreting* which reading of "best value" applies when the household is not explicitly stated (see §2.3). The paired-flip test is the discriminating evidence v1 lacked.
3. **The interaction is the mechanism, not a column.** The claim is not "effective unit price is a feature" (EPA/NIST guidance already states the bulk-perishable trade-off; do not present it as a discovery). The claim is that the *superlative interpretation* — cheapest $/oz vs cheapest $ per *consumed* oz *for this household* — must be resolved per household, and that a hint-augmented re-ranker that receives the household-personalised hint beats both Zhu-only and household-features-only on the slices where the two readings disagree. That is falsifiable in the pilot (§4).
4. **Cheapest to audit.** Every input except the household rate is already a v1 field. The audit adds three checks (B1–B3, §3) rather than a new source system.

**Honest limits (must stay in the paper):**
- If shelf-life is a *category* constant (Check B4 fails), cross-SKU freshness is still constant; only pack-size × horizon varies. The gain then comes from pack-size personalisation, not freshness discrimination — report it as such and narrow the claim to "household value", not "freshest".
- If `daily_use` cannot be estimated for most households (cold start, guest checkout, in-store), v2 collapses to v1 with department defaults for those households. The pilot must report coverage by `horizon_source` and results *split* by it — a win driven only by the behaviour-estimated slice is a different claim from a win on all traffic.
- A household-features-only GBDT with `effective_unit_price(h,d)` as an input may tie the full model. That is the v2 analogue of the v1 features-only threat, and it is *more* dangerous, because the feature is now more informative. The pre-registered success criterion (§4) must beat that arm, not just the global features-only arm. If it ties, the honest result is "household features suffice; LLM hints add little on this slice" — report it, do not re-frame it.

**SKU-vs-lot verdict for (b): mitigated substantially, not solved.** See table.

### 1c. (c) New mechanism — detail

Three sub-proposals, very different feasibility:

- **(c1) Disagreement-gated hint fusion — adopt as the test harness.** Rule: run the cheap computed-features ranker always; invoke the LLM hint layer (Zhu semantic hints + interpretation of which unit / trade-off applies) *only* when the semantic ranking and the computed ranking disagree materially on the top-k, or when the query is ambiguous (see §2.3 for the disagreement definition). Everywhere else, the features decide. This is cheap (LLM cost only on the disagreement slice), it directly operationalises the reviewer's challenge ("show me one query where the LLM hint changes the answer *because of* superlative semantics"), and it makes the ablation decisive: the full model's gain must be *concentrated on the disagreement subset* — if it is uniform, the gating is decorative. Prior art: selective prediction / abstention and mixture-of-experts gating are established in general ML; no 2024–2026 paper found does disagreement-gated *hint fusion for superlative grocery search* — narrow, as with v1. But gating alone is not a ranking signal: if the computed features are constants, there is no disagreement to gate on. Hence (c1) is the *harness* for (b), not the standalone v2.
- **(c2) Counterfactual / causal hinting — do not pursue in v2.** Needs interventions (randomised exposure, or a causal graph with all confounders — price, promo, stock, picker lot — measured). None exists in logs; a causal claim from observational grocery logs would be confounded by exactly the price×expiry interaction Haijema et al. 2026 documents (price varies with days-to-expiry). Requires an RCT / online experiment as a *precondition*, not a 1–2 week audit. Park it; revisit only if the online A/B (§6) is approved.
- **(c3) Superlative-as-constrained-optimisation — adopt as a formulation inside (b).** Maximise semantic score subject to `days_to_expiry ≥ horizon(h)`, `effective_unit_price(h,d) ≤ ceiling`, allergen/dietary hard constraints (never relaxed). This is a clean way to state v2's ranking rule and to make the relaxation stages (v1 §5.4) explicit. But on its own it is a *re-statement* of the features with constraints — a features-only optimiser can implement it without any LLM. Its value is interpretability and the progressive-relaxation audit trail, not novelty. Use it as the serving rule (§2.4); do not claim it as the mechanism.

**SKU-vs-lot verdict for (c): mitigated as diagnostic (c1/c3), still lethal for causal (c2).**

### 1d. (d) Verified / abstaining hints — detail

Adopt as a **guardrail**, not as v2. Every surfaced hint carries provenance (`source_level`, `snapshot_ts`, `store_id`); the deterministic verifier (v1 §1.3) recomputes unit price / days-to-expiry / stock from the live snapshot; on mismatch the claim is dropped or corrected, not the candidate (unless safety). **Abstention rule for v2:** if `expiry_source_level ∈ {category_constant_only, missing}` and the query is a `freshest` query, the system must not surface a freshness claim ("freshest", "expires in N days") — it ranks on value/substitute grounds and says freshness is not available for that item. If `horizon_source = department_default` and the query is household-sensitive, the explanation must not present the effective price as personalised ("for a typical household" vs "for your household").

This is the right trust layer, and it is cheap given v1. But it cannot be the v2 paper claim: each component is done (MACS deterministic agent + progressive relaxation; Zeng et al. cite-before-you-speak, +13.83% grounding), and abstention *reduces* coverage rather than improving ranking. Its metric is false-"best" rate and staleness (§5), not MAP.

**SKU-vs-lot verdict for (d): mitigated as safety, not solved as ranking.**

### 1e. (e) Session / basket-level superlatives — detail

**What would have to be true:** a persistent cross-turn ledger (occasion, basket so far, meals planned) that changes what "best" means for the *next* query, beyond what the single query already states. Zhu already handles a use-case inside one query ("best balloons for birthday parties"); the new claim lives only in persistence.

**Why not recommended:** (i) Sparky is the likely internal duplicate — occasion-based shopping launched Jun 2025, expanded 30 Oct 2026; the internal check (Check B5) must rule this out before any work, and the prior probability of duplication is high. (ii) No new data for the lot problem — basket context does not create expiry dates. (iii) Evaluation is harder: session-level labels need multi-turn human judgement, not the 200-query pilot's single-query labels. (iv) The strongest version of (e) — "best for this basket" where the basket implies a consumption rate — is already absorbed into (b): the basket *is* a source for `daily_use(h,d)`. Take that part; do not build the session ledger as v2.

**SKU-vs-lot verdict for (e): still lethal.**

---

## 2. Strongest proposal in detail — v2: household-personalised spoilage-adjusted superlatives, disagreement-gated

### 2.1 Definition

**V2 system:** FreshSuperHints v1 (computed freshness + unit price + substitute ladder, snapshot-bound, Zhu semantic hints distilled to a pointwise re-ranker) **plus**:
1. **Household-personalised computed hints.** `effective_unit_price(h,d)`, `spoilage_risk(h,d)`, `consumable_fraction(h,d)`, `days_needed(h,d)` per §1b, with `daily_use(h,d)` estimated per household (see §2.2) and `horizon_source` as a feature.
2. **Disagreement-gated LLM arbitration.** The LLM hint layer (semantic hints + superlative interpretation: which unit, which trade-off, §2.3) is invoked only on the disagreement / ambiguous slice (see §2.3). Elsewhere the computed-features ranker decides. The gate itself is logged, so the evaluation can split by gated vs ungated.
3. **Constrained-optimisation serving rule.** Maximise re-ranker score subject to hard constraints (allergen/dietary, not expired, in-stock for top-1 unless explicitly labelled `best-but-unavailable`); freshness floor and effective-price ceiling as soft constraints with progressive relaxation (v1 §5.4), logged per query.
4. **Verified / abstaining explanations (guardrail, §6).** Provenance on every surfaced number; abstain on freshness claims when the source is a category constant or missing.

**What the LLM is *for* in v2 (the falsifiable job description):** resolving *ambiguity in the superlative itself* when the household is not explicitly stated and the two readings of "best value" disagree — cheapest $/oz vs cheapest $ per *consumed* oz for this household — and deciding which unit / horizon the query implies (per-oz vs per-serving vs per-usable-lb after trim/waste; "ripe now" vs "ripe in days"). The LLM does no arithmetic. The arithmetic is code (§1b). If the LLM's interpretation does not change the ranking on the disagreement slice beyond what household features alone change, v2 fails (§4) — that is the point of the test.

### 2.2 Estimating `daily_use(h, d)` — the one new estimation problem

Order of sources, most to least trusted. Never silently infer; always carry `horizon_source`.

| Priority | Source | How (to be confirmed in audit) | Coverage question for Week 1 |
|---|---|---|---|
| 1 | **Behaviour-estimated from basket/order history** | For household `h` and SKU/department `d`: `daily_use = qty_per_order / days_between_repeat_orders`, smoothed (e.g. median over last 3–6 repeat orders, shrunk toward the department mean when n is small). Use department-level rate when SKU-level n is too small. Cap and Winsorise; exclude bulk / stock-up orders flagged by quantity outliers. | What % of households (logged-in / delivery) have ≥3 repeat orders of the same SKU or department in the last 90 days? What % of *queries* in the pilot come from such households? (Check B1) |
| 2 | **Household-size tier** | If household size is known (opt-in profile / loyalty — *do not assume it exists*), map size → tier rate per department (e.g. 1-person, 2-person, 3–4, 5+), fitted from the behaviour-estimated population. | Is household size available at all, for what % of households, and under what consent? (Check B2) |
| 3 | **Department default** | V1 default horizon per department (produce 4d, dairy 7d, meat 3d — v1 §2.3 priors, to be fitted on pilot labels). | Always available. Report the share of pilot queries that fall back here. |
| — | **Basket-implied (session)** | Current basket contents imply a meal/occasion and a burn rate (e.g. basket already has 2 lb chicken → the next chicken query is a top-up, not a bulk buy). Use only as a *tie-breaker* within the disagreement slice, not as the primary rate — session inference is the (e) overlap and is the least validated. | Does the pilot have basket context joined to queries? If not, this source is out of scope for v2. |

**Shrinkage (required, not optional):** `daily_use` with n < 3 repeat orders is shrunk ≥50% toward the department mean; with n = 0 it is the department default and `horizon_source = department_default`. Report the shrinkage weight. A `daily_use` estimated from 1 order is not a personalised signal — it is noise with a household label on it.

**Privacy / consent (flag, do not assume):** household consumption estimation uses order history. Whether that use is permitted for ranking personalisation, and whether it requires opt-in, is a **Week 1 question for Mark / legal** — not a technical assumption. If consent does not cover it, v2's behaviour-estimated slice is limited to whatever is permitted, and the pilot must be re-scoped to the permitted slice. Record the answer in the audit table.

### 2.3 Disagreement — definition (pre-register this, do not define it after seeing results)

A query-candidate set is in the **disagreement slice** if any of:
- **D1 — Semantic vs computed top-1 differ.** Zhu-only top-1 ≠ household-features-only top-1.
- **D2 — Household flip.** Household-features-only top-1 for household profile H1 (1-person, slow use) ≠ top-1 for H2 (5-person, fast use) on the *same* query, store and snapshot (paired counterfactual — see §4.2). This is the strongest disagreement: the correct answer depends on the household.
- **D3 — Ambiguous superlative.** Teacher interpretation confidence is low, or two readings ("cheapest per oz" vs "cheapest per consumed oz") imply different top-1s. Operationalise: the teacher's top-2 interpretations disagree on the top-1.
- **D4 — Bulk-perishable trap present.** The cheapest-$ /oz candidate has `spoilage_risk(h,d) ≥ 0.5` for the querying household while another candidate has `spoilage_risk < 0.2` and `effective_unit_price` lower than the bulk pack's. (Thresholds to confirm on pilot labels; 0.5/0.2 are priors, not findings.)

The LLM hint layer is invoked only on D1–D4. The gate rate (% of queries gated) is a reported metric — if it is <10%, v2 is a niche optimisation; if it is >60%, the gate is not saving cost and the design should be revisited.

### 2.4 Serving rule (constrained optimisation, stated plainly)

```
Rank by re-ranker score s(q, d, h), subject to:
  HARD (never relaxed): allergen/dietary compatible (catalog tags only);
                        not expired at serving time; substitute is a catalog SKU.
  SOFT, relaxed in order (v1 §5.4, logged per query):
    1. in-stock at this store;  2. days_to_expiry >= days_needed(h,d);
    3. effective_unit_price(h,d) <= 1.5x cheapest effective price in set.
  If no candidate satisfies all soft constraints, relax in that order and label
  the stage reached. Never surface an OOS or expiring item as purchasable top-1.
```

### 2.5 What v2 is *not*

- Not a claim that lot freshness is ranked. (§0.)
- Not a claim that the bulk-perishable trade-off is a discovery. (EPA/NIST guidance; cite it.)
- Not a behaviour-reward (kept/return) trainer. Kept/return is a diagnostic metric only (§5).
- Not a session ledger. (See §1e.)
- Not a patent claim on any single leg. (Double-check: do-not-pursue.)

---

## 3. Additions / changes to the 1–2 week data audit

The v1 audit (brief §"5 tightened checks" + implementation §6.1–6.2 Q1–Q10) stands. V2 **adds** the checks below. Week 1 = B1–B4 + start B5; Week 2 = A1 + B5 completion + pilot gating (only if the audit passes). Do not start the pilot until Checks 1 (v1), B1 and B4 have a recorded outcome.

### 3.1 New audit checks

| # | Check | Fields / computation | Kill | Confirm |
|---|---|---|---|---|
| **B1** | **Consumption-rate estimability.** For logged-in / delivery households in the sampled stores × 90 days: % of households with ≥3 repeat orders of the same SKU; % with ≥3 of the same department; distribution of repeat intervals; % of *pilot-eligible queries* (see §4.1) whose household meets the ≥3 threshold. Split by `horizon_source` that would result (behaviour / tier / default). | Household × SKU × order dates + quantities; department repeat intervals. **Assumption to verify:** that a household identifier can be joined to queries and to orders, and that the join is permitted (see §2.2 privacy flag). | <20% of pilot-eligible queries have a behaviour-estimated rate (n≥3) — personalisation is a tail feature, not a v2 claim; re-scope to department defaults + tier only, or stop v2 and report v1 only. | ≥50% of pilot-eligible queries have a behaviour-estimated rate, *or* ≥50% have a tier rate (B2) — either is enough to power the paired-flip test (§4.2). Threshold to confirm with Mark. |
| **B2** | **Household-size availability + consent.** Is household size (or size tier) available, for what % of households, from what source, under what consent? Is using order history for ranking personalisation permitted? | Profile / loyalty fields (names not assumed); consent record. | Household size unavailable *and* consent does not cover order-history personalisation — behaviour slice is limited to what is permitted; record the permitted slice explicitly. | Size or consent covers ≥50% of pilot households, or the permitted behaviour slice alone powers the pilot. |
| **B3** | **Pack / servings coverage.** % of fresh SKUs with parseable `servings_per_pack` (or a department default servings-per-pack that is not a guess — e.g. from pack weight ÷ standard serving weight, with the assumption documented). Break down by department and failure mode, as v1 does for net weight (Check 3). | `servings_per_pack`, net qty, standard serving weight per department. | Servings unparseable for >50% of SKUs in a department — `days_needed` cannot be computed there; exclude that department from v2 value evaluation (do not impute servings). | ≥70% parseable in ≥2 departments (same bar as v1 unit-price coverage). |
| **B4** | **Shelf-life variance decomposition (v2 version of v1 Check 1).** Variance of `days_to_expiry` / `remaining_fraction` per store-SKU-day, decomposed into: (i) across-SKU, (ii) across-pack-size within SKU, (iii) within-SKU (lot) — as v1 requires — **plus (iv) across-household variance of `effective_unit_price(h,d)` and `spoilage_risk(h,d)` holding SKU set fixed.** The (iv) term is the v2 signal: if it is near-zero, household personalisation cannot move the ranking even if the rate is estimable. | Same date fields as v1 Check 1 + pack sizes + household rates from B1. Compute Var(effective price) across a fixed panel of household profiles (e.g. 1-person slow, 2-person medium, 5-person fast) per query set. | (iv) ≈ 0 (effective price barely varies by household) **or** shelf-life is a category constant *and* pack sizes do not vary within the candidate set — v2's ranking signal is absent. Kill v2 (report v1 outcome). | (iv) is material: e.g. the household-flip rate (D2, §2.3) on a sampled query set is ≥15% (threshold to confirm with Mark) — the correct top-1 actually changes by household often enough to matter. |
| **A1** | **Kept/return density + attributability (for (a), diagnostic only).** Per fresh department: return/refund rate, spoilage-complaint rate, median lag query→return, % of returns linkable to a (query, SKU, store, snapshot) and to a lot/picker if available. | Return/refund/complaint logs joined to orders. | Return rate <1% or median lag >14 days or <50% linkable to a query — kept/return cannot be a training reward; keep it as a diagnostic metric only. (Expected outcome — do not be surprised.) | Return/complaint rate ≥2% *and* ≥70% linkable to a query *and* lot/picker linkage exists — only then consider a kept/return reward arm in a later phase, not in v2. |
| **B5** | **Internal duplication — widened (v1 Check 5).** Sparky (occasion / basket / substitution scope, as of Oct 2026 expansion) *and* whoever owns the expiry-picking patent estate (Walmart Apollo, #1 filer) *and* fresh/search teams: does any team already run household-personalised value ranking, disagreement-gated ranking, or a consumption-rate model? | Internal docs / team interviews. No system names assumed. | Any of those already runs in production — v2 becomes "first published evaluation", not "first system"; adjust the claim before writing. | No duplicate found; record who was asked and when. |

### 3.2 Variance decomposition — exact specification (so the audit is reproducible)

For a sampled set of store-SKU-days (stratified by department, ≥2 stores, ≥2 weeks):
1. Compute `days_to_expiry` per store-SKU-day at the best available source level (lot / store-SKU / SKU / category-only / none — v1 Check 1).
2. Decompose total variance: `Var_total = Var_across_SKU + Var_within_SKU(lot) + Var_pack_size + residual`, using a nested ANOVA / variance-components fit (or, if lot data is absent, report `Var_within_SKU` as *unmeasured* — do not set it to zero).
3. **V2 addition:** fix a panel of 3 household profiles (slow 1-person, medium 2-person, fast 5-person — rates from B1 medians, not invented) and compute `effective_unit_price(h,d)` for every candidate in the sampled query sets. Report `Var_across_household(effective price)` as a share of `Var_total(effective price)`, and the **household-flip rate**: % of sampled query sets where the argmin effective price changes across the panel.
4. Report all of it in the one-page audit table: field × department × coverage % × granularity × source system × trust note — plus the flip rate and the `horizon_source` mix. That table, not a narrative, is the audit deliverable.

### 3.3 Scope decisions after the audit (v2 additions to the v1 scope table)

| Audit outcome | Decision |
|---|---|
| B4 flip rate material (≥15% prior) *and* B1/B2 power the pilot | Full v2 as in §2. |
| B4 flip rate material but only via pack-size (shelf-life is a category constant) | Narrow the claim to **household value / pack-size personalisation**, not "freshest". Freshness hint stays a department prior. Still publishable as v2; say so explicitly. |
| B1 fails (<20% behaviour-estimated) but B2 tier covers ≥50% | V2 with tier rates only; `horizon_source` split is mandatory in every result table. Do not call tier rates "personalised" without the qualifier. |
| B1 and B2 both fail | V2 collapses to v1 with department defaults. **Do not proceed to v2 modelling.** Report v1 audit outcome. |
| A1 confirms kept/return is dense + attributable (unexpected) | Consider a later-phase behaviour-reward arm. Do not add it to v2's pre-registered ladder — it would be an unregistered addition. |
| B5 finds a duplicate | "First published evaluation" framing; adjust before writing. |

---

## 4. 200-query pilot (gated on the audit)

Run only if the audit passes (§3.3, first row or second row). The pilot is the cheapest preview of the ablation — its job is to kill v2 early if the disagreement / flip slices do not exist.

### 4.1 Sampling

- **N = 200 queries**, stratified: 50 `freshest X`, 50 `best value / cheapest per oz|lb X`, 50 `best X that lasts / longest-lasting X`, 50 out-of-stock / substitute-seeking (best item OOS at that store in the snapshot). Departments: produce / meat / dairy / bakery (≥30 per department, remainder deli/frozen if volume allows). Stores: 2–3 stores; snapshots: 2 weeks (so the same query can appear at two snapshots — do not treat those as independent queries; cluster by query in the analysis).
- **Query source:** real search logs first (v1 Check 2 volume). If real "freshest" volume is too low to fill a stratum, fill with LLM-generated queries *labelled as synthetic* and report the synthetic share per stratum. Do not present synthetic queries as real volume.
- **Paired household counterfactuals (the core of the pilot):** for each of the 50 value queries, construct the *same* query × store × snapshot under **two household profiles** (H-slow: 1-person, daily_use at the 25th percentile for that department; H-fast: 5-person, daily_use at the 75th percentile — percentiles from B1, not invented). That yields 50 paired cases (100 rankings) in which the correct top-1 *should* flip if v2's signal is real. The paired design is what a global features-only ranker cannot pass. Record both profiles' `horizon_source`.
- **Candidates:** BM25/dense top-50 per query (as in Zhu / v1 §7.2), store-bound snapshot, with all v1 + v2 computed features joined *before* labelling.

### 4.2 Labelling

- Graded labels as v1 §7.2 (`best-available` 3 / `acceptable-substitute` 2 / `relevant-but-not-best` 1 / `best-but-unavailable` 1-diagnostic / `best-but-expiring` 1-diagnostic / `irrelevant` 0), **plus** for v2: label each query-candidate under *each* household profile separately (the same SKU can be `best-available` for H-fast and `best-but-expiring` for H-slow). The label is (query, store, snapshot, candidate, household profile) — not (query, candidate).
- Teacher LLM-as-judge sees computed features **as a table of numbers** (v1 §7.1), including `effective_unit_price(h,d)` and `spoilage_risk(h,d)` for the profile being labelled. Human audit on a stratified sample (all D2 flip cases + a random 50); report Cohen's κ (annotator–annotator) and LLM–human agreement. **If κ on `best-available` vs `acceptable-substitute` is low (<0.4 prior — confirm with Mark), the label distinction is too noisy and the claim must be softened before the full dataset.**
- Also label: teacher interpretation (superlative type, canonical unit, which reading of "best value" applies) with confidence — this is the input to D3.

### 4.3 Pilot kill / confirm (pre-registered — decide these numbers with Mark before labelling)

| Pilot outcome | Decision |
|---|---|
| Zhu-only top-1 is wrong on ≥30% of fresh/value/OOS cases *and* the error is concentrated on D1–D4 (not uniform) | Confirm: there is a fresh-specific failure mode to fix. Proceed to full ablation. |
| Household-flip rate (D2) on the 50 paired value queries is ≥20% by human label (i.e. ≥10 of 50 pairs have different human `best-available` top-1s across H-slow/H-fast) | Confirm: household personalisation moves the correct answer. Proceed. |
| Household-flip rate <10% *or* Zhu performs comparably on fresh queries (no fresh-specific failure) | Kill v2 as a ranking claim. Report the null; do not proceed to the full dataset on v2's behalf. |
| κ <0.4 on the graded distinction, or human labels do not distinguish `best-available` from `best-but-expiring` | Kill as a labelling claim: the data ceiling, not a labelling failure to hide — record it and narrow the claim. |

Thresholds above (30%, 20%, 10%, κ 0.4) are **priors to confirm with Mark before the pilot** — they are not findings. The point is that they are fixed *before* labelling, not chosen after.

---

## 5. Pre-registered ablation ladder (full dataset, gated on the pilot)

### 5.1 Arms (each step must be beaten; the gap is the evidence)

| # | Arm | What it isolates |
|---|---|---|
| 0 | BM25 / dense retriever | Retrieval-only floor (Zhu baseline) |
| 1 | **Zhu-only** — semantic hints + small pointwise re-ranker, on fresh queries, no computed features | The parent method, as-is |
| 2 | Rules-only — hard sort by unit price; hard sort by remaining shelf life; hard filter OOS | Arithmetic alone is not enough (bulk-perishable trap) |
| 3 | **Computed-features-only (global)** — re-ranker + v1 unit-price + freshness + stock features, **no LLM hints, no household features** | V1's "just add features" threat |
| 4 | **Household-features-only** — Arm 3 + household-personalised features (`effective_unit_price(h,d)`, `spoilage_risk(h,d)`, `consumable_fraction`, `days_needed`, `horizon_source`), **no LLM hints** | **The v2 features-only threat — the arm that matters most.** A GBDT with these features may tie the full model; if it does, v2's LLM layer is decorative. |
| 5 | **Full v2** — Arm 4 + Zhu semantic hints + disagreement-gated LLM interpretation (§2.3), same distilled pointwise re-ranker | The proposed system |
| 6a | Full v2 minus substitution branch | Leave-one-out |
| 6b | Full v2 minus freshness features (household spoilage features kept) | Leave-one-out — separates freshness from spoilage |
| 6c | Full v2 minus household personalisation (back to global effective price with department-default horizon) | Leave-one-out — isolates personalisation |
| 6d | Full v2 minus LLM hints (≡ Arm 4, run as a check that the harness is clean) | Sanity: 6d must ≈ 4 |
| 7 | **Disagreement-only evaluation** — Arms 1, 4 and 5 scored *only* on the D1–D4 disagreement slice (§2.3), and *only* on the paired household-flip cases (D2) | The decisive slice: the full model's gain must live here |
| 8 | **Interaction-out** — Full v2 with `effective_unit_price` and `spoilage_risk` replaced by their separate components (unit price + days-to-expiry as independent features, no joint term) | Leave-the-interaction-out (double-check suggestion): does the *joint* hint beat the sum of its parts? Note the adversarial rebuttal — a GBDT can learn the interaction too — so this arm alone does not save the LLM claim; it must be read with Arm 7. |

**Design notes:**
- Arms 3 and 4 are both "features-only" — keep them separate. Collapsing them would hide whether the gain came from household features (a feature win) or from the LLM (a hint win). The paper's claim depends on the 5-vs-4 gap, not the 5-vs-3 gap.
- Split by **snapshot time and store** (train weeks 1–4, validate 5–6, test 7–8; hold out one store entirely — v1 §7.3). A random split would leak the snapshot.
- Paired significance tests (paired bootstrap / t-test on per-query MAP) for 5-vs-1 and 5-vs-4, with confidence intervals, not just point gains. Pre-register the primary metric (§5.2) and the slices before looking at results.

### 5.2 Pre-registered success criteria (all must hold — decide the numeric bars with Mark before running)

**Primary (ranking):** Full v2 (5) beats **both** Zhu-only (1) **and** household-features-only (4) by a statistically significant margin on MAP on the fresh slices, with the gain **concentrated** on the disagreement slice (Arm 7) and on the paired household-flip cases — not a uniform lift. Proposed bar (prior, to confirm): ΔMAP ≥ +3 points vs Arm 4 on the disagreement slice, p < 0.05 paired bootstrap, *and* ΔMAP vs Arm 4 on the non-disagreement slice is small (< +1 point, i.e. the LLM is not helping where features already agree — if it helps everywhere equally, the gating story is wrong even if the headline number is good).

**Paired-flip criterion (the LLM-does-work test):** on the D2 paired cases, Full v2 picks the human-labelled `best-available` top-1 for *both* profiles in ≥70% of pairs (prior), while Arm 4 (household features, no LLM) picks both correctly in materially fewer — **or**, if Arm 4 also passes the flip test, the LLM's incremental contribution must be shown on the *ambiguous* subset (D3: teacher interpretation changes the top-1 vs Arm 4, and humans agree with the LLM's reading). If Arm 4 passes D2 *and* D3 at the same rate as Full v2, **the LLM hint layer does no work the features cannot do — report that as the result and downgrade the claim to "household features suffice".** That is a publishable negative result; hiding it is not an option.

**Interaction criterion (supporting, not sufficient):** Arm 5 beats Arm 8 (interaction-out) on the bulk-perishable-trap subset (D4). On its own this does not prove the LLM claim (GBDT rebuttal, §1c) — it proves the joint hint matters, which is necessary but not sufficient.

**Kill:** 5 ≈ 4 (features-only ties full), or 5 wins only on a negligible tail slice (<5% of queries), or gains are uniform rather than concentrated on D1–D4. Any of these kills v2 as a hint paper. The honest framing then is "household spoilage-adjusted features improve superlative grocery search; LLM hints add little" — useful internally, not a hint paper.

### 5.3 Metrics — beyond MAP/MRR

Primary ranking metrics (for comparability with Zhu): MAP, MRR, P@1/3/5/10 on graded labels, per slice (freshest / value / OOS / substitute) and per department and per `horizon_source`. Then:

| Metric | Definition | Why it matters for v2 | Bar / direction (prior) |
|---|---|---|---|
| **Spoilage-risk rate** (primary freshness metric) | % of top-5 with `spoilage_risk(h,d) > 0.5` for the querying household; also mean `spoilage_risk` of top-5 | Must fall vs Arms 1, 3, 4. If MAP rises but spoilage risk rises, v2 fails on substance. | Must fall vs Arm 4; report per `horizon_source`. |
| **Unit-price regret** (raw + spoilage-adjusted) | Raw: mean unit price of top-5 minus cheapest available unit price ($/unit and ratio). Adjusted: same using `effective_unit_price(h,d)` — the regret that accounts for waste. | Raw regret alone rewards the bulk trap; adjusted regret is the v2 metric. Report both; the gap between them is the trap. | Adjusted regret must fall vs Arms 1 and 4; raw regret may rise (justified by freshness) — report the trade-off, do not hide it. |
| **Household-flip accuracy** | % of D2 paired cases where the model picks the human `best-available` top-1 for *both* profiles | The discriminating v2 metric (§5.2). | See §5.2 (≥70% prior for Full v2). |
| **Substitute acceptance rate** | Offline: label-based acceptance of ladder rungs. Online (if A/B): observed acceptance when #1 is OOS. External baseline: Laporte et al. 2026, +6.5 pp acceptance. | V2's ladder is unchanged from v1 except that parity is now judged on *effective* price for the household. | Beat Laporte's relevancy-filter baseline offline; report per rung. |
| **Kept / return rate** (diagnostic, not a training reward) | % of purchased top-1 items kept (not returned/refunded) within 14 days, by arm; spoilage-complaint rate as a sub-metric. Lagged and sparse — report with denominators and CIs, not as a headline. | The (a) hypothesis's metric, kept honest: if kept/return does not move, (a) adds nothing. | Diagnostic only in v2; no bar pre-registered (see A1 — density is expected to be too low to power it). |
| **Allergen / dietary violation rate** | % of surfaced substitutes violating allergen/dietary compatibility from catalog tags. | **Must be 0.** Any violation is launch-blocking, not a trade-off (§6). | 0, in offline audit (200–500 top-1s) and online. |
| **False-"best" rate** | % of surfaced "freshest / best value" claims that the verifier (§6) finds false against the live snapshot (wrong days-to-expiry, wrong unit price, OOS top-1). | The (d) trust metric. | Must fall vs Zhu-only; report by `source_level`. |
| **Hint staleness** | Verifier drop/correction rate per field per day (v1 §1.3 log). | A spike means the snapshot cache is stale — fix the cache, not the model. | Monitored daily; spike threshold pre-agreed before any A/B. |
| **Disagreement-gate rate + gate precision** | % of queries gated (D1–D4); of gated queries, % where the LLM's top-1 differs from Arm 4's *and* humans agree with the LLM. | If gate precision is low, the LLM is churning rankings humans reject. | Report; no bar — but if gate rate <10% the mechanism is niche, and if gate precision <50% the LLM layer is harmful on its slice. |
| **Latency (p95)** | End-to-end + split (retrieval / feature join / re-ranker / verifier). Measured on a warm snapshot cache. | Household joins add a per-household lookup; disagreement-gating adds LLM calls only on the gated slice. Both must fit the production budget. | Within production budget (confirm the number with Mark — not assumed here); breach → shed to cached fallback (§6). |
| **Staleness of the household rate** | Median age of the `daily_use` estimate; % of queries whose rate is >90 days old. | A stale rate is a wrong horizon → wrong effective price. | Report; refresh cadence set from the pilot (do not assume weekly is enough). |
| **Fresh attach / basket size** (online guardrail) | Fresh-category attach rate and basket size vs control. | Over-penalising perishables craters the basket (v1 §10.3). | Must not fall (§6). |
| **Price fairness** | Unit-price distribution of top results vs control; % of top-1s that are the most expensive item. | Do not up-rank the most expensive item under the guise of "best". | Monitored; pre-agreed threshold before A/B. |

**Statistical rigour:** paired tests for 5-vs-1 and 5-vs-4 on the primary metric; CIs, not point gains; slices and primary metric pre-registered before looking at results. Error analysis is mandatory: sample 100 failures of Full v2 and classify (stale snapshot? missing expiry? servings parse failure? horizon wrong? teacher label noise? gate error?) — the taxonomy is what makes the paper credible.

---

## 6. Guardrails (offline + online)

Adopt v1 §10.3 in full, plus v2 additions. **Online A/B only if the offline win (§5.2) holds.** Randomise by user (or by query — pre-specify, do not switch mid-test), 1–2 pilot stores/regions first, slice-only (fresh-superlative / value / substitution-triggered queries), ≥2–3 weeks to cover promo cycles.

| Guardrail | Rule / threshold |
|---|---|
| Allergen / dietary violation in surfaced substitutes | **Zero tolerance.** Hard filter before ranking (catalog tags only, never LLM-inferred). Any confirmed violation → immediate rollback of the substitute branch. |
| Spoilage complaints / "arrived near expiry" | Must not increase vs control; monitor fresh return/refund rate. Increase beyond the pre-agreed threshold → rollback. |
| OOS rate in top-5 | Must not increase (system should reduce surfacing OOS items). |
| Fresh attach / basket size | Must not fall. Over-penalising perishables is a failure, not a win. |
| Latency p95 | Within production budget (confirm the number); breach → rollback or shed the household join to a cached department-default fallback. |
| Price fairness | Do not systematically up-rank the most expensive item; monitor unit-price distribution vs control. |
| Hint staleness / false-"best" rate | Verifier drop/correction rate monitored daily; spike → fix the cache, not the model. |
| **Household-rate staleness / error (v2)** | If `daily_use` is >90 days old or estimated from n<3 orders without shrinkage, the explanation must not present the effective price as personalised. Monitor the share of queries served on stale rates; a rise triggers a refresh, not a model change. |
| **Household-inference privacy (v2)** | Household rates are used only for ranking for that household, only where permitted (Check B2). No household inference is surfaced to another household, and no household-size tier is displayed to the shopper. If consent does not cover it, that slice is excluded — do not work around consent with a proxy. |
| **Abstention honesty (v2, (d) guardrail)** | Freshness claims are suppressed when `source_level ∈ {category_constant_only, missing}`; personalised-value claims are suppressed when `horizon_source = department_default`. A suppressed claim is not replaced by a vaguer claim that implies the same thing. |
| Rollback | Any breach triggers pre-agreed rollback to control for the affected slice (substitute branch alone if substitute-specific; whole treatment if freshness/price). Rollback path tested before launch. |

**Safety audit before any online step:** human audit of 200–500 top-1 results for allergen/dietary + "would a shopper agree this is the freshest / best value for *their* household?" — split by `horizon_source`. If the behaviour-estimated slice passes but the department-default slice does not, the launch slice is the behaviour-estimated slice only.

---

## 7. Assumptions register — what is speculative, and how Week 1 verifies it

Do not assume any Walmart internal system exists. Each assumption below names its Week 1 verification. If a verification fails, the scope decision in §3.3 applies — the assumption is not worked around.

| # | Assumption | Why it matters | How Week 1 verifies it | If false |
|---|---|---|---|---|
| S1 | A household identifier can be joined to queries and to orders | Without the join, B1/B2 cannot be computed at all | Check B1: attempt the join on a sampled store × 90 days; report join rate and the reason for misses (guest, in-store, cash) | V2 collapses to v1; no household arm |
| S2 | Order history may be used for ranking personalisation (consent) | Using it without permission is a privacy failure, not a modelling choice | Check B2: confirm with Mark / legal what is permitted, for which customers | Permitted slice only; re-scope the pilot to it |
| S3 | Household size / tier is available for a material share | Tier rates are the fallback when behaviour estimation is too sparse | Check B2: coverage % + source + consent | Tier arm dropped; behaviour-or-default only |
| S4 | Repeat-purchase intervals estimate `daily_use` (households use at a stable rate) | If intervals are driven by promos / stock-ups, the rate is noise | Check B1: interval distribution, promo sensitivity, shrinkage test — does a rate estimated on months 1–2 predict months 3–4 depletion? | Rate is department-default only; v2's personalisation claim is dropped |
| S5 | `servings_per_pack` is parseable for ≥70% of fresh SKUs in ≥2 departments | Without servings, `days_needed` cannot be computed | Check B3: parse coverage by department + failure mode | Exclude that department from v2 value evaluation |
| S6 | SKU shelf-life (not lot expiry) is available per SKU | V2's freshness input is SKU shelf-life; without it even the mitigated signal is gone | V1 Check 1: source level per department (Walmart.com already shows "Shelf life: 7 days" on some pages — that is public evidence for *some* SKUs, not a guarantee for the sampled stores) | No freshness input at all; v2 is value-only (pack-size) or stopped |
| S7 | Lot-level expiry is *not* assumed to exist for search ranking | V2 is designed to survive its absence; assuming it exists would re-introduce the v1 kill shot | V1 Check 1: lot coverage %; FEFO/picking data is not assumed to be joined to search — verify whether the join exists or would need to be built | If lot data *does* exist and is joinable, v1's full freshness hint is back on the table — record it; do not silently upgrade v2's claim |
| S8 | Query logs contain fresh-superlative volume worth powering an evaluation | Without volume, the pilot is synthetic and the A/B is underpowered | V1 Check 2: real volume for `freshest \| best value \| cheapest per \| longest lasting` per week | Report honestly; contribution is dataset + method, A/B may not be powered |
| S9 | Allergen/dietary tags are verified and trusted | Substitute ladder is blocked without them (v1 §6.2) | V1 Check 4: coverage % + who maintains them + validation | Ladder blocked until tags are verified; offline evaluation on the verified subset only |
| S10 | No internal team already runs household-personalised value ranking or disagreement-gated ranking | Otherwise v2 is "first published evaluation", not "first system" | Check B5: ask Sparky / fresh / search teams + expiry-picking estate owner; record who was asked and when | Adjust framing before writing; do not claim "first system" |
| S11 | A historical (store, timestamp) snapshot can be reconstructed for labelling | Without it, snapshot-bound training data cannot be built | V1 Check 5: reconstruct one historical snapshot and verify price/stock/fields match the audit table | Snapshot-bound training cannot be built; stop modelling until it can |
| S12 | The thresholds in this document (flip ≥15–20%, κ 0.4, ΔMAP +3, behaviour coverage ≥50%) are acceptable | They are priors, not findings — the pilot/ablation must be judged against numbers fixed *before* seeing results | Mark confirms or replaces each threshold before the pilot / ablation runs; record the confirmed numbers in the audit table | Use Mark's numbers; do not proceed with unconfirmed thresholds |

---

## 8. Decision tree for Mark (what happens next)

1. **Approve / adjust / stop the tightened audit (§3 + v1 5 checks)?** The audit is 1–2 weeks, no modelling. Week 1: v1 Checks 1–3 + B1–B4 + start B5. Week 2: Check 4 + A1 + B5 + pilot gating.
2. **Confirm the thresholds** (S12): flip-rate bar, κ bar, ΔMAP bar, coverage bars. Without confirmed thresholds the pilot's kill/confirm calls are not pre-registered.
3. **Confirm the data owners / source systems** for expiry, stock, price, query logs, order history — no system names are assumed in this document.
4. **Confirm the consent question** (S2) — who decides whether order history may be used for ranking personalisation.
5. Only if the audit + pilot pass (§3.3, §4.3): build the full FreshSuperHints v2 dataset (~2–5k queries, snapshot-bound, household-profile-labelled) and run the pre-registered ladder (§5). Then, only if §5.2 holds: online A/B under §6 guardrails.

**Estimated shape (not a commitment):** audit 1–2 weeks; pilot 2–3 weeks; baselines + Zhu replication 2–3 weeks; full v2 student + evaluation 4–6 weeks. Re-estimate after the audit — the audit is the main source of schedule risk.

## 9. What this document does not do

- It does not re-litigate v1's novelty verdict (NOVEL narrowly, borderline, ~55%) — it designs the test that would prove or kill a strengthened v2.
- It does not claim the gap-hunter's proposals (not seen by this agent) are any of (a)–(e) as worded here — (a)–(e) are assessed as specified in the task; if the gap-hunter's actual wording differs, the §1 table should be re-mapped to it, not assumed to match.
- It does not specify Walmart-internal system names, table names, or API endpoints — those come from the audit.
- It does not set final hyperparameters (`tau`, `HORIZON_REF`, ladder weights, relaxation thresholds, gate thresholds) — it gives priors and the procedure to fit them on pilot labels.
- It does not authorise an online launch — that requires the offline win (§5.2), the safety audit (§6), and pre-agreed guardrails.
- It does not present snapshot-bound evaluation or the bulk-perishable trap as discoveries — both are established practice / EPA–NIST guidance.
