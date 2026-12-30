# EVIDENCE-ROBUSTNESS-001-A — Verification packet for Codex

Please check these five items only. Do not repeat the investigation. Try to break them. Details: `MATHEMATICAL_ASSESSMENT.md` and `COUNTEREXAMPLES.md` in this directory.

**Disposition under review:** primary STOP (established theory suffices).

## V1. Top-k rule
Assume additive margin `M > 0`, unit cost, independent largest adverse changes `r_i ≥ 0`. Then the fewest corrections giving margin ≤ 0 is the least k whose k largest `r_i` sum to at least M.
*Proof:* S lowers the margin by at most `Σ_S r_i`, attainably; top-k maximises it.
*Check:* that it equals the integer-Γ protection term of Bertsimas & Sim, section on the protection function (Equation 5 and Proposition 1 in the MIT copy), https://doi.org/10.1287/opre.1030.0065.

## V2. Merge lemma and its limit
Monotone decision, origin map π: the origin-level minimum is at most the identifier-level minimum. *Proof:* if U defeats, removing origins π(U) removes a superset of U.
*Limit:* items +6(a), −5(c), +1(b), +1(e): k = 1 with separate origins, k = 3 when a = c. Criterion margin ≤ 0.

## V3. Counter-world formula
Finite listed worlds, evidence conjunctive, `X_w` = items excluding w, `W` nonempty. After withdrawing T, w is compatible iff `X_w ⊆ T`. Hence the least withdrawal making current safe action a unsafe is `min |X_w|` over w with `a ∉ A(w)`; with sources, `min |π(X_w)|`.
*Check also:* withdrawal can never make a previously unsafe action safe.

## V4. Hardness of "no safe action"
Reduction from vertex cover: items = vertices; actions = edges; one base world with all actions and `X = ∅`; for edge uv two worlds permitting all but `a_uv`, with `X = {u}` and `X = {v}`. `A_safe = ∅` after withdrawing T iff T is a vertex cover.
*Check:* membership in NP, and the claim of polynomial time for a fixed number of actions.

## V5. Equivalence claim
The source-level question for one conclusion is the minimum hitting set over minimal supports, as in:
- resilience: https://doi.org/10.14778/2850583.2850592
- correlated-source failure radius: https://doi.org/10.48550/arXiv.2610.25865, definition of the radius
- multi-source agent integrity: https://doi.org/10.48550/arXiv.2609.34245, the hitting-set definition

I read these three only through fetch-tool summaries. **Please confirm the definitions in the text.** If any of them does not say this, tell me; the STOP rests on V5 (though vertex cover and hitting-set duality are textbook independently of these papers).

## Return requested
For each item: CONFIRM, BREAK (with a counterexample) or CANNOT CHECK. One line on whether STOP is justified.
