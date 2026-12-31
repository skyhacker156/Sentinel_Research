# Excavation 002: transfer-entropy sensor-fusion test series

- **Source:** a single Claude conversation of 2026-10-10. Held locally. A search on 2026-12-30 of every branch of `Sentinel_EAR` and `Sentinel_Research` for distinctive terms found no copy.
- **Status of this record:** **DOCUMENTED**. It transcribes the outcomes reported in that conversation. Nothing was rerun for this record. The recorder is the same model family that designed, ran and scored the tests, so this is **not** independent verification.
- **Originals:** pre-registrations, code, logs and score files are **not in this repository**. **OPEN:** commit them, so that the hashes below can be checked.

## Question

Does weighting noisy sensor channels by transfer entropy (TE) help, especially when some channels collude? Rounds 1 to 3 tested that. Rounds 4 to 7 asked what else helps. Round 8 moved to real data.

## Setting, Rounds 1 to 7

Synthetic, linear-Gaussian, one scalar state, non-adaptive attackers. Each round had its own hypothesis, thresholds and fresh seeds, run once and scored by code. Rounds are not pooled.

| Round | Question | Outcome as reported | Verdict |
|---|---|---|---|
| 1 | TE weighting against residual weighting | Error ratio 2.47 on clean data; at most 1.10 was required | DEAD |
| 2 | TE weighting against the same method without TE | The no-TE control reproduced most of the gain | TE increment not shown (the recorder's wording; an earlier "survives" was withdrawn as overstated) |
| 3 | Does the Round 2 gain replicate across a sweep? | Won 3 of 25 minority-collusion cells (0.12) | DEAD |
| 4 | Do adaptive filters and consensus exclusion tolerate model mismatch? | Partly held; failures traced to process-noise settings | MARGINAL |
| 5 | Adaptive Kalman filtering with consensus exclusion under minority collusion | Met its criteria against the control | CONFIRMED (in simulation) |
| 6 | Trusted reference or sparse audit under majority collusion | Reference helped but failed when itself compromised; audit failed | MARGINAL |
| 7 | A guard against a faulty reference | Handled a lone faulty reference; gave up part of the reference's benefit | MARGINAL |

One lead arose in Round 1 after the result was seen: computing each channel's TE with that channel left out of the fused state ranked channels better. It was **post hoc** and exploratory. It is a **HYPOTHESIS** unless a later record shows it was tested on fresh data under fixed rules.

**Identifiability limit (DEDUCTION, as reported):** when a reference plus the colluding channels are at least as numerous as the honest channels, the channel data alone cannot distinguish that case from an honest reference. More information is needed, or the system should abstain.

## Round 8: real data

Public indoor temperature data: Botero Valencia et al., Indoor Spatial Patterns Dataset for Humidity, Temperature, and RSSI, [doi:10.17605/OSF.IO/ZBN8W](https://doi.org/10.17605/OSF.IO/ZBN8W), CC-BY 4.0. One room, about 41 days, synthetic faults added.

- **Both the frozen and the adapted estimator families failed their criteria. NEGATIVE**
- A simple window-weighted control was best or tied.
- Treating the reference channel as always right was harmful even with no fault.
- One secondary criterion passed: a calibrated guard was less misled than an unconditional reference by a lone faulty reference. It was added after a look at development data and before the locked run.

**Limits:** a near-redundancy pilot, not a confirmation. The channels are not identical measurements of one quantity, the truth is a proxy built from other channels rather than an independent measurement, and the evaluation windows overlap heavily. It does not test TE weighting.

## What may and may not be concluded

- In the simulated family tested, TE weighting showed **no demonstrated incremental value**. This does not show TE is useless elsewhere.
- The estimators that worked in simulation **did not transfer** in the one real-data pilot.
- No claim of novelty, patentability or field readiness follows.

## Pre-registration hashes (SHA-256)

As recorded in the source conversation. They were generated in the same sandbox that ran the tests, so there is no independent timestamp from that date. Committing them here shows only that they existed by 2026-12-30.

| Round | Hash |
|---|---|
| 1 | `d0e4b4d5ab2410d6b612baeeef3744cc20ef1672867f7d9ec3c3ffed606ee0c8` |
| 2 | `c19cefe118e5f8f7570c462bfe9ce6843fc55d174ebb62f8ced2373059a82bf6` |
| 3 | `c951dc3e2df18fbc906a45157be74fd5e20a2620c4ed2d4bb88f8933eac50d89` |
| 4 | `ebb0585b1c3ec9d8f611be53e0321d2190584f64abf539a69d9bdd7923201c53` |
| 5 | `fec90d582e1356a95488498e47235cb5d88bb08b4272e563f00d7b4e47bbb7f5` |
| 6 | `80b9209ac0898480cb8391c09d51ee7b823d4467222ed5435ac35b527cf9905e` |
| 7 | `d777d1d90e1ef3f13a138ecc71a13bb919bfc0a8faefe68eda748cccffd50109` |
| 8 | `b52ea91cae1aca1a7974db5985d93d8daf049d454a8f2e085db53021345defde` |
