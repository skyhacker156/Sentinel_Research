# Sentinel Research

Sentinel Research is the public research record of Sentinel Labs LLC, a single-founder research company that works with several AI models. This repository records what has been investigated, what has been shown, what failed or remains open, and how each claim was checked.

This repository holds research only. The engineering and operational code is kept separately in [Sentinel_EAR](https://github.com/skyhacker156/Sentinel_EAR).

## What Sentinel Labs investigates

1. **Predictive intelligence.** Whether specific, pre-stated signals carry information about later outcomes, and how to test that honestly.
2. **Persistent human–AI decision augmentation.** Whether one person working with several AI models over many sessions makes better-founded decisions than either would alone.
3. **Distributed AI research and independent verification.** How work divided among models (OpenAI GPT, Anthropic Claude, Google Gemini, OpenAI Codex) can be checked by a party that did not produce it.
4. **Evidence-bounded discovery.** Keeping each claim at the strength its evidence supports, including negative and inconclusive results.
5. **Low-compute empirical research.** Small, cheap, pre-specified tests in preference to large exploratory ones.
6. **Financial market microstructure as an experimental environment.** Markets provide fast, objective outcomes against which predictions and controls can be tested. They are a test bed, not the purpose.

## What has been shown so far

These results are limited to the scope stated in [FINDINGS.md](FINDINGS.md).

- One historical screen of Bitcoin price moves at 1-hour, 4-hour and 24-hour horizons found that modelled trading costs were too large, relative to the moves available, to pass a feasibility threshold set before the run. The result was recomputed independently with separate code, and that line of work was stopped within its tested scope.
- A prospective test of a pre-registered market signal produced no qualifying events in its recording. Its downstream calculations were independently reproduced. Its underlying measurements have not yet been independently verified, so the test is on HOLD.
- Simulated (offline) tests independently confirmed that an execution-control system refused unauthorized or replayed actions, counted losses once across failures, and kept unresolved states blocked. One paper (simulated-money) trade was completed under manual approval for each order. Its accounting remains uncertified.
- Several proposed research lines were stopped at the design stage because they were not expected to be worth the effort, or because the data needed could not be accessed legitimately.

## What has not been shown

No profitable trading advantage has been established. No advantage of human–AI teams over either alone has been measured. No claim of scientific novelty, commercial readiness or general-purpose AI governance is made.

## How claims are checked

See [METHODOLOGY.md](METHODOLOGY.md). In brief:

- Every finding carries an evidence class.
- Agreement between models does not count as independent verification.
- Re-running the same code on the same data does not count as an independent measurement.
- Results found in hindsight do not count as predictions.
- Gross returns are not executable profits.

## Contents

| File | Purpose |
|---|---|
| [FINDINGS.md](FINDINGS.md) | Register of findings, each with its evidence class and source |
| [EXPERIMENT_REGISTER.md](EXPERIMENT_REGISTER.md) | Experiments, their dispositions and evidence references |
| [METHODOLOGY.md](METHODOLOGY.md) | Evidence standards and publication rules |
| [FOUNDER_SITREP.md](FOUNDER_SITREP.md) | Current focus, status and next waypoint |
| [COMMAND_HUB.md](COMMAND_HUB.md) | Model roles and how research tasks are issued |
| `experiments/` | Records of individual experiments |
| `reviews/` | Assessments, each attributed to the model that wrote it |

## Data and licensing

No raw market data, account information or private evidence is published here. Where the right to publish market-data-derived numbers has not been established, findings are described in words and their evidence is marked as held locally. No software or data license has yet been chosen for this repository.
