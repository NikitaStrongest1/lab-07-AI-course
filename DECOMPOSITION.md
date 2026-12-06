# DECOMPOSITION — the task in named parts, before any code
Task. Given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop (a delivery fee) changes, and recommend one route in writing.

I split it into seven subproblems. S1 and S2 are shared by everything; S3, S4 and S5 are the three routes and are independent of each other; S6 and S7 turn their outputs into evidence and a decision.

## 1. The subproblems

| # | Name | What it does (one or two sentences) |
|---|---|---|
| S1 | **Shop specification** | Fixes *which* shop is being solved: capacity, prices, costs, demand distribution, start stock, delivery fee `K`, and the discount factor γ. Produces both the simulator (one day at a time) and the transition table `P`, `R`. |
| S2 | **Scoring rule** | Given any deterministic policy, computes its exact expected discounted return from start stock 5 in the endless shop, and regret = optimum − score. It is the *only* judge of every route. |
| S3 | **Route A: order-up-to sweep** | Simulates every level S = 0..10 for a fixed number of episodes, picks the level with the best mean simulated return, and returns that order-up-to-S policy. Uses only the simulator. |
| S4 | **Route B: value iteration** | (a) *Backup*: from a value vector `V`, compute `Q(s,a) = R(s,a) + γ Σ P(s'|s,a) V(s')`. (b) *Driver*: repeat `V ← max_a Q` until no value moves more than a tolerance, then return the greedy policy. Uses only the table, no days. |
| S5 | **Route C: Q-learning** | (a) *Choice*: ε-greedy over the legal orders. (b) *Update*: move one entry `Q(s,a)` towards `r + γ max Q(s',·)`. (c) *Driver*: live `N` days, then return the greedy policy. Uses only experienced days. |
| S6 | **Experiment design and comparison** | Runs S3–S5 under the same S1 and S2 on three conditions: (i) lecture shop K = 0, (ii) a chosen K > 0, (iii) equal day budgets for S3 and S5 at that K. Repeats the random routes over the same 10 seeds and records score, spread, regret and cost (days, backups, seconds) into `results.json`. |
| S7 | **Decision and justification** | Turns the S6 tables and the principles behind each route into a recommendation for a specific kind of shop manager, the conditions that would reverse it, and what the comparison cannot settle (`JUSTIFICATION.md`). |

**Completeness check.** The task statement has five verbs: *obtain* (S3, S4, S5), *score by one rule*
(S2), *on the shop / change one condition* (S1, S6), *compare* (S6), *recommend* (S7). Each verb maps to
at least one subproblem, and each subproblem maps back to a verb, so nothing is missing and nothing
appears that the task did not ask for. **No overlap:** the routes never score themselves (only S2
scores), S6 never builds a policy (only S3–S5 do), and S7 introduces no new measurements (only S6
measures). A reader can check this by noticing that every output in §2 is produced by exactly one
subproblem.

**Why not fewer parts.** S3–S5 could be merged into one "find a policy" step, but then the thing being
compared (what each route *needs*: simulator, table, or days) would be hidden inside one box. S2 must
stay separate from the routes because if a route scored itself (e.g. Q-learning reporting its own
Q-values, or the sweep reporting its noisy mean) the comparison would not be fair. S6 is kept apart
from S7 so that the numbers are fixed before the argument is written.

Inside S4 and S5 I separate the small *rule* (backup; choice + update) from the *driver* (loop,
stopping, counting), because the rule is the part that encodes the principle and can be tested on
small cases with known answers, while the driver is the same kind of loop for both.

## 2. Inputs, outputs and data flow

| # | Inputs (name: type, shape) | Outputs (name: type, shape) | When input is wrong / result unusable |
|---|---|---|---|
| S1 | parameters: ints/floats; `demand_probs`: float vector summing to 1; `K ≥ 0`; `γ ∈ [0,1)` | `shop`: object with `step(a) → (s', r)`; `P`: float `(11 actions, 11 states, 11 states)`, rows sum to 1; `R`: float `(11, 11)`; `mask`: bool `(11, 11)`, `mask[s,a] = (s + a ≤ 10)` | reject: probabilities not summing to 1, negative costs, start stock outside 0..capacity, γ ≥ 1 (endless sum would diverge) |
| S2 | `shop`, `P`, `R`; `policy`: `(11, 11)` table (one action per state); γ | `score`: float (tenge); `regret = optimum − score`: float ≥ 0 | a policy that orders past capacity is illegal: reject rather than score it |
| S3 | simulator, γ, `episodes` per level: int, `seed`: int | `policy` (order-up-to S), `level S`: int, `days used = 11 × episodes × 100` | if two levels are within noise it may pick the wrong one; that is reported via the spread over seeds, not hidden |
| S4a | `P (11,11,11)`, `R (11,11)`, `mask (11,11)`, `V (11,)`, γ | `Q (11,11)` | must not depend on illegal entries; tested on V = 0 (→ R), V = const c (→ R + γc), and a hand-computed case |
| S4b | S4a, `tol`: float, `max_sweeps`: int | `policy` (greedy on Q, legal only), `V*`, number of sweeps, backups = sweeps × legal pairs | if not converged after `max_sweeps` → error, not a silent policy; non-finite Q on a legal pair → error |
| S5a | `Q (11,11)` with −∞ on illegal pairs, `state`: int, `ε`: float, `mask`, `rng` | `action`: int, always legal | with ε = 0 must return argmax over legal orders; with ε = 1 a uniform legal order |
| S5b | `Q`, `s, a, r, s'`, `α`, γ, `mask` | `Q` changed in place at `[s, a]` only | a 100-day calendar cut is truncation, so the update still bootstraps from `s'` |
| S5c | simulator, `N` days: int, `seed`: int, `α₀ = 0.5`, half-life 50, `ε = 0.2` | `policy` (greedy on final Q), days used = N, backups = N | too few days → states never visited keep Q = 0 → poor but legal policy; reported as regret |
| S6 | S1 for K = 0 and chosen K; S2; S3–S5; `seeds = 0..9`; `budgets = 1k..100k` | tables per condition: score mean/sd/min/max, mean regret, env steps, backups, sec/run; `results.json` | a difference smaller than the seed spread is reported as "not a finding" |
| S7 | S6 tables, principles of each route, the manager's situation | `JUSTIFICATION.md`: recommendation, reversal conditions, limits | any number not printed by S6 is not allowed |

**Data flow (in order).**

1. S1(K = 0, γ) → `shop, P, R, mask`.
2. `P, R, mask` → **S4** → `π_VI`, and S2(`π_VI`) = **optimum** (no policy can score above it under S2).
3. `shop` → **S3** (per seed) → `π_sweep`;  `shop` → **S5** (per seed) → `π_Q`.
4. Every policy → **S2** → score; score and optimum → regret.
5. Regrets, spreads and costs → **S6** table for K = 0.
6. Repeat 1–5 with the chosen K > 0 (only S1 changes).
7. At that K, S3 and S5 with equal day budgets → S6 budget table.
8. All S6 tables → `results.json` → **S7**.

```
           ┌──────── P, R ────────► S4 value iteration ──┐
S1 shop ───┤                                            ├──► S2 score ──► S6 compare ──► S7 justify
           └── simulator ─┬──────► S3 sweep ────────────┤        ▲
                          └──────► S5 Q-learning ───────┘        │
                                                        optimum = S2(π_VI)
```

Each route can be implemented from its row alone: S4 only needs `P, R, mask` and the shapes; S5 only
needs the `step` interface and the mask; neither needs to know how the other works or how S2 scores.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**

- *Same for all routes (S6):* the same shop object, the same γ = 0.95, the same scoring rule S2, the
  same ten seeds for the random routes, and the same start stock. Only the route differs.
- *What each route may use:* S3 only simulated days; S4 only `P` and `R` (zero days); S5 only
  experienced transitions `(s, a, r, s')`, never `P` or `R`. Mixing these up would make the comparison
  of "what each route needs" meaningless.
- *Legality:* every action must satisfy `s + a ≤ capacity` (S4a, S5a, S2).
- *Honesty of evidence (S7):* every number must come from the notebook's own output.
- *Order of work:* this document is committed before any notebook change.

**Assumptions, and where each one matters.**

- A1 (S1, S4): the demand distribution is known exactly and is the same every day (stationary,
  independent days). Value iteration's "exact optimum" is only exact for this table.
- A2 (S2, S4): the shop is endless with γ = 0.95, so the discounted sum is finite and the Bellman
  backup is a contraction; this is what makes S4 converge and S2 well-defined.
- A3 (S3): the best policy might not be an order-up-to rule; S3 can only find the best of that family.
  With a delivery fee I expect an (s, S) rule to beat it.
- A4 (S5): Q-learning's hyper-parameters (α₀ = 0.5 with decay, ε = 0.2) are the supplied defaults and
  are reasonable; I do not tune them, so S5's numbers are for this setting only.
- A5 (S6): ten seeds are enough to see whether a difference between routes is larger than the noise.
- A6 (S7): a day of a real shop is expensive; the simulator is a stand-in for a real shop.

**Why this split.** It follows the question the lab asks: *what does each route need, and what does
it give?* Putting the three routes side by side as separate boxes, all feeding one independent scorer,
makes "what it needs" (simulator / table / days) an input you can see and "what it gives" (regret,
cost) an output you can measure.

**Alternative split considered and rejected: split by phase — "learn", "evaluate", "report" — with all
three routes inside "learn".** It looks shorter (three parts) and mirrors the notebook's top-to-bottom
order. I rejected it because (1) it hides the difference in *inputs* between the routes, which is the
whole point of the comparison; (2) it would make it impossible to specify the inputs and outputs of
"learn" without an "if route = …" list, i.e. the routes would reappear as hidden sub-parts anyway;
(3) a bug in one route could not be tested in isolation. A second variant I rejected was letting each
route report its own quality (sweep's simulated mean, Q-learning's `max Q(5,·)`): that mixes S2 into
the routes and makes their scores incomparable (noisy vs. biased vs. exact).

**The assumption that would hurt most if wrong: A1 (a known, stationary demand distribution).**
If demand changes over time or the table `P` is not actually known, value iteration's "optimum" is the
optimum of the wrong shop, the regret of every route is measured against a wrong reference, and the
recommendation in S7 could flip toward a route that learns from days.
