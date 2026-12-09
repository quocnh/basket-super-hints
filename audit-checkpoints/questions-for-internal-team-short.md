# Questions for the internal team — BasketSuperHints audit checks (short, paste-ready)

**Project:** BasketSuperHints (v2). **Purpose:** these four checks decide whether the idea is worth building. No modelling until all four have a recorded outcome. Nothing here touches a public dataset — all checks run on internal Walmart tables only.
**Full version with who-to-ask, data needed, and confirm/kill bars:** `questions-for-internal-team.md` in this same folder.

---

## Check 1 — Do shoppers actually search for baskets? (Ask: search / query-logs team)

1. In grocery search logs, last 90 days, how many queries combine a superlative (best / cheapest / freshest / longest lasting) with a basket intent ("weekly shop", "basket", "for taco night", "for four", "under $40")? E.g. "best weekly shop for a family of four".
2. Which table holds those queries, and can it be split by store and by week?
3. What share of grocery superlative queries are multi-item (basket) vs single-item? E.g. out of 1,000 "best" queries, how many ask for a whole shop vs one product?
4. Which departments (produce, meat, dairy, bakery), and are the top queries head or long tail?
5. Is there enough weekly volume to run an evaluation or A/B test? E.g. at least a few hundred such queries per week.

**Confirms:** real weekly volume. **Kills:** volume near zero — then this is an assistant feature, not a search problem.

## Check 2 — Does anyone inside Walmart already do this? (Ask: S2SRec2 owners, Sparky owners, expiry-picking owners)

1. Do you already run household-personalised value ranking? E.g. two shoppers searching "best milk" see different top results because one household drinks milk fast and the other slowly.
2. Do you already run disagreement-gated ranking — an LLM used only where two rankers disagree? E.g. the word-based and numbers-based rankers pick different #1 items, and only then does the LLM step in.
3. Do you use a consumption-rate or repurchase-hazard model in ranking? E.g. a model predicting days until a household finishes a pack, used to rank a smaller pack above a bulk pack.
4. Do you already run constrained basket selection — picking a set of items together under budget, spoilage, and allergen constraints? E.g. "groceries for the week under $40, no peanuts" returns a full set that fits.
5. If yes to any: what exactly, and since when? (One line each.)

**Confirms:** no duplicate found. **Kills the "first system" claim:** any of these already runs in production. Please record who was asked and when.

## Check 3 — Does the right answer change by household? (Ask: order-history / transaction data team, plus catalog team)

1. Can we join household order history (last 90 days) to the catalog on household x SKU or department, with pack servings, net quantity, SKU shelf-life, and price? E.g. household H bought milk 4 times in 90 days; the catalog says that pack has 8 servings and a 7-day shelf life.
2. For each household x SKU/department, can we estimate daily use — quantity per order divided by days between repeat orders, median over the last 3–6 repeat orders? E.g. a household buys 2 litres of milk every 5 days, so daily use is 0.4 litres.
3. What share of households have 3+ repeat orders of the same SKU? Of the same department?
4. Take three profiles — slow 1-person, medium 2-person, fast 5-person — does the cheapest item per *consumed* ounce change between them, and in what share of sampled queries? E.g. for "best milk for my family", the slow household's cheapest per consumed ounce is the small pack, the fast household's is the bulk pack.
5. What share of fresh SKUs have a parseable servings-per-pack, by department?

**Confirms:** the top pick changes in at least 15% of sampled queries, and at least half of pilot queries have a behaviour-estimated rate. **Kills:** the top pick almost never changes, or fewer than 20% of pilot queries have a behaviour-estimated rate.
**Also ask legal (Week 1):** is using order history for ranking personalisation permitted, and does it need opt-in?

## Check 4 — Do the two ways of ranking actually disagree? (Ask: search ranking / evaluation team)

1. Can we build two rankers on the same sampled queries: (a) words only — semantic hints, no computed features; (b) computed features only — effective price per consumed ounce, spoilage risk, pack size, household use rate, no LLM? E.g. for "best value milk", (a) picks the bulk pack by the words, (b) picks the smaller pack by the numbers.
2. How often do they pick a different #1 item? E.g. out of 100 queries, a different #1 in 25 of them.
3. On a labelled sample, how often do they disagree *and* at least one of them is wrong? E.g. in 15 of those 25 disagreements, a human judge says one pick is wrong — those are the cases where the LLM could help.
4. Is that enough disagreements to power a paired test — can we actually measure whether the LLM layer helps? E.g. 15 wrong disagreements is enough to detect a gain; 2 is not.
5. What share of queries would the LLM gate fire on? E.g. 25% — in the healthy 10–60% range.

**Confirms:** disagreements are common enough to measure. **Narrows:** gate fires on fewer than 10% (too niche) or more than 60% (not saving cost). **Kills the LLM layer:** they rarely disagree, or never disagree where one is wrong.

---

## What to send back

One row per check: check name · outcome (confirm / kill / narrow) · the number that decided it · tables used · who was asked (Check 2) · date run. That table is the audit deliverable — then, and only then, the 200-query pilot.
