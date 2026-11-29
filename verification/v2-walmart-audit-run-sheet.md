# v2 BasketSuperHints — Walmart audit run sheet (the four cheap checks)

**Date:** 2026-11-28 (Saturday evening, PST)
**For:** Mark, Data Scientist, Walmart
**Why this sheet exists:** At 2026-11-28 19:52 PST Mark clarified the priority — a novel idea that is really useful at Walmart, proven on Walmart tables he can pull from different sources and publish later, not on a public dataset. This sheet turns the four cheap tests from `verification-agent/improvement-summary.md` ("What would push it over 80%") into exact steps to run on those tables. No modelling until all four have a recorded outcome.
**Current score:** v2 BasketSuperHints ~73% (independent review, `reviewer-agent/novel-extension-v2-review.md`). If all four checks pass, the rubric moves to ~82% (criterion 5: 9 → ~16; criterion 4: 13 → ~15). If any fails, the score falls as specified in the v2 review §5 — and the fallback is the disagreement-gated behaviour × fresh fusion (~60–65%), not household-effective-price alone.
**Status:** Approved by Mark on 2026-11-28 — run these four checks on his Walmart tables. No modelling until all four have a recorded outcome.

## Ground rules (from the existing audit files)

- No Walmart system or table names are assumed anywhere in this sheet. Where a source is needed, the sheet says `[your table: …]` — fill in the real table when you run it.
- No lot-level expiry date is required for any check. v2's signal is pack-size × SKU shelf-life × household consumption rate — all SKU- or household-level.
- Household consumption estimation uses order history. Whether that use is permitted for ranking personalisation, and whether it requires opt-in, is a Week 1 question for Mark / legal — do not assume it. If consent does not cover it, the behaviour-estimated slice is limited to whatever is permitted, and the pilot must be re-scoped to that slice.
- Stop is still a live possibility: if basket volume is ~0, the hazard is a category constant, S2SRec2/Sparky already owns it, or solver-over-GBDT ties GBDT-top-k, report that honestly and stop v2 as a ranking claim.

## Check 1 — Basket-shaped superlative query volume

**Question it answers:** Do people actually search for "best basket / best weekly shop" — or is that only a chat/assistant phrasing with ~0 search volume?
**Why it matters:** Rubric criterion 5 (internal duplication unlikely + basket volume real) is v2's weakest leg at 9/20. "Best basket" may not exist as a search query at all.

| Step | Do this |
|---|---|
| 1. Source | `[your table: search query logs]` — grocery queries, last 90 days, with store + timestamp. |
| 2. Count | Weekly volume of multi-item-intent superlatives: queries containing a superlative (`best`, `cheapest`, `freshest`, `longest lasting`) **and** a basket / multi-item / occasion intent (`weekly shop`, `basket`, `for taco night`, `for four`, `under $40`, `restock`, `meals for the week`). Report the exact pattern list you used. |
| 3. Split | By single-item vs multi-item intent; by department (produce / meat / dairy / bakery); by head vs tail query. |
| 4. Record | Weekly volume, share of all grocery superlative queries, and the head-query list (for offline hint caching). |

**Confirm:** Real, non-trivial weekly volume of multi-item-intent superlatives in search logs — enough to power an evaluation / A/B.
**Kill:** Volume ~0 in search logs. Then v2 is an assistant feature, not a search paper — re-scope or stop.

## Check 2 — Internal duplication: S2SRec2 / Sparky / expiry-picking estate

**Question it answers:** Does any Walmart team already run constrained basket selection — the thing v2 claims is new?
**Why it matters:** S2SRec2 (Walmart Global Tech, SIGIR eCom'25 — set-to-set basket completion) and Sparky (occasion basket-building, expanded 30 Oct 2026) are the closest prior art, and both are inside Walmart. No literature search can close this; only asking the owners can.

| Step | Do this |
|---|---|
| 1. Ask | Owners of S2SRec2, owners of Sparky, and whoever owns the expiry-picking patent estate (Walmart Apollo is the #1 filer, 24 families). Record who was asked and when. |
| 2. Ask each | Do you already run, in production or in development: (a) household-personalised value ranking, (b) disagreement-gated ranking, (c) a consumption-rate / repurchase-hazard model used in ranking, (d) constrained basket selection with budget + spoilage + allergen constraints? |
| 3. Record | Yes / no per team per item, with a one-line description of what they actually run if yes. |

**Confirm:** No duplicate found; record who was asked and when.
**Kill (as a "first system" claim):** Any of those already runs in production. v2 becomes "first published evaluation", not "first system" — adjust the claim before writing anything.

## Check 3 — Household-flip rate (hazard-variance check)

**Question it answers:** Does the correct "best value" answer actually change by household — or is the household hazard a category constant?
**Why it matters:** This is v2's mechanism. If a 1-person slow-use household and a 5-person fast-use household should get the same top-1, personalisation adds nothing and v2 collapses to v1's bulk rule.

| Step | Do this |
|---|---|
| 1. Sources | `[your table: basket / order history, last 90 days]` joined to `[your table: product catalog — pack servings, net qty, SKU shelf-life, price]` on household × SKU/department. Household identifier must join to queries and to orders; confirm the join is permitted (see ground rules). |
| 2. Estimate the rate | For each household × SKU/department: `daily_use = qty per order / days between repeat orders`, median over the last 3–6 repeat orders, shrunk ≥50% toward the department mean when n < 3. With n = 0 use the department default and mark `horizon_source = department_default`. Never present a 1-order estimate as personalised. |
| 3. Coverage | % of households with ≥3 repeat orders of the same SKU; % with ≥3 of the same department; % of pilot-eligible queries whose household meets the ≥3 threshold. Split by `horizon_source` (behaviour-estimated / household-size tier / department default). |
| 4. Flip test | Fix a panel of 3 household profiles from the estimated rates (slow 1-person at the 25th percentile, medium 2-person, fast 5-person at the 75th percentile — percentiles from your data, not invented). On a sampled query set, compute `effective_unit_price(h,d) = unit_price(d) / consumable_fraction(h,d)` for every candidate, where `consumable_fraction = clip(days_available / days_needed, 0, 1)` and `days_needed = servings_per_pack / daily_use`. Report the **household-flip rate**: % of sampled query sets where the argmin effective price changes across the panel. |
| 5. Also check | Servings coverage: % of fresh SKUs with parseable `servings_per_pack`, by department. If servings are unparseable for >50% of SKUs in a department, exclude that department from the value evaluation — do not impute servings. |

**Confirm (audit prior, to confirm with Mark):** Flip rate ≥15% on the sampled set, and ≥50% of pilot-eligible queries have a behaviour-estimated rate (or ≥50% have a tier rate).
**Kill:** Flip rate ≈ 0 (effective price barely varies by household), or <20% of pilot-eligible queries have a behaviour-estimated rate. If shelf-life is a category constant *and* pack sizes do not vary, the claim narrows to "household value / pack-size personalisation", not "freshest" — report it as such. If both the behaviour and tier routes fail, v2 collapses to v1 with department defaults: do not proceed to v2 modelling.

## Check 4 — Disagreement audit (+ Sethi power analysis)

**Question it answers:** Do the LLM hints and the computed hints actually disagree often enough — and on cases where one of them is wrong — for the LLM layer to do work a GBDT cannot?
**Why it matters:** If they agree >90% of the time, or disagree only where both are right, the disagreement gate is decorative (Sethi et al., arXiv:2611.21651 — a gate can only act where the base was already wrong; the discordant-pair cap binds). This is the test that decides whether the LLM layer earns its place.

| Step | Do this |
|---|---|
| 1. Build the two rankers | On a sampled query set (same store × snapshot): (a) Zhu-only — semantic hints + small pointwise re-ranker, no computed features; (b) household-features-only — re-ranker + computed features including `effective_unit_price(h,d)`, `spoilage_risk(h,d)`, `consumable_fraction`, `days_needed`, `horizon_source`, no LLM hints. Use the v1 fields already specified in `implementation-agent/novel-extension.md` §6. |
| 2. Find disagreement | A query-candidate set is in the disagreement slice if any of: **D1** Zhu-only top-1 ≠ household-features-only top-1; **D2** household flip (Check 3 — top-1 differs between H-slow and H-fast on the same query/store/snapshot); **D3** ambiguous superlative (two readings, e.g. "cheapest per oz" vs "cheapest per consumed oz", imply different top-1s); **D4** bulk-perishable trap present (cheapest-$/oz candidate has `spoilage_risk ≥ 0.5` while another has `spoilage_risk < 0.2` and lower effective unit price). Thresholds 0.5/0.2 are priors, to confirm on pilot labels. |
| 3. Power analysis | Count discordant-and-wrong pairs (where the two rankers disagree *and* at least one is wrong against human labels on a labelled sample). Apply the Sethi bound: is that count large enough for a paired test to detect a gain? Report the gate rate (% of queries gated). |
| 4. Record | Gate rate, discordant-pair count, and whether the learned gate recovers most of the oracle gain and beats blending. |

**Confirm:** Discordant-and-wrong pairs are numerous enough to power a paired test; the gate recovers most of the oracle gain and beats blending.
**Kill / narrow:** Gate rate <10% means a niche optimisation; >60% means the gate is not saving cost and the design should be revisited. If disagreement is rare or never wrong, the LLM layer does no work the features cannot do — report "household features suffice; LLM hints add little" honestly.

## What to record when all four are done

One table, one row per check: check name · outcome (confirm / kill / narrow) · the number that decided it · source tables used · who was asked (Check 2) · date run. That table, not a narrative, is the audit deliverable. Then, and only then, the gated 200-query pilot (50 `freshest` / 50 `best value per oz|lb` / 50 `longest-lasting` / 50 OOS-substitute, with 50 paired household counterfactuals) — kill if the household-flip rate is <10% by human label, or Zhu performs comparably on fresh queries, or κ < 0.4. Full design: `verification-agent/v2-feasibility.md` §3–§4.

## Files this sheet rests on

- `verification-agent/improvement-summary.md` — the four tests and the ~82% rubric movement.
- `discovery-agent/novel-extension-v2.md` — v2 idea, §5 risks, §6 evidence that would prove v2.
- `verification-agent/v2-feasibility.md` — full audit checks B1–B5 + A1, pilot design, pre-registered ablation ladder (Arms 0–8).
- `verification-agent/data-audit-brief.md` — the v1 1–2 week audit (5 checks) this sheet builds on; v1 files untouched.
- `reviewer-agent/novel-extension-v2-review.md` — independent v2 review, 73%, and §5 score movement if checks fail.
