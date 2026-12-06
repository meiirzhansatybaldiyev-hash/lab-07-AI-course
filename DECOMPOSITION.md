# DECOMPOSITION — the task in named parts, before any code

**The task:** given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value
iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop
changes, and recommend one route in writing.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| S1 | **Shop and scoring rule** | Fixes the shop (`ShopParams`: capacity 10, price 500, unit cost 300, demand distribution, optional delivery fee `K`) and the one rule that scores any policy: exact expected discounted return from stock 5 in an endless shop, γ = 0.95. Also defines regret = optimum − score. |
| S2 | **Order-up-to sweep** | Treats the shop as a simulator only. Tries each level S = 0..10, simulates episodes, keeps the best level. |
| S3 | **Value iteration** | Uses the model (`P`, `R`). Repeats the Bellman backup until `V` settles, then reads off the greedy policy. Its score is the optimum and the reference for regret. |
| S4 | **Q-learning** | Uses days of experience only. Chooses an order (ε-greedy), observes one day, updates one entry of `Q(s, a)`; the greedy policy of the final table is the result. |
| S5 | **Comparison under one rule** | Runs S2–S4 on the same shop, same γ, same ten seeds, scores each with S1, and records cost: env steps, backups, sec/run, and the spread (sd, min, max) across seeds. |
| S6 | **Change one condition** | Varies the delivery fee `K`: (a) how far the best order-up-to rule is from the optimum for several `K`; (b) pick one `K > 0` and rerun S5; (c) give S2 and S4 the same day budget (1,000 to 100,000). |
| S7 | **Written justification** | Turns the numbers of S5 and S6 into a recommendation with reasons, limits and sensitivity. |

**Overlap and gaps.** The only shared piece is the scoring rule, and it lives in S1 alone: S2–S4 produce
policies and never score themselves. S2, S3 and S4 differ in what they are allowed to use (simulator /
model / experience), so none of them can be replaced by another. A reader can check completeness against
the task sentence: "obtain a policy by each of three routes" = S2, S3, S4; "score by one rule" = S1, S5;
"change one condition" = S6; "recommend in writing" = S7. Each verb of the task appears in exactly one place.

**Smaller set?** S1 and S5 could be merged into one "evaluation" part. I keep them apart because S1 is a
definition (what a score is) and S5 is a procedure (how runs are repeated and costs recorded); S6 reuses S5
with a changed S1 input, which would be unclear if they were one block.

## 2. Inputs, outputs and data flow

| Subproblem | Input | Output |
|---|---|---|
| S1 | `ShopParams`, policy `π` as a probability array `(states, actions)`, γ | `score` (float, tenge); `regret = optimum − score` |
| S2 | `ShopParams` (simulator only), γ, number of episodes, seed | policy for the best level, level index |
| S3 | `p_next (actions, states, states)`, `reward (states, actions)`, `mask (states, actions)`, γ | `V (states,)`, policy `(states, actions)`, number of sweeps and backups |
| S3 inner step (backup) | `p_next`, `reward`, `mask`, `v (states,)`, γ | `q (states, actions)` |
| S4 | simulator only (no `P`, `R`), γ, days, seed, ε, step size | `Q (states, actions)` with −∞ on orders that do not fit; greedy policy |
| S4 inner steps | `q`, state, ε, `mask`, rng → order; `q`, `(s, a, r, s')`, α, γ, `mask` → `q` updated in place | an order (int); nothing |
| S5 | S2–S4, seeds `0..9`, day budget | table of score mean / sd / min / max, regret, env steps, backups, sec/run |
| S6 | `K`, list of budgets | regret versus `K`; S5 table at the chosen `K`; regret versus days for S2 and S4 |
| S7 | numbers from S5, S6 (`results.json`) | `JUSTIFICATION.md` |

**Flow.** (1) S1 fixes the shop and the scoring rule. (2) S3 runs first, because its score is the optimum
that regret is measured against. (3) S2 and S4 run on the same seeds. (4) S5 scores every policy with S1 and
collects costs. (5) S6 changes `K` in S1 and repeats (2)–(4). (6) `results.json` stores the numbers; S7 uses
only those numbers.

**Implementable alone?** Yes: each row states what the part needs and returns. S3's backup, for example,
needs only the four arrays and γ.

**When something goes wrong.** An order that does not fit the shelf is excluded by `mask` in S3 and S4 and is
never chosen. If value iteration does not settle within its sweep limit, I report that instead of using the
result as the optimum, because regret would then be measured against a wrong reference. If a route returns
a policy with a non-legal order, it is not scored. A Q-learning run is judged over all ten seeds, not on one.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- S3 may use `P` and `R`; S2 and S4 may not. This is the point of the comparison.
- S2 and S4 may use only simulated days, and their day budget is counted.
- All routes are scored by the same rule, same γ, same start stock; routes with randomness use the same ten seeds.
- S4 must treat the end of a 100-day episode as truncation, not termination: the shop has no end state.
- The notebook harness is not edited; only the supplied functions are written.

**Assumptions** (and where each matters).
1. Demand is stationary and its distribution is the one in `ShopParams` (matters for S3 and for S7: the optimum is only optimal for this model).
2. The simulator behaves exactly as `P` and `R` say (matters for S2, S4 versus S3).
3. The shop runs endlessly with γ = 0.95, so the score is exact and has no simulation noise (S1).
4. Ten seeds are enough to show the spread of the randomised routes (S5).
5. Q-learning's default step-size rule and ε = 0.2 are reasonable (S4).
6. A day of a real shop costs a day, so the day budget in S6 matters for the recommendation (S7).

**Why this split.** It follows what each route is allowed to use and keeps the scoring in one place, so
that differences in results come from the route and not from how it was measured.

**Rejected alternative.** One subproblem per route that includes its own evaluation, with each route
reporting its own return. I rejected it because the routes would then be scored by different procedures (for
example, a simulated return for the sweep and a table value for value iteration), and a difference between
them could not be attributed to the route. Separating S1 makes the comparison fair.

**The assumption that would hurt most.** Assumption 2 together with 1: if the real shop's demand differs
from the one in the model, value iteration's "exact optimum" is optimal for the wrong shop, and regret
measured against it misleads. The sample-based routes would be less affected, because they learn from the
shop itself. That would change the recommendation in S7.
