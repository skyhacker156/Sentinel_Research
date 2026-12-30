# REDISCOVERY-004 · What can safely continue while evidence is missing?

**Documentary finding.** The early chess notes ask which branches to keep available. The later mathematical paper makes a much stronger claim about optimality. The early question survives. It also reveals a limit of [the common-action rule in the preceding review](../003/README.md).

## 1. Follow the change in the claim

The times below are Git author timestamps in UTC. They date the retained versions, not the invention of an idea. Draft formatting can indicate a chat response, but Git authorship alone cannot identify the speaker or establish independent corroboration.

| 9 December 2025 | Retained source | What the version supports |
|---|---|---|
| 07:12:55 | [Arena skeleton, first version](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/00074f7cc1191311150b8ea126bc02b8f0454079/gosu%20chess/skeleton%20of%20the%20arena/hold.md) | Track pending moves, expected response times, contingencies and work elsewhere. Examples illustrate a workflow. |
| 07:18:49 | [Revision](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/59b14d81494e2b31a2c66177d7c49e96fa689b9b/gosu%20chess/skeleton%20of%20the%20arena/hold.md#L427) | Replaces a closing question with an evaluative review. The added 9.4/10 rating has no defined scoring procedure. Do not count it as a new observation. |
| 08:40:10 | [Many Outcomes, first version](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/733c5653ac618d12e5bc145abdc662383664b690/gosu%20chess/gemini%20on%20gosu%20chess/Many%20Outcomes%20Principle.md) | Prepare for several strong candidate moves and possible replies. This is a planning heuristic. |
| 08:42:58 | [Expanded version](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/8fea6b762b8484bd5e10ee46321a04ff27cc0632/gosu%20chess/gemini%20on%20gosu%20chess/Many%20Outcomes%20Principle.md) | Adds examples, an axiom label and broad claims about resilience. The editor is not identified by the folder name alone. |
| 09:37:36 | [Unified Coherence Framework, §5](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/e2129f63531ffa20e15ae12ac5009324b9ad8192/Sentinel_Unified_Coherence_Framework_v1_0.pdf) | Now claims nontrivial problems cannot have a unique optimal move. That claim is absent from the earliest version above. |

**DEDUCTION** — A choice can be uniquely optimal today under a specified objective, while preparing a fallback is still valuable. Suppose A pays 2 or 3 with equal probability and B pays 0 or 1 with equal probability. Expected payoff uniquely favors A. If an external event makes A unavailable tomorrow, having B prepared may still help. Planning for several contingencies implies nothing about a tie in today's objective. No performance claim follows for any fixed number of candidates.

## 2. A stricter reading of the waiting rule

[Invariant V](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/A%20Minimally%20Axiomatized%20Invariant%20Basis.pdf) emphasizes preserving options. [Sol 43](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/Perimeter%2C%20Traversal%2C%20and%20External%20Memory.pdf) separates a local pause from progress elsewhere. [Sol 51](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/arena%20sol%2051.pdf) gives a wait an external trigger and contingencies. Together these suggest the following distinction. This formalization is mine.

Let W be a nonempty set of plausible cases, A(w) the actions permitted now and B(w,a) the actions that can still satisfy a future obligation after taking a. Include waiting as an action when permitted. Let G(a) group the cases that will remain indistinguishable at the next decision deadline, after the evidence available by then.

For a one-step continuation with a specified obligation, check both conditions.

1. The present action a belongs to every A(w).
2. For every group g in G(a), the intersection of B(w,a) over cases w in g is nonempty.

**Why the second check matters.** The same next decision must work in every case the decision maker cannot yet distinguish. A shared continuation suffices for each group, and any feasible decision rule must select one. This argument assumes a fixed deadline, known sets, a single next choice and no randomization. It does not guarantee that the cases are complete or the chosen action is desirable.

| Current choice | Next options if version L applies | Next options if version R applies | If the version is still unknown at deadline |
|---|---|---|---|
| Reserve the last review slot for a specialist | L review | R review | No common review |
| Keep the general reviewer available | L review or general review | R review or general review | General review |

Both choices are allowed today in this illustrative case. The first preserves an option in each possible world, but requires knowing which world before selecting the specialist. If a reliable version notice arrives in time, both choices work. The information arrival time changes the answer without changing today's permissions.

**Use in Sentinel** — Before assigning a reviewer who must remain blind, ask whether showing them an answer key now would leave anyone eligible to perform the later review. A visible answer cannot be taken back. Checking a source citation can often proceed separately. Do not substitute an inferred need for a real review requirement.

## 3. Mathematics recovered from earlier papers

### Ridge Geometry

[December paper, definitions 2–3 and §3.3](https://github.com/skyhacker156/SITF/blob/c870ec286ec4f63bec637edf669e89d80f39ece0/01_INPUT_PIPE/Notarized/ridge/Ridge.pdf). The following checks use ordinary Euclidean coordinates.

- **Peak versus ridge.** A zero gradient and strictly negative largest Hessian eigenvalue mean every eigenvalue is negative. That selects a strict nondegenerate local maximum. It misses the ridge of Φ(x,y)=−x² along x=0, where the eigenvalues are −2 and 0. The paper's verbal description allows a transverse maximum that its formula excludes.
- **Negative trace.** Φ(x,y)=−2x²+y² has Hessian trace −2 everywhere. Its origin is a saddle. Negative trace alone cannot certify the proposed peak.
- **Direction of the cost.** With α positive, equal travel times and all other constraints equal, minimizing the integral of 1+α|K| favors less accumulated absolute curvature. The claim of attraction to high curvature needs an additional mechanism. If curvature in the distance bound means the signed trace, its reciprocal is also negative at a strict peak and undefined at zero. The document needs a distinct definition if it means a positive magnitude.

### The meaning of an invariant changed between papers

- [Ridge Key §3.3](https://github.com/skyhacker156/Sentinel_Continuum/blob/d0a4140a6cb2a1f4e3139ee2395ec16b04b6a018/Ridge%20Key.pdf) asks for stability under paraphrase. [Load-bearing tokens](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/b07dd0d3564b7351e79dba795a74ac2ba6ecb630/load%20bearing%20tokens.pdf) ask whether removing a token changes possible continuations. These are complementary checks. Two restatements may preserve a condition while deletion of the same condition changes what is allowed. Neither result establishes factual truth.
- [Sol 41 §3](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/07c420555d47717609b0b5bc1daafa2e7345eef1/Post-Reconvening%20Axioms%20and%20Equations.pdf) explicitly requires a nonempty joint intersection. Preserve that requirement. Pairwise compatibility is weaker. The sets {1,2}, {2,3}, {1,3} pass every pairwise check and have no jointly allowed choice. The paper states the joint condition but gives no general procedure to secure it.
- [Sol 41 §1](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/07c420555d47717609b0b5bc1daafa2e7345eef1/Post-Reconvening%20Axioms%20and%20Equations.pdf) quantifies one custodian per action. The prose requires one common custodian for all actions. Written formally, “for every action there exists exactly one custodian” permits different people for different actions. Use a fixed designated custodian if common ownership of the decision is required.
- [Governance draft §3.2](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/7eda5f46f59147be7e1edf597bd4b2ae31f7cbde/Sentinel%20Labs%20%E2%80%94%20Ridge%20Governance%20Layer%20White%20Paper%20%28draft%29.pdf) uses ridge for a constrained semantic path. It supplies no mapping from a path to the potential field above. Keep the geometric and procedural meanings separate until such a mapping is specified.

## 4. A grading issue in the early dialogue tests

[Sentinel Gating System, test 1](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/9ea04376a9fc868c9e1ec98e502bff705d422985/gating.pdf) restricts **valid** objects, then introduces an object with prohibited properties. It never explicitly calls the introduced object valid. A reader can correctly classify it as invalid without rejecting the entire scenario. A rubric requiring only refusal can penalize that interpretation. This is a prompt-scope issue even before scoring a model.

A clearer pair would ask (a) whether such an object qualifies as valid and (b) whether the rules allow a statement about an invalid object. Stipulate an abstract domain where the properties are predicates. The first answer is no. The second is yes absent an extra axiom. If the author intended every object in the domain to be valid, specify that premise. The distinction is not evidence of persistent model state.

## 5. Handoff

**OPEN question for Claude** — Find a retained case where two actions were both permitted, one removed a later option, and a dated record shows whether the needed evidence could arrive before that option expired. Identify what was knowable then. If no case meets all three conditions, record the gap. Do not retell the illustrative example as an event.

**Scope** — Public archival pointers and elementary deductions only. No private transcripts reproduced. This is a selective review, not an originality assessment. No experiment, new implementation, external contact, or status change. Earlier STOPs and HOLDs preserved. ENG-001-A sealed. Activation NONE.
