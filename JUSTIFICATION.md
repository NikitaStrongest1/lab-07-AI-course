# JUSTIFICATION — which route, and why

All numbers below are from my own run of `lab07_three_routes.ipynb` (also in `results.json`): γ = 0.95,
score = exact expected discounted return from start stock 5 in the endless shop, ten seeds (0–9),
Q-learning with the default step rule α = 0.5 / (1 + n/50), ε = 0.2, sweep with 30 episodes of 100 days
per level unless stated otherwise. "Lecture shop" means fee K = 0; "fee shop" means K = 100 tenge.
Times (sec/run) are from my machine and are indicative only.

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (value iteration's
one-step lookahead `Q = R + γ·P·V`, computed as `(p_next @ v).T`, with illegal orders set to −∞),
`epsilon_greedy` (with probability ε a uniform order among the legal ones, otherwise the argmax over
legal orders) and `q_update` (move `Q(s,a)` by α towards `r + γ·max over legal a' of Q(s',a')`). The shop,
the drivers (looping, stopping, step-size decay, resets), the sweep route and the scoring were supplied.

**Checks.** `check_bellman_backup` passed all three tests: V = 0 gives Q = R; V = const gives R + γc
(so I sum over the next state and the rows of P sum to one); and a lumpy V matches an expectation computed
directly from `day_outcome` (so the axes of P are right). `check_q_learning` passed: ε = 0 returns the best
legal order, ε = 1 spreads over legal orders only, ε = 0.2 picks the greedy order 80–93 % of the time,
and one update gives exactly 18.7 and touches no other entry. What they **do not** test: that value
iteration converges to the optimum (that is shown by the run: 386 sweeps, and Q-learning never scores above
it), whether Q-learning's greedy policy is good, or how the truncation at day 100 is handled (that is done
in the supplied driver, which always bootstraps).

**Held identical.** All three routes in each table used the same `ShopParams` object, the same γ = 0.95
(`GAMMA` in Part 1), the same `score_policy` and the same `SEEDS = range(10)`; `compare_strategies` passes
exactly these to each route (Parts 3 and 4b). **Not identical: the information and the days.** Value
iteration used 0 days but the full table P, R (25,476 expected backups on the lecture shop); the sweep
used 33,000 simulated days; Q-learning used 100,000 days. Part 4c removes that difference between the two
sample-based routes by giving them the same budget.

## 2. Why each route behaves as it does

**Value iteration — Bellman optimality and contraction.** With γ < 1 the Bellman optimality backup is a
γ-contraction, so repeating it converges to the unique V*, and the greedy policy on V* is optimal. Expected:
an exact optimum that no other policy beats, at the cost of needing P and R. Confirmed: on the lecture
shop it stopped after 386 sweeps at 8,460.2 tenge and no run of any route scored higher; on the fee shop
it found 7,123.3. The number of sweeps follows from γ = 0.95: the error shrinks by 0.95 each sweep, so
many sweeps are needed for a 1e-6 tolerance. **Where it stops applying:** when P is not known or is wrong
(demand changed, new product), the "optimum" is optimal for the wrong shop; and for very large state
spaces (many products, several shelves) the table and each sweep become too large.

**Order-up-to sweep — search inside a restricted policy family with Monte-Carlo estimates.** It can only
be as good as the best rule of the form "top up to S". Theory of inventory says that with no fixed order
cost a base-stock rule is optimal, but with a fixed cost the optimal rule is (s, S): wait until stock is
low, then order a batch. Expected: zero regret at K = 0, a structural gap at K > 0 that no number of days
can close. Confirmed: at K = 0 the sweep picked level 4 on all ten seeds, regret 0.0, the same policy value
iteration found ("order up to 4 when stock ≤ 3" is exactly order-up-to-4). At K = 100 value iteration's
policy is "order up to 5 when stock ≤ 2", which is not in the family, and the sweep's regret is 352.1
(it again picked level 4, the best of the family; 4a shows the same 352.1). Part 4a shows the gap growing
with the fee: 54.3 at K = 50, 983.3 at K = 200, 2,864.5 at K = 400. **Where it stops applying:** whenever
the optimal policy is outside the family (fixed costs, lead times, perishable goods); and with very few
episodes the noisy means can pick a wrong level (4c: at 2,200 days the mean regret is 370.9 and the worst
seed 540.3, above the 352.1 of the best level).

**Q-learning — stochastic approximation of the Bellman optimality equation from samples.** Each update is
a noisy sample of the same backup value iteration computes exactly; with every pair visited infinitely
often and decaying step sizes it converges to Q*. It needs no model, but it needs many days, and its
result depends on the seed. Expected: regret that falls with the days, a spread across seeds, and no
structural gap because it searches over all policies. Confirmed: in 4c the mean regret falls from 844.1
(1,000 days) to 330.4 (3,000), 136.0 (10,000) and 81.1 (30,000); seed 0 with 100,000 days on the lecture
shop found the optimal policy exactly (regret 0.0). It is not monotone: at 100,000 days the mean regret is
81.8, about the same as 81.1 at 30,000, and the sd is 86.7 — with ε = 0.2 rarely-visited states
(high stock, which the good policy avoids) still have poorly estimated Q values. **Where it stops
applying:** when days are expensive (100,000 days ≈ 274 years of a real shop), when the shop changes faster
than it learns, and when exploration (20 % random orders) is too costly to do in a real shop.

## 3. What was measured

Conditions: as at the top of this file. Everything is reproducible: the seeds are fixed, the code is in the
notebook, and `results.json` has every number below.

**Lecture shop (K = 0), Part 3.** Optimum 8,460.2.

| route | runs | score mean | sd | min | max | regret mean | env steps | backups |
|---|---|---|---|---|---|---|---|---|
| order-up-to sweep | 10 | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 |
| value iteration | 1 | 8,460.2 | 0.0 | — | — | 0.0 | 0 | 25,476 |
| Q-learning (100k days) | 10 | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 |

**Fee shop (K = 100), Part 4b.** Optimum 7,123.3.

| route | runs | score mean | sd | min | max | regret mean | env steps | backups |
|---|---|---|---|---|---|---|---|---|
| order-up-to sweep | 10 | 6,771.2 | 0.0 | 6,771.2 | 6,771.2 | 352.1 | 33,000 | 0 |
| value iteration | 1 | 7,123.3 | 0.0 | — | — | 0.0 | 0 | 25,146 |
| Q-learning (100k days) | 10 | 7,041.5 | 86.7 | 6,827.3 | 7,123.3 | 81.8 | 100,000 | 100,000 |

**Equal days, K = 100, Part 4c** (regret in tenge, ten seeds):

| days | Q mean | Q sd | Q max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 844.1 | 339.8 | 1,330.3 | 2,200 | 370.9 | 540.3 |
| 3,000 | 330.4 | 286.2 | 905.5 | 2,200 | 370.9 | 540.3 |
| 10,000 | 136.0 | 152.5 | 490.8 | 9,900 | 370.9 | 540.3 |
| 30,000 | 81.1 | 64.5 | 233.2 | 29,700 | 352.1 | 352.1 |
| 100,000 | 81.8 | 86.7 | 296.0 | 99,000 | 352.1 | 352.1 |

**Why K = 100.** In 4a it is the smallest fee at which the best order-up-to rule loses *clearly*: at K = 50
the gap is 54.3 tenge, smaller than Q-learning's seed spread on the lecture shop (sd 41.5) and on the same
order, so it would not be a finding; at K = 100 the gap is 352.1, about four times Q-learning's sd at
that fee (86.7). It is also a modest, realistic fee (half the margin of one unit, 200 tenge), so the
comparison is not won only by making the fee extreme. At larger fees (200–400) the gap only grows, so the
conclusion "the sweep's family is too narrow" would only get stronger.

**Why regret and not the score.** The optimum changes with the fee (8,460.2 vs 7,123.3), so raw scores
from different shops cannot be compared, and with large fees scores can be negative, so percentages are
meaningless. Regret is "tenge lost against the best possible policy in *this* shop" and is comparable
across routes and shops. **Why the same seeds.** So that the difference between routes is not partly a
difference in luck: every random route faces the same ten demand streams, and the spread (sd, min, max)
tells me how far a single run can be trusted.

## 4. The choice, and what would reverse it

**Recommendation: value iteration**, for a shop manager who **knows the demand distribution and the costs**
— for example from sales records of past years — and can therefore write down P and R. For this manager a
day of experience is a real day of business: a bad order costs real tenge and 100,000 days is about 274
years. Value iteration uses **zero** days, takes 0.01 s per run on my machine, and gives the exact optimum.

Against the alternatives: on the fee shop it beats the order-up-to sweep by **352.1** tenge of expected
discounted profit (the sweep's best possible rule cannot reach (s, S) behaviour) while the sweep also
needs 33,000 simulated days; and it beats Q-learning by **81.8** tenge on average (worst seed 296.0) while
Q-learning needs 100,000 days and has a spread of 86.7 between seeds. On the lecture shop (K = 0) the sweep
ties with value iteration (regret 0.0) and Q-learning trails by 39.2.

**What would change the recommendation.**

- *The table is not known* (new product, new location, demand unknown) → value iteration cannot be run.
  Then: if there is **no delivery fee** and a simulator can be built, the **order-up-to sweep** is the
  simplest and is optimal (regret 0.0 at K = 0 with 33,000 simulated days, sd 0.0). If there **is a fee**,
  **Q-learning**, because the sweep's 352.1 gap is structural; but only if the days are cheap (a
  simulator, not the real shop) and plentiful: in 4c Q-learning needs about 3,000 days to beat the sweep's
  mean (330.4 vs 370.9, and with sd 286.2 that is not yet clear) and about 10,000 days to beat it clearly
  (136.0 vs 370.9).
- *Very small budget of days* (≈1,000–2,000 days, i.e. a few years of the real shop) → the **sweep**: at
  1,000 days Q-learning's mean regret is 844.1 (worst 1,330.3) against the sweep's 370.9 (worst 540.3).
- *No fee and the manager wants a simple rule to follow by hand* → order-up-to-4 is enough.
- *Demand changes over time* → a fixed VI policy goes stale; a learner that keeps updating (Q-learning
  with a constant step size) or re-running VI on re-estimated demand would be preferred.

## 5. What this comparison cannot settle

- **One shop, two fees.** I measured one demand distribution, one capacity, γ = 0.95 and two fees
  (0 and 100; 4a only for the sweep vs VI). I do not know how the ranking of the sample-based routes looks
  for other demand shapes, lead times or bigger state spaces where a full table is impractical.
- **Ten seeds.** Many differences between Q-learning budgets are inside the seed spread: 81.1 (30,000
  days, sd 64.5) vs 81.8 (100,000 days, sd 86.7) is no difference at all, and at 3,000 days Q-learning's mean
  (330.4) is below the sweep's (370.9) by less than its own sd (286.2), so that "win" is not a finding.
  The large gaps (sweep 352.1 vs VI 0.0 at K = 100, which has sd 0.0) are well outside the noise.
- **Learner settings not varied.** I used the default α = 0.5, half-life 50 and ε = 0.2 only. The README
  reports that a constant α = 0.1 behaves very differently, so Q-learning's numbers are for this setting,
  not for "Q-learning" in general. Likewise the sweep always used 30 episodes in Parts 3–4b.
- **The model is assumed correct.** Value iteration's 0.0 regret is measured with the same table it was
  given. If the real demand differs from `demand_probs`, its real regret is unknown; this comparison
  cannot measure that.
- **Time** (sec/run) is from one machine and one run each.

**Next runs to make the ranking more reliable:** more seeds (e.g. 50) for the 3,000–30,000-day budgets; a
small sweep over ε and the half-life; value iteration on a *misspecified* table (e.g. demand shifted by one
unit) scored on the true shop; and a second fee (200). This tempers §4: the recommendation of VI is solid
*given a correct table*; the choice between the sweep and Q-learning when there is no table depends on
the budget and is only clear at the extremes of 4c.

## 6. AI-use declaration

I used Claude as an AI assistant only to help with the implementation of the three functions: bellman_backup, epsilon_greedy and q_update. It provided code suggestions for these functions.
What I did myself: I independently completed the analysis, interpreted the results, developed all arguments and conclusions, and wrote the explanations in this document and DECOMPOSITION.md. I also ran the notebook in Google Colab from beginning to end, checked that both checks passed, chose the fee K = 100 after reading Part 4a, and verified every number in this document against my notebook's output and results.json.
All analysis, interpretations and conclusions are my own work. AI assistance was limited to code implementation of the three functions.
