# EVIDENCE-ROBUSTNESS-001-A — Prior art

## How to read this

- **Summary**: I received a fetch tool's account of the paper's text, not the text itself. Check exact statements against the paper.
- **(not read in full)**: known from an abstract, a search excerpt or a metadata record, or cited from background knowledge. Do not rest a conclusion on it without reading it.
- No paper below was read line by line. The search was targeted, about twenty web lookups, not systematic.
- DOIs were resolved on 2026-12-29. Retraction status was not checked for the arXiv records.

## Closest work: these decide the disposition

**Query resilience.** Resilience is the fewest tuple deletions that make a Boolean query false. For self-join-free conjunctive queries it is polynomial or NP-complete according to whether the query contains a structure called a triad, after marking dominated atoms. [Freire et al. 2015](https://doi.org/10.14778/2850583.2850592). Summary. This is §2.2 with tuples read as sources.

**Source-level integrity for agent actions.** Sources are collapsed into groups that can be corrupted together; the fewest corrupted groups that reach every attestation is a minimum hitting set; action is taken only when one value survives. Preprint. [Pandey et al. 2026](https://doi.org/10.48550/arXiv.2609.34245). Summary.

**Robust evidence certificates.** The "failure radius" of a Horn-logic conclusion under correlated source failures is the smallest transversal of its minimal supports' footprints. Enough disjoint supports suffice but are not necessary; verification is coNP-complete when k is part of the input. Contradictory evidence is not treated and dependencies are taken as given. Preprint. [Yang 2026](https://doi.org/10.48550/arXiv.2610.25865). Summary.

These two preprints pose the dispatch's primary question, for claims with shared sources, and answer it with known combinatorics.

**Budgeted uncertainty.** The protection term is the sum of the Γ largest deviations, with a linear-programming form. [Bertsimas & Sim 2004](https://doi.org/10.1287/opre.1030.0065). Summary of the definition and Proposition 1.

## Surviving results against the closest framework

| Result | A. Closest | B. Overlap | C. Different assumptions | D. Substantive? | E. Unresolved? |
|---|---|---|---|---|---|
| Sorted-contribution k | Bertsimas–Sim | identical sum of largest deviations | asks for the smallest budget that defeats a margin | no | no |
| Source-level k for one conclusion | resilience; Yang 2026; diagnosis | identical minimum hitting set | names for items differ | no | no |
| Weighted margin with shared sources | weighted coverage | identical objective | none of substance | no | no |
| Counter-world formulas (assessment §3) | correction sets | same construction | five decision readings side by side | no | no |
| Merge lemma | monotonicity of hitting sets | direct consequence | stated for unknown origins | no | no |

## Wider map

| Area | Source | What it already provides |
|---|---|---|
| Diagnosis | [Reiter 1987](https://doi.org/10.1016/0004-3702%2887%2990062-2) (not read in full) | Diagnoses as minimal hitting sets of conflicts |
| Correction sets | [Liffiton & Sakallah 2007](https://doi.org/10.1007/s10817-007-9084-z) (not read in full) | Computing minimal unsatisfiable and correction sets |
| Truth maintenance | [Doyle 1979](https://doi.org/10.1016/0004-3702%2879%2990008-0) (not read in full); [de Kleer 1986](https://doi.org/10.1016/0004-3702%2886%2990080-9) (not read in full) | Dependency records, assumption sets, retraction |
| Database provenance | [Green et al. 2007](https://doi.org/10.1145/1265530.1265535) (not read in full) | Semiring provenance, including minimal witnesses |
| Causality and responsibility | [Chockler & Halpern 2004](https://doi.org/10.1613/jair.1391) (not read in full); [Meliou et al. 2010](https://doi.org/10.14778/1880172.1880176) (not read in full) | Responsibility 1/(1+k), k the changes needed to make a cause critical |
| Reliability | [Esary & Proschan 1963](https://doi.org/10.1080/00401706.1963.10490075) (not read in full) | Coherent structures; cut and path sets |
| Coverage | [Nemhauser et al. 1978](https://doi.org/10.1007/BF01588971) (not read in full) | Guarantee, not exactness, for greedy selection |
| Margin of victory | [Xia 2012](https://doi.org/10.1145/2229012.2229086) (not read in full) | Fewest changed votes that change a winner |
| Fragility index | [Walsh et al. 2014](https://doi.org/10.1016/j.jclinepi.2013.10.019) (not read in full) | Fewest changed outcomes that remove significance |
| Dropping data | [Broderick et al. 2020](https://doi.org/10.48550/arXiv.2011.14999) (not read in full) | Smallest data fraction whose removal overturns a conclusion |
| Influence | [Hampel 1974](https://doi.org/10.1080/01621459.1974.10482962) (not read in full) | Effect of one observation on an estimator |
| Decision robustness | [Shi et al. 2020](https://doi.org/10.48550/arXiv.2004.02082) (not read in full); [Choi et al. 2017](https://doi.org/10.24963/ijcai.2017/215) (not read in full) | Fewest input flips that change a decision; probability a decision is unchanged |
| Multi-criteria sensitivity | [Triantaphyllou & Sánchez 1997](https://doi.org/10.1111/j.1540-5915.1997.tb01306.x) (not read in full) | Smallest weight or score change that reorders alternatives |
| Counterfactual explanation | [Wachter et al. 2017](https://doi.org/10.2139/ssrn.3063289) (not read in full) | Nearest input giving another output |
| Belief revision | [Alchourrón et al. 1985](https://doi.org/10.2307/2274239) (not read in full); [Hansson 1994](https://doi.org/10.2307/2275912) (not read in full) | Rational contraction, including by minimal supports |
| Argumentation | [Dung 1995](https://doi.org/10.1016/0004-3702%2894%2900041-X) (not read in full); [Fazzinga et al. 2025](https://doi.org/10.24963/ijcai.2025/499) (not read in full) | Contradictory arguments; how many changes leave a status intact |
| Source dependence | [Dong et al. 2009](https://doi.org/10.14778/1687627.1687690) (not read in full) | Detecting copying between sources |
| Repetition as authority | [Greenberg 2009](https://doi.org/10.1136/bmj.b2680) (not read in full) | Citation networks that manufacture support |
| Retrieval robustness | [Xiang et al. 2024](https://doi.org/10.48550/arXiv.2405.15556) (not read in full) | Certified answers under corrupted passages |
| Evidence fragility in search | [Zhou & Wang 2026](https://doi.org/10.48550/arXiv.2612.44877) (not read in full) | Forecasting whether an answer survives more search. Its page could not be fetched: the fetch service's rate limit, twice |
| Irreversibility and options | [Arrow & Fisher 1974](https://doi.org/10.2307/1883074) (not read in full) | Value of keeping a reversible choice |
| Value of information | [Howard 1966](https://doi.org/10.1109/TSSC.1966.300074) (not read in full) | What an observation is worth |
| Viability | [Aubin 2009](https://doi.org/10.1007/978-0-8176-4910-4) (not read in full) | States from which constraints can still be met |

Breakdown points, margin of victory, viability, value of information and belief revision were **not** searched afresh; they are cited from background knowledge with resolved DOIs.

## Internal Sentinel work already covering parts

| Record | Commit | Covers |
|---|---|---|
| [OBS-NOTE-001](https://github.com/skyhacker156/Sentinel_EAR/blob/d84a2dc6f0ed4327f3d3d8d0969c9a1bed7795f3/obs-note-001/OBS-NOTE-001.md#L23-L51) | `d84a2dc` | Common action across compatible worlds; fixed-cohort bounds |
| [DSM-001-A-C1](https://github.com/skyhacker156/Sentinel_EAR/blob/7c7f1ef5179f6aace6d55a2b8047959e19270ff3/DSM-001-A-C1_CLAUDE_RECONCILIATION.md) | `7c7f1ef` | Common optimum versus universal uniqueness; verdict STOP |
| [DSM-001-A](https://github.com/skyhacker156/Sentinel_EAR/blob/5905478eda9bd732ec8e3043468e73e43a78c86e/DSM-001-A_CLAUDE_ASSESSMENT.md) | `5905478` | A critical radius for a decision margin |
| [BND-004-C](https://github.com/skyhacker156/Sentinel_EAR/blob/1c71ae46d4a07cc940213a56b71c737c56facc94/BND-004-C_CLAUDE_REVIEW.md) | `1c71ae4` | When an established claim persists as the world set changes |
| [REDISCOVERY-005](https://github.com/skyhacker156/Sentinel_Research/blob/9842e02b51865115a7b7423a7f7d8c21827723c4/rediscovery/005/README.md) | `9842e02` | Handoff sufficiency; the correction budget for the cohort |

A text search of Sentinel_EAR for hitting sets, cut sets, correction sets, truth maintenance, provenance graphs and shared ancestors found no earlier source-level mathematics. Claim-bounded verification records that are not in these repositories were not examined.
