# Check 3 — Household-flip rate (hazard-variance check)

**Idea:** BasketSuperHints v2 (accepted at ~73% novelty, 2026-11-28)
**Status: Awaiting Mark's internal data — no result yet**

## What this check is

v2's core mechanism is the **household consumption hazard**: the "best value" item should depend on how fast a household actually uses things up. A big pack of milk is a bargain for a fast-using family of five, but a waste for a single person who throws half of it away — so the effective price per *consumed* ounce differs by household.

This check tests whether that is real in the data. Take three household profiles — a slow 1-person household, a medium 2-person household, and a fast 5-person household — and see whether the best-value answer actually changes between them. The share of query sets where the winner changes is the **household-flip rate**.

## Why it matters

This is v2's mechanism. If a slow household and a fast household should get the same top-1 answer, personalisation adds nothing and v2 collapses back to v1's simple bulk rule. If the flip rate is real, the household hazard is doing work no plain feature can do.

## The exact question it answers

Does the correct "best value" answer actually change by household — or is the household hazard a category constant?

## What internal data to use

- **Source 1:** `[your table: basket / order history, last 90 days]` — joined on household × SKU/department.
- **Source 2:** `[your table: product catalog — pack servings, net qty, SKU shelf-life, price]`.
- The household identifier must join to both queries and orders. Whether using order history for ranking personalisation is permitted, and whether it requires opt-in, is a Week 1 question for Mark / legal — do not assume it. If consent does not cover it, the behaviour-estimated slice is limited to whatever is permitted, and the pilot must be re-scoped to that slice.
- No lot-level expiry date is required. The signal is pack-size × SKU shelf-life × household consumption rate — all SKU- or household-level.
- No table names are assumed here. Fill in the real tables when you run the check.

## Steps

1. **Estimate each household's daily use** for each household × SKU/department: `daily_use = qty per order / days between repeat orders`, median over the last 3–6 repeat orders, shrunk at least 50% toward the department mean when there are fewer than 3 repeat orders. With 0 repeat orders, use the department default and mark `horizon_source = department_default`. Never present a 1-order estimate as personalised.
2. **Check coverage:** % of households with ≥3 repeat orders of the same SKU; % with ≥3 of the same department; % of pilot-eligible queries whose household meets the ≥3 threshold. Split by `horizon_source` (behaviour-estimated / household-size tier / department default).
3. **Run the flip test:** fix a panel of 3 household profiles from the estimated rates (slow 1-person at the 25th percentile, medium 2-person, fast 5-person at the 75th percentile — percentiles from your data, not invented). On a sampled query set, compute `effective_unit_price(h,d) = unit_price(d) / consumable_fraction(h,d)` for every candidate, where `consumable_fraction = clip(days_available / days_needed, 0, 1)` and `days_needed = servings_per_pack / daily_use`. Report the **household-flip rate**: % of sampled query sets where the cheapest effective price changes across the panel.
4. **Also check servings coverage:** % of fresh SKUs with parseable `servings_per_pack`, by department. If servings are unparseable for more than 50% of SKUs in a department, exclude that department from the value evaluation — do not impute servings.

## Confirm bar (pass)

- Flip rate **≥15%** on the sampled set, **and**
- **≥50%** of pilot-eligible queries have a behaviour-estimated rate (or ≥50% have a tier rate).

## Kill bar (fail)

- Flip rate ≈ 0 (effective price barely varies by household), **or**
- **<20%** of pilot-eligible queries have a behaviour-estimated rate.

If shelf-life is a category constant *and* pack sizes do not vary, the claim narrows to "household value / pack-size personalisation", not "freshest" — report it as such. If both the behaviour and tier routes fail, v2 collapses to v1 with department defaults: do not proceed to v2 modelling.

## Status

**Awaiting Mark's internal data — no result yet.** No flip rate has been computed and no coverage numbers have been recorded.

**Mark's view (2026-12-07, voice call):** he does not expect a strong spoilage-adjustment signal in the data — shoppers do not appear to change quantities because of spoilage concern. This is a judgement, not a measured outcome; the flip-rate test still needs to be run on order history to confirm or refute it. If the test confirms a near-zero flip rate, the claim narrows to household value / pack-size personalisation, not "freshest".
