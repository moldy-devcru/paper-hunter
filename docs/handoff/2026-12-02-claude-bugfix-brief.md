# Dispatch Brief — two live-window bugs (Claude executes, Moldy reviews)

**Date:** Wed 2026-12-02 ~02:25 EST
**Author:** Moldy (lead). Operator: mads. Executor: Claude.
**Repo:** `~/dev/paper-hunter`, branch `develop` (at `65b93de` when this brief was written).
**Deploy:** `/opt/paper-hunter` on yharnam, user `paper-hunter`, origin = the local repo (not GitHub).
**Deadline:** merged + deployed BEFORE 09:20 ET today (plan.timer). It is currently ~02:30 ET, market closed.

All file:line anchors and live evidence below were verified fresh against the repo, the
deploy, the journal, and journalctl on 2026-12-02 ~02:20 EST. Do not re-diagnose from
scratch; confirm the anchors still match, then fix.

---

## Scope (exactly two bugs, both rule-neutral)

The v2 window opened 2026-11-19. Eight sessions in, B and C have zero trades. Two
mechanical bugs are responsible for part of that silence. Neither fix may change any
frozen rule, threshold, cap, or checklist semantics. The prereg is sacred.

### Bug 1 — the freshness gate vetoes every intraday trigger (HIGH priority)

**Symptom (live evidence, journal.db `decisions`):**

- 2026-11-20T14:45:03Z: arm C `green_plan_entry_window` trigger fired → VETO
  `stale_snapshot: ... snapshot is -4.7s old`.
- 2026-11-23: `T3b above 707.79` trigger fired on every tick → 1362 VETO rows per arm
  (2724 total), ages -2.0s to -2.6s. Every intraday trigger so far this window died here.

**Root cause (code-verified):**

- `executor/watch_loop.py:1455` — the loop captures `now = clock()` at tick START.
- `tick()` receives that `now`, then calls `provider.watch_snapshot(symbol)`, which does
  network reads taking ~2-5s. `fetched_at` is stamped at read COMPLETION
  (`watch_loop.py:378`, and `WatchSnapshot.age_seconds` at :157-158 computes `now - fetched_at`).
- So age is negative by exactly the read latency. The guard at `watch_loop.py:1001`,
  `stale = age > max_snapshot_age_seconds or age < -1.0`, intended for backwards clock
  jumps, fires on every trigger tick whose read took >1s.
- `DEFAULT_MAX_SNAPSHOT_AGE_SECONDS = 60.0` (watch_loop.py:~102). The 60s budget is correct
  and stays. The bug is WHICH clock reading the age is measured against.

**Fix invariants (all mandatory, implementation choice is yours):**

1. A snapshot fetched during the current tick can never be judged stale by its own read
   latency. Age must be measured against a clock reading taken at/after read completion
   (decision time), not tick start.
2. A snapshot genuinely older than 60s since read completion still vetoes entries.
3. A genuine backwards clock jump still vetoes (preserve the module INTERPRETATION
   semantics; update the comment/docstring to describe the new measurement point).
4. Exits are still evaluated when stale (existing behavior, do not change).
5. The injected `now` still drives all session-time boundaries (15:30 hard close, 16:00
   stop, entry windows). Do not move those to a different clock.
6. The fix must stay deterministically testable (the tick is pure-ish with injected clock
   and provider seam; keep it that way — e.g. an injectable age-clock or provider-supplied
   decision-time stamp, your call).

**Regression tests (required):**

- Repro of the live bug: provider whose `fetched_at` is 3s AFTER the injected tick `now`
  (read-latency artifact) → trigger tick must NOT veto. This test must fail on current develop.
- Snapshot 61s old at decision time → still vetoes, exits still evaluated.
- Existing watch tests stay green; no threshold or checklist assertion changes.

### Bug 2 — EOD crashes every night at the journal-close step

**Symptom (journalctl -u eod.service, every run 11-19 → 12-01):**
`error: AttributeError: 'Position' object has no attribute '__dict__'`, exit 1, AFTER
marks and NO-SHOT writes succeed. `meta.last_eod` is stuck at `{"date":"2026-11-18","streak":10}`.

**Root cause (code-verified):**

- `executor/main.py:896`: `"positions": [p.__dict__ for p in positions]`.
- `Position` is `@dataclass(frozen=True, slots=True)` (`executor/alpaca_client.py:839-840`)
  → slotted dataclasses have no `__dict__`.
- The crash skips the `eod_close` decision row, `set_meta(last_eod)`, and the
  "journal closed for the day" print. Marks + NO-SHOT rows DO land (verified in journal).

**Fix:** `dataclasses.asdict(p)` (works with slots). Grep for any other `.__dict__` /
`vars(` use on slotted dataclasses in executor/ and fix the same class of bug if present
(anchor check: only main.py:896 matched on 12-02).

**Regression tests (required):**

- The existing tests missed this because their position fixtures are not real `Position`
  instances. The new test MUST construct actual `executor.alpaca_client.Position` objects
  and run the eod journal-close path: assert the `eod_close` row is appended and
  `last_eod` meta advances. This test must fail on current develop.

**Repair doctrine (append-only journal):**

- Do NOT backfill or reconstruct the missing 11-19 → 12-01 `eod_close` rows. Honest gaps
  stay gaps (runbook doctrine: a fabricated reconstruction is worse than an empty row).
- `last_eod` self-heals on the first successful run after deploy. No manual meta surgery.
- Note the gap window in the commit message or a short docs/reviews note so the analysis
  side knows those sessions lack close rows.

---

## Out of scope — DO NOT TOUCH (operator decisions pending)

1. **Arm C premium-cap lockout:** every C candidate costs $6.5-8.8k/contract vs the frozen
   $5k cap (0.5 × $10k), `max_contracts=0` daily. This is a prereg design finding for mads,
   not a bug. No cap, DTE, delta, or bankroll changes.
2. **Holiday gate:** timers ran Thanksgiving (11-26) as a session; NO-SHOT row id 12 is a
   closed-market artifact. Gate design + ledger annotation is mads's ruling. No timer
   calendar changes, no row deletes/edits.
3. **Positions-table reconciliation** (journal `positions` table empty since 11-19, watch
   seeds flat) — parked item, separate brief.
4. Frozen rules, checklist thresholds, calibration constants, soak schema: untouched.

## Process requirements

- Work on `develop` (or a feature branch merged to develop), commit(s) signed per the
  repo's existing convention. `npx prettier --write .` before pushing; NEVER bypass the
  pre-commit hook.
- `.venv/bin/pytest -q` fully green + `.venv/bin/ruff check --exclude scratch .` clean.
  Report the test count delta.
- Deploy: pull `/opt/paper-hunter` from the local repo as the `paper-hunter` user, confirm
  the deployed version stamp matches the new commit. The four timers stay enabled; do not
  re-install units.
- **Do NOT manually run live eod/watch/plan against today's date to "verify"** — a second
  live eod pass risks duplicate NO-SHOT/mark writes. Verify via the offline fixture
  transport (`--offline`) and the test suite only.
- First live proof is the natural timer cycle, and Moldy will check it:
  - 09:20 plan / 09:30 watch: no negative-age `stale_snapshot` vetoes on trigger ticks.
  - 16:15 eod: journalctl shows `journal closed for the day`, exit 0, and
    `meta.last_eod` advances to the current date.
- Two-strike rule: same operation fails twice → stop and report the blocker with the
  exact error text. No third silent retry.
- Every state claim in your report needs fresh evidence attached (test output tail,
  `git log --oneline -3`, deployed version stamp, the failing-on-old/passing-on-new test
  names). "Should work" is not a report.

## Report back (keep it under ~40 lines)

1. Commits + shas, test count before/after, ruff status.
2. The two regression test names and proof they fail on `65b93de`.
3. Deployed version stamp from /opt.
4. Anything you found that contradicts this brief's anchors (say so loudly, do not
   silently adapt).
5. Blockers, if any, with exact error text.

Moldy reviews the diff and owns the ship/no-ship call. Questions about frozen rules go
to mads through Moldy, never into the code.
