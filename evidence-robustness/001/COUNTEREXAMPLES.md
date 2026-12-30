# EVIDENCE-ROBUSTNESS-001-A — Examples and counterexamples

All are small enough to check by hand. "Claude-checked" means a few lines of code confirmed the number; that is not independent verification. No study data were used.

## C-1. Greedy removal is not exact
Sources A, B, C. Six claims of weight 1, margin 6. A claim is lost if **any** source it needs is removed. Source needs: `{A,B}, {A,B}, {A,C}, {A,C}, {B}, {C}`.
Removing `{B,C}` loses all six: k = 2. Greedy takes A first (four claims) and needs three removals. Claude-checked.

## C-2. Counting sources overstates robustness
Three separate derivations: `{A,B}`, `{A,C}`, `{A,D}`. Four sources, three lines of support, k = 1 (remove A). Claude-checked.

## C-3. Counting disjoint support understates it
Derivations `{A,B}`, `{B,C}`, `{C,A}`. No two are disjoint, yet k = 2. Claude-checked.

## C-4. With evidence for and against, merging origins can raise k
Items: +6 from origin a, −5 from origin c, +1 from b, +1 from e. Margin 3. Criterion: tie or worse.
- Four separate origins: remove a, margin −3. **k = 1.**
- a and c turn out to be one origin (net +1): margin is 1+1+1. **k = 3.**

So the merge lemma needs monotonicity. A smaller case under strict reversal: +2 from A, −1 from C. Separate: k = 1. Same origin: no removal gives a strict reversal. The smaller case is Claude-checked.

## C-5. Circular support
P follows from Q. Q follows from P. Q also follows from source A. Remove A.
Least fixed point: neither P nor Q holds. Greatest fixed point: both still "hold", supported only by each other. Use the least. Claude-checked.

## C-6. Robust and false
Ten claims, ten separate sources, majority rule: deletion gives k = 10. All ten used the same miscalibrated instrument, which the record does not mention. The conclusion is false, and k stays 10 until the instrument is added as a shared node, when k = 1.

## C-7. A reopened question that leaves the action safe
Before: the only compatible world is w1, with `A(w1) = {a, b}`. After withdrawing one item: w1 and w2, with `A(w2) = {a}`. The question "is this w1?" is open again; a is still safe.

## C-8. "No safe action" is as hard as vertex cover
Given a graph, make one evidence item per vertex and one action per edge. A base world permits every action and no item rules it out. For each edge uv add two worlds that permit every action except `a_uv`: one ruled out only by item u, one only by item v. No action is safe after withdrawing T exactly when T touches every edge.

## C-9. Robustness and option preservation move independently
| Choice | Support | Choices afterwards |
|---|---|---|
| Irreversible step | ten independent sources | none |
| Reversible step | one source | commit, exit or wait |

## C-10. The number depends on the correction model
The illustrative cohort already used in OBS-NOTE-001 (hypothetical, no observed errors): 100 cases, 52 agree, 13 disagree, 35 pending; worst case sends all pending to disagree, giving 52 against 48.

| Allowed correction | Tie | Strict reversal |
|---|---|---|
| Released agreement reversed, or returned to pending | 2 | 3 |
| Released agreement deleted from the cohort | 4 | 5 |

REDISCOVERY-005 had already derived the reversal row; the deletion row is added here. Claude-checked.

## C-11. Same record, items versus sources
Worlds w1, w2 permit only a; w3 permits only b. Two items both rule out w3 and both come from one source. Withdrawing one item leaves a safe. Withdrawing the source does not. Item-level count 2, source-level count 1. Claude-checked.
