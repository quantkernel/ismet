# Gap Matrix

The honest status of every requirement in [MASTER_PROMPT.md](MASTER_PROMPT.md).
Update it in the same change as the work.
Last assessed on 2026-11-10 at version 0.4.0.

**Overall: P0 is done, P3's stated scope and exit are met with its optional order types still missing, P1, P2, and P5 are partial, and P4 and P6 have not started.**
P5 work began before P4's evidence exists, which departs from the brief's phase order: P4 is blocked on accounts, and the FIX engine and audit work did not need it.
ISMET has never placed an order at a real broker, so it is not production-ready.

| Status | Meaning |
|---|---|
| Proven | Built, with tests that fail if it breaks, confirmed by deliberate mutation where noted |
| Built | Exists and is tested, with a named limit on the evidence |
| Partial | Some of the requirement exists |
| Missing | Does not exist |
| Blocked | Needs something only a person can provide |

## Evidence behind "Proven"

- Crash safety: tests in `tests/execution/test_sigkill.py` deliver real `SIGKILL` at each send step and at random moments, and a matrix of simulated crashes covers network faults.
- Tests that catch regressions: 59 hand-written mutants of the safety-critical code in `mutation/mutants.toml`, covering the order manager, kill switch, journal, order state, pre-trade risk, HTTP retry rules, the FIX session and provider, cancellation, decimal arithmetic, and the bar checks of the conformance suite.
  All 59 were killed on 2026-12-23 by `uv run --python 3.10 --extra dev python scripts/mutation_check.py`, which takes about 6 minutes.
  On Python 3.12 or later one mutant, of a workaround only older interpreters need, does not apply and is reported as such.
  Five first survived, and four new tests now kill them.
  The 59th came with the fix for a reconciliation race that the other 58 did not cover: a pass closed as never sent an order whose send had returned after the pass listed it, and reconciliation then reported it as an orphan and engaged the kill switch.
  The test that kills it releases the send and the venue's answer by hand, so it does not depend on timing.
  A weekly CI workflow repeats the run, and passed with the 54 mutants then committed on 2026-11-09; a unit test fails when a refactor stops a mutant from applying.
- Independent review: three fresh-context reviews reproduced about 100 defects in the first version of the core, each fixed with a regression test. A later review covered `ismet.fix`, the adapters, and the rest of the change, by reading and tracing, and its findings were fixed in the same change with regression tests. No second review has judged those fixes.

Mutants are hand-picked, so "59 of 59" says the listed risks are covered, not that all behaviour is.
An earlier, uncommitted set of 88 mutants is retired; the committed catalogue replaces it and anyone can rerun it.

## Known limits

- Reconciliation can report a fill mismatch that does not exist.
  If the venue's fill query lags its status query, and the stream delivers the missing fill while the pass asks for the status a second time, the pass still reports `fill_mismatch`, although ismet and the venue then agree: the detail reads like `ismet has 50 filled, venue reports 50`.
  This fails closed, and new orders stop until an operator releases the halt.
  Reproduced on 2026-12-23 by a test that is not in the suite; not fixed.
- A reconciliation pass can restate an order from an answer older than a fill, and still report itself clean.
  If the venue holds other terms than ismet does, and a stream fill lands before the pass records them, that record is dropped but the pass carries on with what it read earlier.
  In the reproduction a partially filled order went back to `ACCEPTED` with its fill kept, and kept its quantity of 100 while the venue held 80, in a pass that was complete with no breaks.
  The next pass corrected both.
  Reproduced on 2026-12-23 by a test that is not in the suite; not fixed.
- A lost FIX 150=G before a crash can cause a false overfill halt on restart: the first reconciliation runs before the stream replays busts, so it books the corrected fill while the old one still counts. This fails closed, and clears after an operator release.
- The first FIX sequence reset of a session period makes the prior period's messages unrequestable. With an order working and a previous connection that did not end with a clean Logout exchange, the reset halts through the quarantine until an operator releases it. After a clean Logout, a report the venue sent while we were logged out is caught only by the reconciliation CumQty comparison on an open order.
- A FIX SequenceReset-GapFill over a report the venue no longer holds is not visible when it arrives. The next report on that order whose CumQty differs from the fills received, below for a lost bust or correction and above for a lost fill, halts through the quarantine and ends in a `FILL_MISMATCH` break. With no later report, only reconciliation of an open order can catch it.
- XBOM and XSHG data, and the aliases XNSE and XSHE, ends on 2026-12-31, and orders on those venues are then refused unless they rest for later.
  The newest exchange_calendars (4.13.4, checked 2026-12-19) still ends there, and neither NSE/BSE nor SSE had published its 2027 list by then; an operator extends a venue from its own holiday circular with `TradingCalendar.extended_through`, as docs/OPERATIONS.md describes.
- XSES runs through 2027-12-31 from a bundled extension (`calendars/data/extensions.json`) built from Singapore's gazetted 2027 public holidays.
  Like the snapshot's earlier XSES years, it models no half days on the eves of Chinese New Year, Christmas, or New Year.
- XKRX opens and closes an hour late on the college entrance exam day, and the source lists those days only through 2025-11-13.
  The 2026 exam day and later ones read as regular 09:00 to 15:30 sessions until the source lists them; an operator can set the hours with `TradingCalendar.with_hours`.
- The source can add a closure after the fact: exchange_calendars 4.13.3 added the HKEX typhoon and rainstorm closures of 2023-09-01 and 2023-09-08, and releases before it showed those days as sessions.
  The weekly drift workflow catches such a change within a week of the release, and the snapshot is then regenerated.
- The only bundled weekend sessions are XBOM's (and so XNSE's) Saturdays of 2024-01-20 and 2025-02-01, which exchange_calendars 4.13.4 added.
  The source still omits others that the press reported for BSE and NSE, including 2020-02-01, 2024-03-02, 2024-05-18, and Sunday 2026-02-01; they read as closed here.
  That list is not exhaustive: Diwali Muhurat sessions that fell on a weekend, such as Sunday 2023-11-12, and earlier Budget-day sessions, such as Saturday 2015-02-28, are absent too.
  None of their hours have been checked against exchange circulars.
  An operator can add a confirmed one with `TradingCalendar.with_hours`.
  The press reported 2024-03-02 and 2024-05-18 as two short sessions each; for such a day, set the gap between them with `with_hours(..., break_start=, break_end=)`, or the calendar reads as open through it.
- Conformance asks for bars up to the close of the current minute, which contains the bar still forming, and fails a provider that returns it, but the Binance and Coinbase recordings were made before it asked that far.
  Their replayed runs stop the clock just inside the recorded minute, so the request matches the recording, and the forming bar there is one the recording already shows closed; neither adapter has been checked against a forming bar by conformance, only by its own adapter tests.
- Conformance finds missing bars only for a provider declaring `bars_every_interval`, since many vendors omit intervals with no trades.
  Only the mock declares it: whether Binance or Coinbase serve a bar for an interval without trades has not been checked, so for them a missing bar, or bars of a longer interval mislabelled as the asked one, such as one every 30 minutes labelled 1m, still pass.
- The private code for the simulated venue changed from `XSIM`, which is a real MIC, to `ZSIM`.

## P0 Correctness

| Requirement | Status | Evidence |
|---|---|---|
| Clock skew, locked and crossed markets, zero and negative prices are valid data | Proven | `tests/unit/test_correctness_regressions.py` |
| Exact decimal arithmetic, independent of ambient context | Proven | same; ADR 0001 |
| ISO MIC and currency validation; ISIN, CUSIP, SEDOL, FIGI, LEI check digits | Proven | same; snapshots from the publishers |
| No resend of a non-idempotent request | Proven | same |
| Nanosecond timestamps, tick ladders, session-based daily bars | Proven | same |
| Sequence gaps reach the consumer | Proven | `tests/marketdata/test_quality.py` |

## P1 Foundations

| Requirement | Status | Note |
|---|---|---|
| Domain model: money conventions | Partial | `QuoteConvention` and minor-unit codes exist. Bond clean and dirty pricing and accrual are not implemented. |
| Contract specs | Partial | Option and future terms are validated. Chains and continuous contracts are missing. |
| Point-in-time security master | Built | `SecurityMaster` works but ships empty: no vendor feeds it yet. |
| Corporate actions | Built | Split and dividend back-adjustment. A dividend needs the bar of the session before its ex-date, or an explicit `price_factor`. Rights, spin-offs, and mergers need an explicit factor. No vendor feeds it yet. |
| Calendars | Built | 24 venues and 4 aliases, checked against the source (4.13.4 in CI, the newest weekly). The snapshot runs to 2027-12-23, a year past its generation. XNSE, XBOM, XSHG, XSHE data ends 2026-12-31; XSES runs to 2027-12-31 from a bundled extension of gazetted holidays; an operator can extend a venue from its published holiday list. Aliases are stated assumptions, and are not checked against the source. |
| Pre-open, auction, extended sessions | Missing | Regular hours and breaks only. |
| Data quality monitor | Built | Not wired into streams by default; the caller runs it. |
| Conformance v2 | Proven | Market data and trading suites. Tests prove the trading suite catches broken adapters, and the market data suite catches bars still forming and, for a provider declaring `bars_every_interval`, missing bars. |

## P2 Market data

| Requirement | Status | Note |
|---|---|---|
| Binance, Coinbase adapters | Built | Public data only, on recorded fixtures and one manual live run. Reviewed by reading. Coinbase bars from an outdated CDN copy are flagged `STALE`; the `Date` and `Age` headers decide that, and only a later request can do better. |
| Polygon, Alpaca, Kite, Interactive Brokers | Blocked | Needs accounts or API keys to record real fixtures. Not started. |
| Sync facade, CLI | Proven | Tested through the real entry points. |
| Pandas and Polars export | Built | Decimals stay exact by default. |
| Book builder | Proven | Not yet used by an adapter's stream. |
| L3, auctions, imbalances, greeks, funding, open interest | Missing | Models and adapters do not exist. |
| Gap recovery on streams | Partial | Gaps are reported and flagged. Lost messages are not backfilled. On Binance and Coinbase, which declare `gates_streams`, the adapter's flags decide what is a gap, because venue sequence numbers are sparse, so `on_gap` reports `missing=0` there, and the first quote after a reconnect counts as a gap. |
| Bitemporal bar store, backfill accounting | Proven | SQLite. A Parquet store is not built; export through dataframes. |
| Generated adapter matrix, docs site | Missing | The README table is hand-written. |

## P3 Execution safety

| Requirement | Status | Note |
|---|---|---|
| Order state machine | Proven | Exhaustive table, stateful property test. |
| Durable journal, crash recovery | Proven | Real `SIGKILL`. Only a process kill was tested, not a power cut, so flush behaviour rests on SQLite and the drive. |
| Pre-trade risk | Proven | Fails closed. Locates are a caller-supplied hook. |
| Kill switch | Proven | Across processes. Limit: if the journal is down when it is engaged and the process then stops, the engagement is lost, and this is logged at critical level. |
| Simulated venue | Built | Faults modelled on broker behaviour from general knowledge, not validated against any broker. |
| Reconciliation | Proven | Orders, fills including closed orders, positions. The sweep window is durable. Two races with the execution stream are open and listed under Known limits: a false fill mismatch, and a stale restatement in a pass that reports itself clean. |
| Gross exposure | Built | Current marks refreshed per order, never cost basis. Fails closed across currencies, since no rate table exists. |
| Brackets, OCO, multi-leg | Missing | Not in the brief's P3 scope, listed for honesty. |
| Client-side order emulation | Missing | Deliberately absent. |

## P4 Paper trading

| Requirement | Status | Note |
|---|---|---|
| Round trips on Tier 1 sandbox or paper accounts | Blocked | Needs accounts. |
| Two-week soak | Blocked | Needs the above. |

## P5 Institutional

| Requirement | Status | Note |
|---|---|---|
| FIX 4.2, 4.4, 5.0 SP2 session and order entry | Partial | **Experimental.** 567 tests against a Python test acceptor, plus literal frames from the specification. A real QuickFIX acceptor interop run (44 passed, 1 skipped) was repeated by hand on 2026-11-06, against the code of that date; QuickFIX is not in CI, so a later change can break interop unseen. No real counterparty. Reviewed by reading only. Open orders and fills come from the local record, so outside orders are unseen, and the session's own fills are missing too if their reports never arrived before a reset. A provider with no account API has no position check to catch that. Trading conformance passes with one declared exception, `run_trading_conformance(unknown_status_error=TransportError)`: an order with no local row raises rather than looking dead. The order manager reads that as not found only when the store id journalled with the send equals the current store's, since then the missing row proves the order never left. After a lost store the order stays unknown until an operator resolves it. |
| ITCH, OUCH, SBE parsers | Missing | |
| Audit trail | Proven | Hash chain, append-only triggers, anchor file. Not assessed against Rule 17a-4. |
| Control mappings | Partial | SEC 15c3-5, Reg SHO, MiFID II RTS 6 and RTS 25, SEBI, with unverified items marked. DORA, MAR, MiCA, and CAT are not mapped. |
| Metrics | Built | Protocol and hooks, and an OpenTelemetry adapter in the `otel` extra, tested against the SDK's in-memory reader. Not run against a real collector. |
| Runbook | Built | Not yet tested by a person other than its author. |
| Threat model, supply chain | Built | The CI matrix, CodeQL, and Dependabot have run; the release workflow, with attestation, SBOM, and the release gate, has not, since no version tag has been pushed. Action commits were checked once against upstream tags with `git ls-remote`, which shows the tag points at the commit and says nothing about its contents. |
| Vault, KMS, keychain, rotation | Missing | |
| Performance gates | Built | Generous CPU budgets. Group commit is not built. |
| Post-trade accounting | Built | Lots, P&L, per-currency fees, slippage. `Valuation.fills_with_unknown_fee` says when fees are a lower bound. `AVERAGE` lots round at the decimal context, so their P&L is not exact. Exchange taxes such as STT and settlement cash are not modelled. |
| Allocations, full TCA | Missing | |

## P6 1.0

| Requirement | Status | Note |
|---|---|---|
| Tier 2 providers | Missing | |
| Provider template, migration guides | Missing | |
| External security review | Blocked | Needs a person. |
| Three design partners | Blocked | Needs real users. |
| Legal and licensing review | Blocked | Needs counsel. |

## What is needed from a person

1. Paper or sandbox API keys for Alpaca, Interactive Brokers, Zerodha Kite, and Polygon.
2. A FIX counterparty's test environment.
3. An external security review, design partners, and a legal review of licensing and disclaimers.
