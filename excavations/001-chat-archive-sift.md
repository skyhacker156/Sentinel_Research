# Excavation 001: chat archive sift

- **Source:** the founder's archive of about 280 conversations with another AI assistant (Grok). Held locally.
- **Read by:** Claude, read-only, December 2026, over two passes.
- **Coverage:** about 95 conversations opened, chosen by title, oldest first. Many were read only in part (mainly the questions and the start of long replies). Some replies did not load, and one passage was blocked by the browser tool and left unread. Personal conversations are outside this record. **This is not a complete review.**

Everything below is **DOCUMENTED** (stated in a retained record, not independently checked) unless labelled otherwise.

## Research findings

1. **No new testable trading edge was found** in what was read. **NEGATIVE**, limited to the coverage above.
2. **No measurement behind the "0.498 bits" transfer-entropy figure has been found.** A conversation in the archive states that it was typed into code. This agrees with Prospectus 001, addendum 2, which recommends retiring it. One assistant reply advised keeping it as a target for later convergence tests. That advice should not be followed: tuning or testing toward a hand-entered number cannot confirm it. **Update:** a sweep file holding a matching value was later located; see [Excavation 003](003-te-figure-provenance.md). The advice to retire the figure stands.
3. **Assistant endorsements are not evidence.** Some replies described the transfer-entropy trading work as validated. This excavation found no measurement supporting that description. Do not reuse it.
4. **A trading-signal test built on crowd selection was never completed.** It has no result, positive or negative. **OPEN**
5. **A test-suite weakness was reported:** an earlier suite reported success while missing most deliberately planted faults. The counts are already recorded in `rediscovery/001/DISPATCH_GPT_001.md` on branch `claude/rediscovery-001-a`.
6. **A search for a suspected defect in a transfer-entropy engine inspected no code**, because none was available to that assistant. It is not evidence either way. **OPEN**
7. **Public datasets for sensor-fusion testing:** an assistant audit found none that met every stated requirement (several channels measuring the same state, a time series, and truth independent of those channels). The dataset later used in Excavation 002, Round 8, was one the audit had rejected.
8. **Naming hazard:** one conversation confused the internal S³ construct with an unrelated company of a similar name. Its content should not be read as describing Sentinel's work.

## Suggested use

Treat the archive as a source of leads and dates, not of findings. A claim taken from it needs its own record in a repository before it is relied on.
