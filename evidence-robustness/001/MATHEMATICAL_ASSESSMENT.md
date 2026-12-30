# EVIDENCE-ROBUSTNESS-001-A — Mathematical assessment

Claude, mathematical investigator and adversarial reviewer. 2026-12-29. Documentary and hand mathematics only. Activation NONE.

**Primary disposition: STOP.** Established theory answers the mathematical questions asked. No original result was identified. Sources and marks are in `PRIOR_ART.md`; examples are in `COUNTEREXAMPLES.md`.

| Component | Disposition |
|---|---|
| Sorted-contribution formula (§1) | STOP: elementary special case |
| Source-level correction sets (§2) | STOP: known under several names |
| Five decision outcomes (§3) | STOP for mathematics; the wording is a usable checklist |
| Present robustness and future options (§4) | STOP: keep them separate; no new result |
| Sentinel application (§6) | HOLD: it is not yet shown that any record has complete enough provenance |

## 0. Terms

A **unit of correction** must be declared before any number means anything: a statement, a record, a source, or a failure domain (things that can be wrong together). An **admissible correction** must also be declared: delete, return to pending, reverse, or move within bounds. "k = 3" without both is not a result.

## 1. The elementary formula

Setting: contributions `d_1..d_n`, margin `M = Σ d_i > 0` favours the current decision.

**Statement.** Let each item have a largest adverse change `r_i ≥ 0`, attainable independently of the others, at unit cost, under additive aggregation. Then the fewest corrected items giving a tie or worse is `min { k : r_(1) + … + r_(k) ≥ M }`, with `r_(i)` sorted in descending order. For strict reversal replace `≥` with `>`. If the total of all `r_i` is too small, no number of corrections works.

**Proof.** Correcting a set S lowers the margin by at most `Σ_S r_i`, and this is attained. Among sets of size k the sum is largest for the k largest values.

| Correction model | `r_i` |
|---|---|
| Deletion | `max(d_i, 0)` |
| Sign reversal | `2·max(d_i, 0)` (the dispatch's formula) |
| Value may move down by at most `c_i` | `c_i`, including items that are already negative |

Under sign reversal the formula in the dispatch is **correct**, and a solution always exists when `M > 0`. When `M ≤ 0`, `k = 0`.

Boundary conditions:
- **Ties.** With n equal positive contributions, reversal needs `ceil(n/2)` for a tie and `floor(n/2)+1` for strict reversal. With a unit agreements and b unit disagreements (`a > b`): `ceil((a−b)/2)` and `floor((a−b)/2)+1`.
- **Bounded correction** breaks "only positive items matter".
- **Disjoint sources.** If each item comes from one source, the formula still holds with `r` summed per source.

It fails for: unequal correction costs (a minimum-knapsack problem); items that change together through overlapping sources (§2); gates, minima, medians or ratios; corrections to weights, thresholds or the rule itself.

It does **not** fail merely because there are more than two actions. Under additive scoring the current action stops being uniquely best when any one rival ties it, so `k = min over rivals` of the pairwise `k`. Making one *named* rival uniquely best is a different and harder question.

**Classification: rediscovery.** It is the integer-budget case of Bertsimas–Sim protection (sum of the Γ largest deviations), asked in reverse: the smallest Γ that uses up the margin.

## 2. Shared evidence (primary area)

### 2.1 Representation

Sources are variables `x_s ∈ {kept, removed}`. Each claim c has derivations; each derivation needs all of its inputs (sources or claims). Define `φ_c(x)` as the **least** fixed point of these rules. So φ is a monotone Boolean function, repetition adds nothing (`A or A = A`), and a loop of claims with no outside base establishes nothing (C-5).

A decision is a rule over claims, for example `D = [ Σ w_c φ_c − Σ v_c ψ_c > 0 ]` for claims for and against. The source-level robustness is `k = min { |T| : D is false after removing T }`.

Three things must not be conflated. **Source identity** (same document) is bookkeeping. **Logical dependence** (claim needs source) is what φ records. **Statistical independence** (errors are unrelated) is recorded by neither: k counts worst-case removals and carries no probability. Shared causes of error can be added as extra nodes, but choosing them is a judgement.

### 2.2 One conclusion

For a single conclusion, take its minimal supports (smallest source sets that each suffice). Then `k` is the size of the smallest set meeting every support: a minimum hitting set. This is the minimal correction set of model-based diagnosis, the resilience of a database query, and the smallest cut set of reliability theory.

It is **NP-hard in general**: let each edge of a graph be a support; a removal set defeats the conclusion exactly when it is a vertex cover.

Exact and cheap in these restricted cases:
1. **Read-once tree** (no source appears twice): leaf 1; "any of" adds the children; "all of" takes their minimum.
2. **Disjoint supports:** k is the number of supports.
3. **Path structure** (the conclusion holds if a path of intact nodes reaches it): a minimum cut, computed by maximum flow.
4. **Few sources:** with 5 sources there are only 32 subsets. At the size of a Sentinel record, computation is not the difficulty. Provenance is.

With overlapping supports, the number of *disjoint* supports is only a lower bound on k (C-3), and the number of sources is only an upper bound (C-2).

For a weighted margin in which one claim needs several sources, removal becomes a weighted coverage problem, where greedy choice is not exact (C-1).

### 2.3 Unknown or incomplete provenance

**Merge lemma.** Items carry identifiers; an unknown map π sends each identifier to its true origin. Let the decision be monotone: adding an item never turns "justified" into "not justified". Then `k_origin ≤ k_identifier`.
*Proof.* Let U be a minimal defeating set of identifiers and `T = π(U)`. Removing the origins T removes at least U, so the decision is still defeated, and `|T| ≤ |U|`.

Consequences:
- With supporting evidence only, a statement-level count is an **upper bound**.
- The lower end is 1, since all items might share one origin. Without provenance the lower bound is vacuous.
- The lemma **fails when evidence for and against is mixed**: discovering a shared origin can raise k (C-4). A statement-level count then bounds nothing.

Contradictory evidence therefore cannot be dropped from the calculation, and the monotone theory (hitting sets, cut sets) no longer applies without restating the question.

### 2.4 Propagating a correction

Remove the source and recompute the least fixed point. A claim whose provenance does not mention that source is unchanged. This is truth maintenance, and it is only as reliable as the recorded dependencies.

## 3. Decision sufficiency

Setting: a finite, explicitly listed set of worlds; `A(w)` is the set of permissible actions in world w; each evidence item e admits a set of worlds `C_e`; the compatible set `W` is their intersection, assumed nonempty; `A_safe = ∩_{w∈W} A(w)`. For each world let `X_w` be the items that rule it out.

The key fact: **after withdrawing T, world w is possible again exactly when `X_w ⊆ T`.**

For a current action a that every compatible world permits:

| # | Outcome | Smallest number of items |
|---|---|---|
| 1 | a stops being uniquely optimal in every world | `min |X_w|` over worlds with `A(w) ≠ {a}` |
| 2 | a stops being safe | `min |X_w|` over worlds with `a ∉ A(w)` |
| 3 | no action is safe | `min |∪ X_w|` over families of worlds with no common action |
| 4 | a named b becomes uniquely optimal in every world | impossible by withdrawal if b is not already safe; with replacement of content, `max(1, min |X_w|)` over worlds with `A(w) = {b}` |
| 5 | a settled question G reopens | `min |X_w|` over worlds outside G |

For source-level counts replace `X_w` with the set of *sources* behind those items. An empty minimum means the outcome cannot happen.

- **Ordering:** #1 ≤ #2 ≤ #3 and #2 ≤ #4, because each event contains the next. #3 and #4 are not comparable. #5 is independent of the action (C-7). If "optimal" and "permissible" come from separate rules, #1 has no necessary relation to the others.
- **Withdrawal only enlarges W**, so it can only shrink `A_safe`. Creating a newly safe action needs corrected content, not removal.
- **#2 is easy** when worlds are listed: count, for each world that would make the decision wrong, the distinct sources that rule it out; take the smallest. The NP-hardness of §2.2 appears when worlds are implicit.
- **#3 is NP-hard** when the number of actions is unbounded (vertex-cover reduction, C-8), and polynomial for a fixed number of actions.
- **Replacing content** changes nothing for #2, but without a declared limit on what a correction may say, one replacement can do a great deal.

These are minimal correction sets over counter-models. The table is a synthesis, not a theorem I would call new.

## 4. Time and future options

**Keep the two measures separate.** An irreversible step backed by ten independent sources has high present robustness and leaves no later choices. A reversible step backed by one source is fragile and keeps every choice (C-9). Neither dominates, and any single score would need an exchange rate that is a preference, not a measurement.

- Missing or delayed observations can be entered as items with bounds (§1, bounded correction).
- k is not monotone over time: new support raises it, new contrary evidence lowers it.
- k has no probabilities, so it cannot say what waiting or buying information is worth. That is value-of-information and option-value theory.
- Deadlines and lost alternatives are state-and-action questions (sequential decision theory, viability), not properties of the evidence set.

## 5. Novelty classification

| Result | Classification | A closest | B overlap | C/D differences, substantive? | E open? |
|---|---|---|---|---|---|
| Sorted formula | rediscovery | Bertsimas–Sim budget | exact | inverse question; no | no |
| One conclusion, shared sources | rediscovery, new wording | hitting set, resilience, cut sets | exact | vocabulary; no | no |
| Weighted margin, shared sources | rediscovery | weighted coverage | exact | no | no |
| Merge lemma | useful engineering note | monotonicity | follows directly | one-line argument | no |
| Mixed evidence raises k | useful caveat | non-monotonicity | follows directly | example only | no |
| Five-outcome table | engineering synthesis | correction sets over counter-models | high | five readings side by side; no | no |
| Robustness versus options | rediscovery | option value, viability | high | none | no |

One loose end: for mixed evidence with unknown origins, one could ask for the largest k consistent with what is known. I did not search for it, and I do not recommend it: the smallest is still 1, so the answer gives no assurance.

"Not identified" is not "does not exist": the search was targeted, not systematic.

## 6. Sentinel application

| Question | Answer |
|---|---|
| Identify fragile conclusions? | Yes, relative to the declared dependencies. |
| Separate repetition from independent support? | Yes, if each statement records its origin. |
| Prioritise verification spend? | Partly: sources in small correction sets are candidates. Optimal spending needs costs and probabilities. |
| Find the most valuable missing observation? | No. It can show which could matter in the worst case, not its value. |
| Propagate corrections? | Yes, by standard truth maintenance. |
| Preserve unaffected conclusions? | Yes, if provenance is complete. |
| Show longitudinal research is becoming more reliable? | **No.** It counts structure, not accuracy. |

**Record suitable for a future demonstration (not conducted):** register entry F-04, `FINDINGS.md` lines 36–47 at `357fe9d`. It already separates a frozen result, a verifier run by the founder, a review of verifier source that did not inspect its output, and an adoption, all resting on one archive. A demonstration would only map which statements share which origins. It would not reopen the STOP.

## 7. Adversarial review

- **Is uncertainty just moved elsewhere?** Yes, into the unit of correction, the admissible corrections, the dependency edges and any weights. Counting avoids probabilities, not judgement.
- **Incomplete provenance?** The count is an upper bound for supporting-only evidence and no bound for mixed evidence.
- **Does high tolerance imply correctness?** No.
- **Can a false conclusion look very robust?** Yes: ten separate sources sharing one unrecorded mistaken assumption (C-6).
- **Can duplication inflate it?** Yes, whenever origins are not merged (C-2).
- **Unknown correction model?** Then report no single number. The same illustrative cohort gives 2 or 3 under reversal and 4 or 5 under deletion (C-10).
- **Does existing theory settle it?** For the questions as posed, as far as this review reached, yes.

**Robustness is not truth.** k says how much of the recorded support must change before the recorded rule gives another answer. It says nothing about whether the support, the rule or the record is right.

## 8. Strongest result and cheapest next step

Most useful (known, not new): for listed scenarios, **robustness = over the scenarios that would make the decision wrong, the minimum number of distinct sources that rule each one out.** It is exact, it handles shared sources, and it can be done on paper.

Cheapest decisive step: one paper-only origin map of F-04, at most an hour of a person's or a model's reading, with a stated test: *stop the application if the map cannot be completed from the record alone, or if it shows nothing the entry's own "Limits" text does not already say.*
