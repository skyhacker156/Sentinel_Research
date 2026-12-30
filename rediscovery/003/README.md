# REDISCOVERY-003 · Earlier equations and decision rules

**Documentary review.** The most useful connection is between a missing condition in Phoenix and a practical rule in the Arena notes. If several answers satisfy the known constraints, what new evidence would distinguish them? A system can preserve alternatives while continuing work that is valid under every remaining answer.

Source labels below indicate what the documents say. Counterexamples and proposed revisions are this review's deductions. A saved chat, a generated draft and a later PDF can repeat one idea. Repetition is not independent confirmation, and a title or author line does not establish who first proposed a formula. This public record contains no private transcript excerpts.

## 1. A worked example fails its own formula

**DOCUMENTED** — [Sentinel Hub, five inputs and CAI definition](https://github.com/skyhacker156/Sentinel_Hub/blob/427a1bf25fbd08d49e2bd059bd3ba882c04ad6b6/s3/claudemath.md#L126-L177), [worked example](https://github.com/skyhacker156/Sentinel_Hub/blob/427a1bf25fbd08d49e2bd059bd3ba882c04ad6b6/s3/claudemath.md#L336-L343), [second draft](https://github.com/skyhacker156/Sentinel_Hub/blob/427a1bf25fbd08d49e2bd059bd3ba882c04ad6b6/s3/grokmath.md).

**DEDUCTION** — Let u, d and z count positive, negative and neutral signs. The written index is |u−d|/5 with u+d+z=5. Its only possible values are 0, .2, .4, .6, .8 and 1. With no neutral signs the only possibilities are .2, .6 and 1.

| Inputs | Score | Passes ≥ .8? |
|---|---:|---|
| Four positive, one negative | .6 | No |
| Four positive, one neutral | .8 | Yes |
| Five negative | 1 | Yes |

The example uses .9, which is unreachable as written. The strict increase greater than .2 requires at least .4 in exact arithmetic. A score of .8 measures a net margin, not simply the fraction on the majority side. The absolute value loses direction. Equal numbers voting opposite ways and universal abstention can both produce zero when neutral signs are permitted. Retain the three counts if the reason for a score matters. This is a documentation finding. No claim about deployed code or performance.

**OPEN** — [Continuum, incoming mathematical framework, §§4–5](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/City_Infrastructure/Sentinel%20City/post%20office/incoming/0035%20math.md#L94-L116) uses a different weighted score. Its weights sum to one. A threshold of 70 requires compatible input units or a rescaling. Unit-interval inputs alone could never reach it, while percentage-point inputs could. The cited definition does not settle the units. Do not infer an implementation failure from the omission.

## 2. A valid answer need not be uniquely determined

**DOCUMENTED** — [GS3, equations 4–7](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/%7BFormal%20Definition%20of%20a%20Governed%20Semantic%20State%20Space%20%28GS3%29.pdf) proposes nearest admissible projection. [Phoenix A, §§1–4 and 7](https://github.com/skyhacker156/phoenix-a-sentinel-city---also-a-bit-on-statelessness-over-the-data-centers-/blob/00464c5a0249a2595c7d63444f187386114d7112/phoenix%20a%20/hold.md) separately distinguishes admissible, forbidden and unresolved judgments. These are distinct texts. No implementation equivalence is assumed.

**DEDUCTION** — A nearest admissible answer can be nonunique. With input zero, absolute distance and allowed values −1 and +1, both are nearest. It can also fail to exist. With input zero and allowed interval (0,1), every candidate can be halved to obtain a closer one. An empty allowed set is a third case. A fixed tie rule can select one answer reproducibly but supplies no evidence favoring it.

The three-valued formulation needs an explicit rule for mixed outcomes. Excluding only forbidden values retains a path with one admissible and one unresolved constraint. Requiring every constraint to pass does not. The text also applies input predicates to paths without defining that mapping. Distinguish a possible path from one cleared to proceed. No authority follows from projection.

## 3. Fewer possibilities do not guarantee convergence

**DOCUMENTED** — The [short invariant note](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/structural%20invrarient/hold.md) links shrinking freedom and non-increasing noise to convergence. [State evolution](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/state%20geometry.pdf) isolates a fixed coordinate. [Geometric wave-state computing, equations 6–8](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/Geometric%20Wave-State%20Computing.pdf) proposes an energy and two update descriptions.

**DEDUCTION** — Even noiseless, strictly nested intervals [−1−1/n, 1+1/n] permit the alternating sequence (−1)^n. This addresses shrinking feasible sets. If freedom means dimension, one can instead constrain a plane to a line and keep oscillating on that line. Constant z likewise permits oscillating x and y.

A sufficient replacement in Euclidean space is nested nonempty closed sets with diameters tending to zero. Any two choices after step n belong to set n. Their distance is at most its diameter, so the choices form a Cauchy sequence. Completeness gives a limit and closure places it in every set. Two different limits cannot fit inside every shrinking diameter. This is an elementary sufficient condition, with no novelty claim.

For the wave energy, distinct spatially constant amplitudes and phases all have zero gradient and curvature. With nonnegative weights and no additional boundary or fit conditions, the functional does not pick a unique answer. Gradient flow and instant minimization also differ. For scalar energy x² starting at 1, flow gives exp(−2t) while exact minimization returns zero immediately.

## 4. The useful connection to the waiting rule

**DOCUMENTED** — [Early candidate-move note](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/gosu%20chess/gemini%20on%20gosu%20chess/Many%20Outcomes%20Principle.md) recommends preserving alternatives. The [unified framework, §5](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/Sentinel_Unified_Coherence_Framework_v1_0.pdf) elevates this to a universal claim about multiple optimal choices. The [Arena working notes](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/gosu%20chess/skeleton%20of%20the%20arena/hold.md#L214-L259) allow unrelated moves during a wait. [Arena closure, §1](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/arena%20sol%2051.pdf) records an external trigger and predefined contingencies.

**DEDUCTION** — Two choices with certain values 1 and 0 have a unique optimum. Several viable options can still be useful when the ranking is unknown. Preserve that practical rule and retire the universal claim.

**Proposed use in research reviews** — Given a nonempty set of interpretations W consistent with a record, write A(w) for actions allowed under interpretation w. Actions remaining eligible under all interpretations lie in the intersection of A(w) over W, subject to existing authority. Where the sets differ, name the missing evidence that would change the decision. If W is empty, flag the conflict rather than treating an empty family as blanket permission. If the sets agree, uncertainty over the explanation need not delay the common action.

Example: two plausible versions agree that a citation can be checked, but only one permits a status change. Check the citation. Defer the change until the applicable version is identified. This connects the earlier waiting rule to [the verification review](../001/CODEX_VERIFICATION.md). It is a proposed reading aid, not a validated performance improvement.

## Disposition

Carry forward the distinction between a unique answer and a common permitted action. Keep the arithmetic discrepancies as documentary examples. No new study proposed. No repository code run, new data acquired, or original source changed. Existing STOPs, HOLDs and the ENG-001-A seal remain in place. Activation NONE.
