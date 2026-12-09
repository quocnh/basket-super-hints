# Questions for the internal team — BasketSuperHints audit checks

**Project:** BasketSuperHints (v2), ~73% novelty. **Purpose:** these four checks decide whether the idea is worth building. No modelling until all four have a recorded outcome.
**How to use this:** copy a section and send it to the named team. Each question lists what data or person it needs, and what answer confirms or kills the check.

---

## Check 1 — Do shoppers actually search for baskets? (search logs)

**Ask:** Search / query-logs team

1. In grocery search logs for the last 90 days, how many queries combine a superlative word — best, cheapest, freshest, longest lasting — with a basket or multi-item intent, like "weekly shop", "basket", "for taco night", "for four", "under $40", "restock", or "meals for the week"?
   *Example: "best weekly shop for a family of four" or "cheapest basket under $40".*
2. Which table holds those queries, and can it be split by store and by week?
   *Example: a query-log table with columns like query text, store id, and timestamp.*
3. What share of all grocery superlative queries are multi-item (basket) vs single-item?
   *Example: out of 1,000 "best" grocery queries, how many ask for a whole shop vs one product like "best apples"?*
4. Which departments do they fall in — produce, meat, dairy, bakery — and are the top queries head queries or long tail?
   *Example: "best weekly shop" (head, repeated often) vs "cheapest basket for taco night for six" (tail, rare).*
5. Is there enough weekly volume to run an evaluation or A/B test on this kind of query?
   *Example: at least a few hundred such queries per week, so a test can reach a result.*

**Confirms:** real, non-trivial weekly volume. **Kills:** volume near zero — then this is an assistant feature, not a search problem.

---

## Check 2 — Does anyone inside Walmart already do this? (S2SRec2 / Sparky / expiry picking)

**Ask:** owners of S2SRec2, owners of Sparky, and whoever owns the expiry-based picking work

1. Do you already run household-personalised value ranking in production or in development?
   *Example: two shoppers searching "best milk" see different top results because one household drinks milk fast and the other slowly.*
2. Do you already run disagreement-gated ranking — an LLM used only where two rankers disagree?
   *Example: the word-based ranker and the numbers-based ranker pick different #1 items, and only then does the LLM step in to decide.*
3. Do you use a consumption-rate or repurchase-hazard model in ranking?
   *Example: a model that predicts how many days until a household finishes a pack, used to rank a smaller pack above a bulk pack.*
4. Do you already run constrained basket selection — picking a set of items together under budget, spoilage, and allergen constraints?
   *Example: a shopper asks for "groceries for the week under $40, no peanuts", and the system returns a full set of items that fits the budget and the allergy rule.*
5. If yes to any of the above: what exactly do you run, and since when? (One line each.)

**Note:** Mark's own view is that no such feature exists in search, and a public check of walmart.com and Sparky found none. This check still closes only when the owners confirm it — please record who was asked and when.

**Confirms:** no duplicate found. **Kills the "first system" claim:** any of these already runs in production.

---

## Check 3 — Does the right answer change by household? (order history)

**Ask:** order-history / transaction data team, plus catalog team

1. Can we join household order history (last 90 days) to the product catalog on household × SKU or department, with pack servings, net quantity, SKU shelf-life, and price?
   *Example: household H bought milk 4 times in 90 days; the catalog says that milk pack has 8 servings and a 7-day shelf life.*
2. For each household × SKU/department, can we estimate daily use — quantity per order divided by days between repeat orders, median over the last 3–6 repeat orders?
   *Example: a household buys 2 litres of milk every 5 days, so daily use is 0.4 litres.*
3. What share of households have 3 or more repeat orders of the same SKU? Of the same department?
   *Example: 40% of households bought the same milk at least 3 times; 70% bought something in dairy at least 3 times.*
4. If we take three household profiles — a slow 1-person household, a medium 2-person household, and a fast 5-person household — does the cheapest item per *consumed* ounce change between them? In what share of sampled queries?
   *Example: for "best milk for my family", the slow household's cheapest per consumed ounce is the small pack, but the fast household's is the bulk pack — the answer flips.*
5. What share of fresh SKUs have a parseable servings-per-pack, by department?
   *Example: 80% of dairy SKUs list servings, but only 30% of produce SKUs do.*

**Note:** Mark's own view is that shoppers probably do not adjust pack size for spoilage today. The data still has the final say.

**Confirms:** the top pick changes across households in at least 15% of sampled queries, and at least half of pilot queries have a behaviour-estimated rate. **Kills:** the top pick almost never changes, or fewer than 20% of pilot queries have a behaviour-estimated rate.

**Also ask legal (Week 1):** is using order history for ranking personalisation permitted, and does it need opt-in?

---

## Check 4 — Do the two ways of ranking actually disagree? (disagreement audit)

**Ask:** search ranking / evaluation team

1. Can we build two rankers on the same sampled queries: (a) one that only reads the words — semantic hints, no computed features; and (b) one that only uses computed features — effective price per consumed ounce, spoilage risk, pack size, household use rate, no LLM?
   *Example: for "best value milk", ranker (a) reads "best value" and picks the bulk pack; ranker (b) computes price per ounce actually drunk and picks the smaller pack.*
2. How often do they pick a different #1 item? (Any of: different top-1; top-1 differs between slow and fast households; the superlative is ambiguous, e.g. "cheapest per oz" vs "cheapest per consumed oz"; or the cheapest-per-oz item has high spoilage risk while another is cheaper per consumed ounce.)
   *Example: out of 100 queries, they pick a different #1 in 25 of them.*
3. On a labelled sample, how often do they disagree *and* at least one of them is wrong?
   *Example: in 15 of those 25 disagreements, a human judge says one ranker's pick is wrong — those 15 are the cases where the LLM could help.*
4. Is that number of disagreements large enough to power a paired test — i.e. can we actually measure whether the LLM layer helps?
   *Example: 15 wrong disagreements is enough to detect a gain; 2 is not.*
5. What share of queries would the LLM gate fire on?
   *Example: the gate fires on 25% of queries — in the healthy 10–60% range.*

**Confirms:** disagreements are common enough to measure, and the gate recovers most of the gain an ideal gate would get. **Narrows:** the gate fires on fewer than 10% of queries (too niche) or more than 60% (not saving cost). **Kills the LLM layer:** they rarely disagree, or never disagree where one is wrong.

---

## What to send back

One row per check: check name · outcome (confirm / kill / narrow) · the number that decided it · tables used · who was asked (Check 2) · date run. That table is the audit deliverable — then, and only then, the 200-query pilot.
