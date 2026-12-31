# Excavation 003: where the "0.498 bits" figure comes from

Recorded 2026-12-30 by Claude. Documentary work and two checks of code behaviour on synthetic inputs. No market data was fetched and no result was re-run. Activation NONE.

- **Source:** files in the founder's private archive, previewed read-only. Nothing was downloaded, changed or copied into this repository. The files are **held locally** and cannot be checked from here.
- **Updates:** Prospectus 001, addendum 2 (`Sentinel_EAR`, `claude/prospectus-001` at `cdb952c`), which records the sweep file `te_surface_20251031_234629.csv` as not found. It has now been located. Excavation 001, finding 2, is narrowed by this record.

## Findings

1. **A value matching the figure is in the sweep file.** The largest of its 360 rows is 0.4983 bits. **DOCUMENTED**
2. **It is the extreme corner of the sweep.** It sits at the smallest value of the `horizon` column and the largest number of bins. A companion summary file picks the "best" horizon for each setting, and picks the smallest one every time.
3. **It behaves like estimation bias, not a stable signal.** At the same bin count the value roughly halves, or falls further, each time the `horizon` value doubles. It rises steadily with the number of bins. Both are what small-sample bias in a histogram entropy estimator looks like. That `horizon` means sample length is **INFERRED** from this behaviour, because the script that wrote the file was not found.
4. **With three bins, the largest value anywhere in the sweep is under 0.1 bits.**
5. **The sweep shows no preference for a one-step lag.** Lags differ very little, and lag 1 is rarely the largest of the three.
6. **The scripts found beside it do not reproduce it.** None of those read writes this file's columns. Some have defects that make their own outputs unusable. One estimator returned 0 for independent and for perfectly linked synthetic series alike (2,000 trials of each), which agrees with Prospectus 001. Parts of some scripts were blocked by the browser tool and not read.
7. **One script holds 0.498 as a fixed baseline** that other results are divided by. A number used that way is an input, not a measurement.

## Status

**Retire the figure.** It should not be quoted as a measured transfer entropy or used as a target or threshold. This agrees with Prospectus 001, addendum 2, and now rests on the file itself.

What is **not** shown: that the underlying data had no dependence at all. The generating script and its input data were not found, so the sweep cannot be re-run.

## Correction, 2026-12-30

Finding 1 says the sweep file has 360 rows. It has **450** data rows, with `horizon` values 50, 100, 200, 500 and 1000. The lower count came from a capture error in this excavation that dropped rows with a blank standard-deviation field. The largest value, 0.4983 bits, is unchanged, and so are findings 2 and 3.
