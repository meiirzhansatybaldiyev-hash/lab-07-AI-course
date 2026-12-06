# JUSTIFICATION — which route, and why

## 1. What was held identical

**Written by me:** `bellman_backup` (value iteration's lookahead `Q(s,a) = R(s,a) + γ Σ P(s'|s,a) V(s')`), `epsilon_greedy` and
`q_update`. **Supplied:** the shop, `score_policy`, the drivers `run_value_iteration` and `run_q_learning`, the sweep, and
`compare_strategies`. All three of my functions pass their checks (`check_bellman_backup`: expected reward at `v = 0`,
reward plus `γ·c` at a constant `v`, and agreement with a direct average over `day_outcome` for five (stock, order) pairs;
`check_q_learning`: ε = 0 picks the best legal order, ε = 1 spreads over legal orders only, ε = 0.2 picks the greedy one
80–93 % of the time, and one update moves only `Q(s,a)` to the right value). The checks do **not** prove that the final
policies are good, that the update is right on the last day of an episode, or that learning converges; the comparison tables are
what test that.

**Identical for all routes:** the shop (`ShopParams`, capacity 10, price 500, unit cost 300 tenge; Part 4 adds a delivery fee),
γ = 0.95, the scoring rule (exact expected discounted return from stock 5 in an endless shop, `score_policy`), and the seeds
`0..9` for the two routes that use randomness (`GAMMA`, `SEEDS` in the notebook, Part 1). **Not identical:** the days each
route used. In the Part 3 and 4b tables the sweep used 33,000 simulated days, Q-learning 100,000, value iteration none. Part 4c
removes this difference by giving both the same budget (the sweep needs at least 2,200 days).

## 2. Why each route behaves as it does

**Value iteration.** The Bellman optimality backup is a contraction with factor γ in the max norm, so repeating it from any `V`
converges to the unique optimal value function, and the greedy policy for it is optimal. Expectation: it ends at the optimum, with
no randomness. Observed: on the lecture shop it stopped after 386 sweeps and 25,476 backups, with 0 days of experience, score
8,460.2 tenge ("order up to 4 when stock ≤ 3"). It stops applying when there is no table `P`, `R` (demand unknown), or when the
state space is so large that one sweep over `S² × A` entries is too expensive.

**Order-up-to sweep.** This is Monte-Carlo evaluation of a small family of rules (11 levels), keeping the best. It can only be as
good as the best member of the family. Without a fee the optimal policy is itself an order-up-to rule, so the sweep should reach the
optimum; with a fee that is no longer so. Observed: at fee 0 its regret is 0.0 and at fee 100 it is 352.1 (sd of score 0.0, the
sweep chose level 4 on every seed), because the optimum at fee 100 is "order up to 5 when stock ≤ 2" (a rule with a reorder point
below the target), and no single level can express it. So its regret is a limit of the policy family, not noise, and more days do
not remove it. This stops applying whenever the best policy is outside the family.

**Q-learning.** It is a sampled, model-free version of the same backup: one observed day replaces the expectation over `P`, and the
step size averages the noise. For convergence the step sizes need to sum to infinity but their squares to a finite value (the rule
`α/(1 + n/50)` does), and every (state, order) pair must keep being visited (ε-greedy). Expectation: the policy improves with days
and has spread across seeds. Observed: at fee 100 the mean regret falls from 844.1 (1,000 days) to 81.1 (30,000 days) and then
stays at 81.8 (100,000 days), with sd 86.7. It stops applying when days cost too much (a real shop), when the state-action table is
too big to visit, or with a constant step size, where the README's measurement shows regret that grows with days.

## 3. What was measured

Conditions: γ = 0.95; score = exact endless-shop value from stock 5; ten seeds `0..9`; Q-learning with the default `α = 0.5`,
half-life 50, `ε = 0.2` (I did not change them); 100,000 days in Parts 3 and 4b; budgets 1,000 to 100,000 days in 4c.

| shop | route | score mean | sd | min | max | regret mean | env steps | sec/run |
|---|---|---|---|---|---|---|---|---|
| fee 0 | sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0.37 |
| fee 0 | value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 0.01 |
| fee 0 | Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 2.37 |
| fee 100 | sweep | 6,771.2 | 0.0 | 6,771.2 | 6,771.2 | 352.1 | 33,000 | 0.38 |
| fee 100 | value iteration | 7,123.3 | 0.0 | 7,123.3 | 7,123.3 | 0.0 | 0 | 0.01 |
| fee 100 | Q-learning | 7,041.5 | 86.7 | 6,827.3 | 7,123.3 | 81.8 | 100,000 | 2.33 |

Same shop, fee 100, equal days (ten seeds; mean regret, Q-learning sd in brackets):

| days | Q-learning | sweep (days it used) |
|---|---|---|
| 1,000 | 844.1 (339.8) | 370.9 (2,200) |
| 3,000 | 330.4 (286.2) | 370.9 (2,200) |
| 10,000 | 136.0 (152.5) | 370.9 (9,900) |
| 30,000 | 81.1 (64.5) | 352.1 (29,700) |
| 100,000 | 81.8 (86.7) | 352.1 (99,000) |

**Why fee 100.** The table in 4a shows regret of the best order-up-to rule of 0.0 at fee 0, 54.3 at 50, 352.1 at 100, 983.3 at
200. Fee 50 is too small to separate the routes; 352.1 at fee 100 is about 5 % of the optimum 7,123.3 and clearly larger than
the spread of most Q-learning runs, while the fee stays small beside the unit margin of 200 tenge. **Why regret, not score:** the
optimum is the same for all routes under one rule, so regret is the distance to it and stays meaningful when scores fall (or go
below zero with large fees). **Why the same seeds:** so that the routes meet the same demand streams and a difference between
them is not a difference between lucky and unlucky seeds. Timings are wall-clock on my machine, one run, indicative only.

## 4. The choice, and what would reverse it

**Recommendation: value iteration, for a manager who has (or can estimate) the demand table.** It is exact (regret 0.0 at both
fees), uses no days, and ran in 0.01 s against 2.3 s for Q-learning. Its advantage over the sweep at fee 100 is 352.1 tenge
of regret; over Q-learning, 81.8 on average over ten seeds, with a worst run of 296.0 (max regret in the 4c table at 100,000 days).

**A manager who has only the days that have passed** cannot run value iteration directly and cannot simulate the shop for the sweep.
A real day costs a day: 2,200 days (the sweep's minimum) are about 6 years, 10,000 about 27 years, 100,000 about 274. Neither
learner is affordable on real days at these budgets. The practical route for this manager is to estimate the demand distribution
from sales records and then run value iteration on the estimated table. I did not measure this in the lab, so it is an argument,
not a result.

**If a simulator exists and days are free,** Q-learning is the choice when fees are present: from 10,000 days on its mean regret
(136.0) is below the sweep's (370.9), and at 30,000 days all ten runs are well under it. **What would reverse the choice:** fee 0
(the sweep reaches regret 0.0 with a simple rule and little code); no model and a budget under about 3,000 days (the Q-learning
advantage is not distinguishable from noise there, see section 5); a state space too large for a table (value iteration and
tabular Q-learning both fail, and a different method would be needed).

## 5. What this comparison cannot settle

- **One shop family, one demand distribution, one start stock.** Fees 0 and 100 were run through all three routes; fees 50 to
  400 only for value iteration against the sweep (Part 4a).
- **Ten seeds.** At 3,000 days the Q-learning mean regret (330.4) is below the sweep's (370.9), but the gap of 40.5 is much smaller
  than the Q-learning sd of 286.2, so I do not count it as a finding. At 1,000 days the sweep used 2,200 days, more than the
  budget, so that row does not compare equal days.
- **Q-learning's settings were not varied** (`α`, half-life, `ε`). Between 30,000 and 100,000 days the mean regret did not fall
  (81.1 and 81.8, sd 64.5 and 86.7), and I did not investigate why; I only know it is not a gain "from more days".
- **The sweep's sd is 0.0** because it picked level 4 on every seed; that says its result is stable, not that it is near the optimum.
- **Value iteration's optimality is relative to the model.** If the real demand differs from the table, the "optimum" is for another shop.

To make the ranking more reliable I would run more seeds (for example 50), vary `α` and `ε`, and add a shop with another demand
distribution. This tempers section 4: the recommendation of value iteration is firm for a manager with the table, but the
Q-learning-versus-sweep ranking at small budgets is not established.

## 6. AI-use declaration

I used Claude (Anthropic) in this assignment for: (1) writing the first version of `bellman_backup`, `epsilon_greedy` and
`q_update`; (2) a first draft of `DECOMPOSITION.md`; (3) a first draft of this document from the numbers of my notebook run.
I checked the functions against the notebook's checks and ran the notebook myself in Colab; the numbers above are from that run.
`DECOMPOSITION.md` was written after the notebook code, so it does not satisfy the "committed first" requirement in spirit. [EDIT:
describe in your own words what you changed, what you checked, and which principles you can explain without the model.]
