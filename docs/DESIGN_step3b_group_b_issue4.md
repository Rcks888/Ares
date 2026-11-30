# Step 3b group B: design for known issue 4 (IBKR hangs and run overlap)

Week of 30 Nov 2026. **Design only.** Nothing here changes Ares code,
configuration or the VPS. Each part needs the reviewer's ruling; then code,
offline tests and a deployment record like the recorders' activations, each
as a later target. Ares stays FROZEN until then.

Status: **v2, APPROVED** (review round 2, 30 Nov; §10). Design approval
only: no code exists, nothing is deployed, Ares stays FROZEN. Revised after
review round 1 (§10). VPS evidence E1/E2
(owner, 30 Nov; §8).

**Review round 1 (30 Nov, bundle `review_bundle_step3b_group_b_issue4_v1`):
CHANGES REQUIRED.** Diagnosis, B4.1–B4.5, Q-B1–Q-B3 and Q-B5–Q-B7 ACCEPT;
**Q-B4 option (a) REJECT**: after the 15-minute wait the report must skip
and alert, not run unlocked. v2 makes that change (B4.4) and records the
rulings (§10).

## 1. Problem

Known issue 4: every Ares process connects to IB Gateway with `clientId=10`
(`engine/data_feed.py:27`), and only `ib.connect` has a timeout (10 s).
`get_live_price` (`data_feed.py:41-62`) calls `qualifyContracts` and
`reqHistoricalData` with no explicit timeout. `run_monitor.sh` and
`run_ares.sh` take no lock.

Three recorded hangs, all inside an IB call of a running process:

| Date | Hung run | Duration | Released | Effect |
|---|---|---|---|---|
| 1 Oct | 17:30 monitor (WBD) | ~3½ h | ~70 s after the 21:00 report's connect was refused (`Error 326`) | report's first price fell back to daily; monitor commit carried the report's GMAB fill; a stale-snapshot overwrite was possible but did not happen |
| 23 Oct | 16:10 monitor | 80 min | 17:30:12, ~7 s after the 17:30 monitor's connect was refused | 17:30 run: TMO "No live price", skipped |
| 17 Nov | 16:10 monitor (TMO, first symbol) | 80 min | 17:30:15, ~9 s after the 17:30 monitor's connect was refused (`Error 326`) | 17:30 run: TMO skipped |

No decision was affected (Logbook 1 Oct, 23 → 27 Oct, 17 → 18 Nov; group A
ruling Q-G3: the gateway was alive each time, issue 3 unobserved).

**What the evidence says.** Each hang ended within seconds to about a minute
of the gateway refusing a second `clientId=10` connect (`Error 326`, E2: the
only three in the retained `cron.log`). None ended by itself. The
release mechanism is unknown, but the consequence for the design is clear:
**today the only thing that bounds a hang is the next cron run colliding with
it.** Separate client ids (B4.3) remove that accidental bound, so they must not
ship before the request timeouts (B4.1).

**Where it blocks.** On 17 Nov it was before the first evaluation, i.e. inside
`_get_ib` or `get_live_price` for TMO. `connect` is bounded at 10 s, so the
block was in `qualifyContracts` or `reqHistoricalData`. E1 (venv: ib_insync
0.9.86): `reqHistoricalData(..., timeout: float = 60)`, so a history request
is already cancelled after 60 s (empty bars, `get_live_price` returns
`None`); `qualifyContracts(*contracts)` has no timeout parameter and waits
for `IB.RequestTimeout`, which is `0` (wait forever). **An 80-minute block
can therefore only be `qualifyContracts`** (inference from the signatures;
not observed per step). The design bounds both.

## 2. Constraints

- `engine/data_feed.py`, `monitor_trades.py`, `daily_report.py` and
  `engine/tracker.py` are in both recorders' `DECISION_MANIFEST`
  (`engine/monitor_observer.py:90`, `engine/admission_observer.py:52`).
  Changing `data_feed.py` changes the recorded decision-manifest digest from
  the deployment commit on. The inspection tools check the digest against the
  file at `repository_commit`, so they stay consistent, but the boundary must
  be named in the deployment record.
- `monitor_trades.py`, `daily_report.py` and `engine/tracker.py` are pinned by
  the statement whitelist and isolation verifiers
  (`tools/verify_statement_whitelist.py`, `tools/verify_recorder_isolation.py`).
  **The design does not touch them.** Code changes are limited to
  `engine/data_feed.py`, the two `run_*.sh` launchers, `start_gateway.sh`,
  `restart_gateway.sh` and one new tool.
- The `get_live_price` contract is unchanged: a float, or `None` on any
  failure. Every caller already handles `None`:
  - monitor (`monitor_trades.py:207`): skips the symbol
    (`live_price_unavailable_cause_unknown`);
  - report (`tracker.py:524`, `1058`, `1194`): falls back to the daily close.
- `tools/pre_parity_snapshot.py` (`_collection_declared`) reads
  `run_ares.sh` line by line: `export ARES_PARITY=1` must stay above a literal
  `python daily_report.py` line. The lock (B4.4) is taken with a file
  descriptor at the top of the script, so that line stays as it is.
- State files are written non-atomically (`save_trades`, `save_pending`,
  `save_queue` open with `'w'` and dump). Killing a run from outside can
  truncate them, so the design uses **no external kill** (§6, Q-B5).

## 3. Design

### B4.1 Request timeouts in `get_live_price` (data_feed.py)

- Set `ib.RequestTimeout = IB_REQUEST_TIMEOUT_S` once after a successful
  connect in `_get_ib`, which bounds `qualifyContracts` (E1: default 0).
- Pass `timeout=IB_REQUEST_TIMEOUT_S` explicitly to `reqHistoricalData`
  (today the 60 s default).
- `IB_REQUEST_TIMEOUT_S = 20`. Normal cost is about 1.5 s per symbol
  (monitor 7–8 s for 5 symbols incl. connect), so 20 s is >10× normal.
- On a timeout (`asyncio.TimeoutError`, or empty bars after the historical
  timeout): write one line to stderr, `disconnect_ib()` so the next symbol
  starts on a clean connection, and return `None` as today.
- The stderr line names the step so the next occurrence says where it hung:
  `[ares data_feed] <UTC time> IB timeout: <symbol> <qualify|history> after 20 s (clientId N)`.
  stderr reaches `cron.log` unbuffered.

Worst case per symbol: connect 10 s + qualify 20 s + history 20 s = 50 s.

### B4.2 Run-level IB circuit breaker (data_feed.py)

After **2 consecutive** timeouts or connect failures in one process,
`get_live_price` returns `None` at once for the rest of the run, with one
stderr line. This bounds a bad run:

- monitor (5 positions): ≤ 2 × 50 s + immediate skips ≈ 100 s;
- report: about 10–15 live-price calls per run, so without the breaker the
  worst case is several minutes; with it ≈ 100 s.

Effect on decisions: the report then uses daily closes for the remaining
symbols and the monitor skips them. Both branches exist today (`Error 326`
on 1 Oct used the report fallback; 23 Oct and 17 Nov used the monitor skip).

### B4.3 Separate client ids (data_feed.py + launchers)

| Process | clientId |
|---|---|
| report (`run_ares.sh`) | 10 (unchanged) |
| monitor (`run_monitor.sh`) | 11 |
| gateway probe (B4.5) | 12 |
| manual / ad-hoc runs | 10 (default) |

`_get_ib` reads `ARES_IB_CLIENT_ID` from the environment, default 10;
`run_monitor.sh` exports `ARES_IB_CLIENT_ID=11`. An unset or invalid value
means 10, so the report path behaves exactly as today. The value is echoed in
B4.1's stderr lines.

Why still needed with the lock (B4.4): after a run dies uncleanly the gateway
can keep the old session's client id for a while; a different id for the next
process avoids an `Error 326` refusal. It also keeps the probe from ever
colliding with a trading run. **Ship only after B4.1** (stage 2, §7).

### B4.4 One lock for all Ares runs (launchers)

Both launchers take the same lock, `/root/ares/ares_run.lock`, for the
**whole script** (Python, Telegram, git commit and push), so two runs can
also never race on the git index or the rebase-and-retry push. It is taken
near the top, after the `export` lines, with a file descriptor:

```sh
exec 9>/root/ares/ares_run.lock
flock -n 9 || { ...skip path...; exit 0; }      # run_monitor.sh
flock -w 900 9 || { ...skip path...; exit 0; }   # run_ares.sh
```

- `run_monitor.sh`: `-n` (do not wait). If busy: print
  `[<date>] monitor SKIPPED: another Ares run holds the lock`, source
  `/root/ares/.env` (today it is sourced only after Python), post one
  Telegram line, exit 0. No commit. The next monitor slot or report covers
  it.
- `run_ares.sh`: `-w 900` (wait up to 15 min; with B4.1/B4.2 a monitor is
  bounded at about 100 s plus Telegram and git). **If still busy: skip and
  alert** (Q-B4, ruled round 1). Print
  `[<date>] report SKIPPED: lock busy after 900 s`, source `/root/ares/.env`,
  post one Telegram alert, exit 0. No Python, no dashboard, no commit. The
  report **never runs without the lock**: reaching the 15-minute limit is
  itself abnormal, and running unlocked would re-open the 1 Oct hazard.
- After taking the lock, each script writes one line to
  `/root/ares/ares_run.holder` (script name, PID, UTC start). Both skip paths
  print that line in `cron.log` and the Telegram message, so the alert says
  which run held the lock and since when. The file is outside the repo.
- The lock is released when the script exits (fd 9 closes), also on a crash.

What a skipped report costs: that run's fills, closes, queue maintenance,
scan and dashboard do not happen. Pending entries and queue items are
handled by the next report (their age limits keep running); open positions
are still checked by the next monitor and report. Nothing is lost from
state, because nothing was written.

With the lock the two monitor runs can no longer share
`/tmp/ares_monitor.txt` (both `tee` to it today).

The lock also removes the 1 Oct hazard: a monitor holding an old snapshot of
`virtual_trades.json` while the report fills or closes trades.

The lock is not a Python change and leaves the recorders untouched. A
skipped monitor or report leaves no heartbeat; the inspection shows a missing
cycle, and the `cron.log` line and Telegram alert explain it.

### B4.5 Gateway probe, log-only (new tool + restart_gateway.sh)

Per Q-G3: log-only, no restart authority.

- New `tools/gateway_probe.py`: connect with `clientId=12`, timeout 10 s;
  `reqCurrentTime()` with `RequestTimeout` 10 s; disconnect. It appends one
  JSON line to `/root/ares/gateway_probe.jsonl` (outside the repo, so it never
  enters a cycle commit) with: UTC time, `pgrep` result, connect ok and time,
  request ok and time, error class. It always exits 0 and never sends orders.
- `restart_gateway.sh` runs it after its existing check, at the three existing
  slots (13:00, 16:00, 17:25 UTC). At 13:00 the gateway was just (re)started;
  the probe runs after the existing `sleep 30`, and the line records
  `seconds_since_start` so a slow login is not read as a fault.
- `start_gateway.sh`: `> /root/ares/gateway.log` becomes `>>`, so each day's
  gateway log is kept. (Size: 14 lines a day.)

Promotion to restart authority is a separate later decision, after at least
4 weeks of probe lines.

## 4. What changes in behaviour

| Situation | Today | After |
|---|---|---|
| IB request never answered, monitor | run hangs until another run collides (80 min ×2) | symbol skipped after ≤ 50 s; breaker skips the rest |
| same, report | run hangs (none seen yet in a report) | daily-close fallback after ≤ 50 s |
| monitor still running at next slot | both run, shared client id refuses one | second monitor skipped with a log line and Telegram notice |
| monitor still running at report | report's first prices refused → daily fallback | report waits ≤ 15 min; if still locked, report skipped with an alert naming the holder |
| normal day | — | identical; only the monitor's client id differs |

No change to signals, exits, sizing, queue rules or the config file.

## 5. Tests (offline, before any deployment)

New `tests/run_data_feed_timeout_controls.py`, with a fake `ib_insync`
module (no gateway, no network), following the stub style of
`tests/run_monitor_admission_entrypoint_controls.py`:

1. normal: qualify + bars → rounded close; one connect per process.
2. qualify blocks → `None` after the timeout, stderr line names
   `qualify`, connection dropped, next symbol reconnects.
3. history returns empty after timeout → `None`, stderr names `history`.
4. breaker: two failures → third call returns `None` without calling IB.
5. client id: unset → 10; `11` → 11; `abc` → 10.
6. connect refused (`Error 326`-like) → `None`, counts towards the breaker.

Launcher lock: a shell control holding the lock with `flock` and running
dry-run copies of the launchers (Python, Telegram and git replaced by
stubs), asserting:

7. `run_monitor.sh` with the lock held: SKIPPED line with the holder line,
   exit 0, Python stub not called.
8. `run_ares.sh` with the lock held past a shortened wait: SKIPPED line,
   alert stub called once, Python, dashboard and git stubs not called.
9. `run_ares.sh` with the lock released during the wait: runs normally.
10. `tools/pre_parity_snapshot.py` still reports the `ARES_PARITY`
    declaration valid for the changed `run_ares.sh`.

Existing checks must stay green: `tools/run_activation_checks.sh` and the
whitelist/isolation verifiers (they should, since the pinned files are not
touched).

## 6. Not in this design

- External wall-clock kill (`timeout 15m python ...`): state saves are not
  atomic, so a kill can truncate state. Excluded unless saves become atomic
  (that touches `tracker.py`, a pinned file). Q-B5.
- Gateway restart authority (issue 3): later, after probe evidence.
- Known issues 1 (delisting alert), 8 (cache), dashboard queue lag: other
  group B items, separate designs.
- Switching `ib_insync` to `ib_async` or upgrading: not needed.

## 7. Deployment (later target, after approval)

1. Code + tests on a branch; review of the diff.
2. Two deployments (Q-B6, ruled round 1):
   - **Stage 1:** B4.1 timeouts, B4.2 breaker, B4.4 shared lock.
   - **Stage 2**, at least a week after stage 1 with its cycles inspected:
     B4.3 client ids, B4.5 probe and appended `gateway.log`.
   - Never B4.3 before B4.1.
3. Pre-deployment: last cycle inspected PASS. Post: next 4 cycles inspected
   with both tools; decision-manifest digest change at the deployment commit
   recorded; `cron.log` has no B4.1 or SKIPPED lines on a normal day; after
   stage 2, probe lines appear at 13:00, 16:00, 17:25.
4. Rollback: `git revert` of the deployment commit, owner pulls on the VPS.
   No state migration.

## 8. VPS evidence (owner, Mon 30 Nov)

- **E1** venv `ib_insync` **0.9.86**; `IB.RequestTimeout` **0**;
  `reqHistoricalData(..., timeout: float = 60)`;
  `qualifyContracts(self, *contracts)` (no timeout).
- **E2** `cron.log` lines matching `TimeoutError`, `already in use`,
  `Peer closed`, `Error 326/1100/1102/2110`: three `Error 326` + `Peer closed
  ... clientId 10 already in use?` pairs (lines 8188, 13029, 18751 = 1 Oct,
  23 Oct, 17 Nov), one `API connection failed: TimeoutError()` (18769,
  17 Nov), and two Telegram reply lines (8205, 13046) that match because the
  next `cron.log` output is appended to the curl JSON, which has no trailing
  newline (group A §A3; 13046 carries the 23 Oct connect timeout). No
  gateway connectivity errors (1100/1102/2110). **The three known hangs are
  the only ones in the retained log.**

## 9. Questions put to the reviewer (round 1)

- **Q-B1** Timeout value 20 s per request (connect stays 10 s)?
- **Q-B2** Include the run-level breaker (2 consecutive failures)?
- **Q-B3** Client ids 10 report / 11 monitor / 12 probe, via
  `ARES_IB_CLIENT_ID` with default 10?
- **Q-B4** Report finds the lock busy after 15 min: (a) run without the lock
  and log it, or (b) skip the report and alert? I propose (a): a skipped
  report loses a decision day, and with B4.1/B4.2 a monitor cannot hold the
  lock that long unless something else is wrong.
- **Q-B5** Agree that no external kill is used while state saves are
  non-atomic?
- **Q-B6** One deployment, or two (timeouts + lock first, client ids + probe
  a week later)?
- **Q-B7** Probe log outside the repo (`/root/ares/gateway_probe.jsonl`), or
  inside `logs/` so it is backed up by the cycle commits?

## 10. Rulings

Round 1 (30 Nov, v1): **CHANGES REQUIRED**, one blocking change.

| Item | Verdict | Note |
|---|---|---|
| Diagnosis | ACCEPT | `qualifyContracts` attributed by elimination; the logs do not show the blocked statement. Release on collision is an observation, not a demonstrated mechanism |
| B4.1 / Q-B1 | ACCEPT | 20 s; `RequestTimeout` bounds blocking requests; explicit history timeout |
| B4.2 / Q-B2 | ACCEPT | breaker included; only existing branches (daily fallback, monitor skip) |
| B4.3 / Q-B3 | ACCEPT after B4.1 | 10 report / 11 monitor / 12 probe |
| B4.4 | ACCEPT | monitor skip; report 15-minute wait |
| Q-B4 (a) run unlocked | **REJECT** | would fail open on the integrity control (1 Oct hazard) |
| Q-B4 (b) skip + alert | ACCEPT | **v2: B4.4 changed accordingly** |
| B4.5 | ACCEPT | log-only, no restart authority |
| Q-B5 | ACCEPT | no external kill while saves are non-atomic |
| Q-B6 | ACCEPT | two stages: B4.1+B4.2+B4.4, then B4.3+B4.5 (v2 §7) |
| Q-B7 | ACCEPT | probe log outside the repo |

No code, VPS, strategy, queue, sizing, exit-policy or configuration change is
approved by the design review. Ares remains FROZEN.

v2 changes, all in response to Q-B4: B4.4 report skip path; holder line
(`/root/ares/ares_run.holder`) so a skip alert names the lock holder; the
cost of a skipped report; §4 table row; tests 7–10; §7 written as the two
ruled stages. Round 2 asked: Q-B4 (v2) closes the blocker? Q-B8 holder line
acceptable?

Round 2 (30 Nov, v2, bundle `review_bundle_step3b_group_b_issue4_v2`):
**APPROVED.**

| Item | Verdict | Note |
|---|---|---|
| Round-1 blocker | CLOSED | the lock fails closed |
| Q-B4 skip + alert | ACCEPT | running unlocked after the timeout is **prohibited** |
| Q-B8 holder line | ACCEPT | diagnostic only, not ownership: `flock` on `ares_run.lock` is the authority. A skip path may read the previous holder in the short gap between lock and rewrite; harmless |
| Launcher placement | ACCEPT | fd lock near the top keeps the literal `python daily_report.py` line after `export ARES_PARITY=1` |
| B4.1, B4.2, B4.4 | ACCEPT | stage 1 |
| B4.3, B4.5 | ACCEPT | stage 2, at least one inspected week after stage 1; B4.5 log-only |
| Scope | PASS | pinned decision files, strategy, exits, sizing, queues and config untouched |

Next, each a separate reviewed target: stage 1 code and offline tests;
stage 1 deployment; stage 2 code, tests and deployment.
