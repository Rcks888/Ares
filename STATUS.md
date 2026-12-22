# Ares: current status

Last updated: 2026-12-22. This page is the entry point. History is in
`Ares_Logbook.md`, full reference in `README.md`, finished investigations in
`archive/`. Everything removed in the cleanup is kept at tag
`checkpoint-2026-10-12`.

## State: FROZEN

The bot runs as is: paper trading only, V3.1, on the VPS (`/root/ares/Ares`).
No code changes without an explicit decision. Phase 5, policy unification and AI
modelling remain prohibited.

## Plan and timeline

The main flow (agreed Oct 9), and where things stand:

```
✔ 0. Recorder repairs accepted   (v7 accepted 2026-10-12, branch 28ae5f0)
✔ 1. Conditional recorder activation   (5fd13e9 on the VPS, 2026-10-13; rollback pre-tested)
✔ 2. First monitor-cycle inspection  → CHECKPOINT   (2026-10-15: both nights, 4 cycles, PASS)
✔ 3. Admission-source capture (separately reviewed, both routes): design r5 accepted 2026-10-21; implementation M1 accepted 2026-10-29, M2 accepted 2026-11-03 (recorder/admission-v1 5d274de, not merged, not active); M3 accepted 2026-11-12 (a00b185; design r6 accepted 2026-11-11); M4 built 2026-11-16 (dd5f2f0); M4 accepted 2026-11-16 (round 2, d8c9633); M1–M4 all accepted; activation review v1 APPROVED 2026-11-16; **activated `4ff6bfe` on the VPS 2026-11-16 07:52 UTC** (rollback pre-tested, 40/40 checks on the live tree); first inspection 2026-11-17, all four cycles together (A5 deviation: the same-evening report inspection was missed): admission PASS, monitor PASS, parity 10/10 MATCH; then routine inspections, evidence collection
▶ 3b. Ops reliability while step-4 evidence accumulates (agreed 2026-11-18)   ← HERE: group B issue 4 **stage 1 implementation APPROVED at `1bdd65e`** (14 Dec, review round 2) on branch `ops/issue4-stage1`: not merged, not deployed. Next: stage 1 deployment review, not before January. Design v2 APPROVED 30 Nov (`docs/DESIGN_step3b_group_b_issue4.md`; two stages). Group A **APPROVED / COMPLETE** (review rounds 1 and 2, 23 Nov); A4 SSH key-only **applied 23 Nov** (issue 5 closed)
       A: environment / investigation, no Ares code: known issues 5 (SSH key-only), 3 (wedged gateway), the tzdata tracebacks, the 13 Nov "55 screened"
       B: ops reliability in code, reviewed design first, deployed like the recorders: known issues 4 (monitor lock, call timeouts, client ids), 1 (delisting alert only), 8 (cache), dashboard queue list
       C (V4 boundary, after step 4, not 3b): known issues 7, 9, 10, 11, 12, 13 and the sizing defect
◻ 4. Evidence-informed decision on which exit policy is authoritative
```

By week (Mon–Fri). Update the "Actual" column at the end of each week, and say
why if it differs from the plan.

| Week | Planned | Actual | Change vs plan |
|---|---|---|---|
| Aug 27 – Sep 4 | V1, then V2/V2.1 | as planned | — |
| Sep 7 – Sep 25 | V3, data cleaning, parity build | as planned | — |
| Sep 28 – Oct 2 | parity (Phase 4) live; vacation from Oct 1 | parity started around Sep 29 | — |
| Oct 5 – Oct 9 | vacation; resume | incident (Oct 7), reconciliation, recorder designed, built and reviewed | unplanned: incident work |
| Oct 12 – Oct 16 | recorder activation, Mon 16:10 UTC | HOLD from review → repair round 2 → pause → checkpoint, audit, cleanup, WBD closed → v3 update → inspection-tool rounds v4–v7 → **accepted Mon** → **activated Tue 13 Oct** (`5fd13e9`) → **inspection Thu 15 Oct: PASS, both nights** → checkpoint | one day late against the original Mon date, a week early against the replan |
| Oct 19 – Oct 23 | step 0 review → steps 1–2 → checkpoint | (steps 0–2 done the week before) route audit, step 3 design r1–r5, **r5 accepted for implementation review Wed 21 Oct**. Monitor inspections Mon–Thu: 8 cycles, all PASS. Unplanned, Thu 22 Oct: eMudhra CA response, environment only (venv certifi 2026.10.19, emSign roots removed from the gateway JRE, DigitalOcean firewall inbound 22 only), all three verified 23 Oct. SKYD closed at TP (clean sample 10, W 2/10). Finding: AMP cache regression (known issue 8) | pulled forward; step 3 design done a week early; security work unplanned, no code change |
| Oct 26 – Oct 30 | **1st: Finviz** (if still broken on 23 Oct night): identify the cause, design and review a minimal fix with the reviewer. **2nd, if time:** step 3 implementation on `recorder/admission-v1` (not activated) | **Both done.** Finviz fixed Tue 27 Oct (D-004, `2e45851`, no reviewer round, by user decision). On the VPS since the 27 Oct 13:32 report: 103 screened. Signals resumed: RRC and SGRY (27 Oct) filled 28 Oct, so 5/5 slots; ICLR, KNSA and BRZE queued (28 Oct). Step 3 split into milestones M1–M4. **M1** built Tue–Thu, committed Thu 29 Oct (`00aee55`, `d25bec3`). Implementation review v1, Thu 29 Oct: 2 blocking findings, fixed the same day (`a6dd2f1`). **v2 accepted for M1** (not merge, deploy or activation). Monitor inspections Mon–Thu nights: 8 cycles, all PASS (Fri's on Mon 2 Nov). Thu 29 Oct: INSM scaled out on a gap and closed at TP (clean sample 12, W 3/12); BRZE promoted by the monitor and filled. DST: D-005. Finding: the 13:30 scan reads a one-minute bar (known issue 11) | the reviewer round dropped for Finviz; step 3 implementation started a week early and is planned in four milestones, one a week |
| Nov 2 – Nov 6 | **Step 3 M2**: capture controls, one per outcome (all 9 fill outcomes, both queue branches, every promotion early return and candidate outcome); completion and partial outcomes; cross-recorder pairing; monitor entrypoint ordering; recorder unimportable or unwritable; data-feed call counts; end-to-end run of the real `daily_report.py` entrypoint. Also D4 (A2 three-valued, inconsistency as a `contract_violation`), the G2 naming ruling, and `repro_pack.py --only N`. **Done when** implementation review v3 accepts M2. Checkpoint also runs the D-005 check | **Tue 3 Nov: review candidate built.** `2470a50` (D4 + controls) and `00303ec` (G2 §4.1 amendment) pushed on `recorder/admission-v1` only. Full-repo run at `00303ec`, 0 uncommitted paths: all exit 0 (A2 11, report entrypoint 16, capture 44 new, monitor admission entrypoint 34 new, report end-to-end new; isolation pairs 142/20/55 unchanged). G2: only `schema_version` → `record_schema_version` is naming-only; C1 (`missing_fields` not emitted), C2 (`run_kind` null on failure), C3 (§4.5 completion flags) open, reviewer's suggestion requested. O1 recorded (BaseException in the monitor flush skips the admission block). Bundle `review_bundle_admission_impl_v3` sent. **Review v3 (Tue 3 Nov): delta acceptable, no new blocker; M2 not yet accepted.** D4 closed; schema rename accepted; C2 accepted as explicit unknown evidence (not a valid scheduled/manual classification); C3 accepted if completion is read from the flag matching `decision_path`; O1 accepted as a recorded limitation, not coverage. **C1 blocks G2:** reviewer probe showed a returned-pending admission with no timestamps, position counts or `max_positions` gets `record_complete: true`, so it means "no implemented violation fired", not "capture complete". Reviewer reproduced hashes, pairs 142/20/55, smoke and end-to-end (stubbed indicators); 4 longer suites (25/16/34/44) timed out there and remain supplied evidence. **C1 fix `5d274de`** (branch only, pushed): `REQUIRED_FIELDS` per kind and state, `missing_fields` emitted, `record_complete` = returned + nothing missing + no violation; two rules for ruling (a raised call is never complete; unconditional saves on a returned path must be `completed`). Capture 55/55 (c50–c53, k01–k04, 11 mutants), e2e 22 checks; full run at `5d274de` 31/31 exit 0. Bundle `review_bundle_admission_impl_v4` sent. **Review v4 (Tue 3 Nov): C1 accepted, G2 closed** (R1: a raised call is never complete; R2: unconditional saves must be `completed`, call completion not disk persistence; C2, C3, O1 wording accepted). Reviewer reproduced hashes, capture 55/55 and end-to-end 22/22 (stubbed indicators). **M2 milestone ruling (Tue 3 Nov): ACCEPTED** for `2470a50` + `00303ec` + `5d274de`; D4 and G2 closed, O1 kept as a limitation. Reviewer reproduced `--only 4` 25/25, `--only 6` 16/16, `--only 7` 34/34; real-indicator full run is supplied evidence. Milestone only: no merge, deploy or activation. **Target done.** **Checkpoint Fri 6 Nov:** monitor inspections Mon–Fri nights, 10 cycles, all PASS (Fri's inspected Tue 10 Nov). D-005 check done: 21:00 price and RSI final, `vol_ratio` short by 2–22% (known issue 11); cron kept. Wed 4 Nov: RRC stopped out by the monitor (−$14.34, known issue 9), TBBB promoted and filled at the session's open (known issue 7); clean sample 13, W 3/13, −$94.47. Finding: winter 13:30 report uses extended-hours IBKR prices (known issue 13) | M3 not pulled forward |
| Nov 9 – Nov 13 | **Step 3 M3**: verifier extensions (statement whitelist, call-site inventory, writer inventory and save data flow); persistence and save-chain controls, C-HANDOFF, C-ENUM. Done when the review accepts M3 | Mon 9 Nov: owner's holiday, no work. Tue 10 Nov: Fri and Mon monitor cycles inspected, 4 PASS. **Wed 11 Nov:** `39f6c81` (call-site inventory), `f13be1e` (statement whitelist), `4d750d5` (writer inventory). **Round 1: not approved**, 2 false passes (indirect `tracker.__dict__` caller; read before binding, W5 rejected); W1–W4 ruled. Fixes `1b4efb5` (call inventory 35/35, whitelist 51/51, design r6). **Round 2: approved for scope**: both findings closed, r6 accepted (`f6e0776`), ext. 3 and X1–X7 accepted; not M3 acceptance. Persistence, save-chain, C-HANDOFF and C-ENUM controls `a00b185` (61/61; full run 37/37), round 3 next with Y1–Y8; concurrent_runs, baseline_ambiguous and cross-run trade links deferred to M4. Wed 11 Nov night: 2 monitor cycles PASS; CVI and XERS dropped on drift, NWE queued (4/10). **Round 3 (Thu 12 Nov): M3 APPROVED at `a00b185`**, Y1–Y8 accepted (Y2 §7 wording corrected; Y7 order rule kept; Y8 deferrals to M4). No blocking finding. Milestone only: no merge, deploy or activation. **Target done.** Thu 12 Nov night: 2 cycles PASS; TBBB peak moved on a pre-open IBKR print (known issue 13); MANE, MBGL queued (6/10); stall 1064 ms. **Checkpoint Fri 13 Nov:** target done (M3 accepted at `a00b185`). Monitor inspections Fri 6 – Thu 12 Nov nights, 10 cycles, all PASS (Fri 13's inspected next week); parity all MATCH. No fills or closes since 4 Nov: clean sample 13, W 3/13, −$94.47; 5/5 slots. Queue: CVI and XERS dropped on drift (11 Nov). Known issue 13 moved two peaks (TMO 10 Nov, TBBB 12 Nov). Next: M4, week of 16 Nov Fri 6 Nov: first queue overflow (DT, CVI evicted); CVI's at-close vol 40% short (known issue 11). Mon 9 Nov: SGRY +13.7%, trail above entry | moves a week if an M2 round runs over |
| Nov 16 – Nov 20 | **Step 3 M4**: `tools/inspect_admission_cycles.py` (state-diff reconciliation, episodes, per-file check, trade links, A2), mutation test, final bundle. Done when the review accepts M4 | Mon 16 Nov: Fri 13 Nov monitor cycles inspected, 2 PASS; parity all MATCH. 13:31 Fri scan screened only 55 (first non-103 since 24 Oct; 21:00 back to 103; cause not checked). LFTO, WWW queued (8/10). TBBB peak $69.96 (9.7%), SGRY $26.85 (15.3%). **M4 built:** `dd5f2f0` (tool + controls 73/73: 44 controls on real chains, 27 tool mutants, 2 stubs; full run 39/39, pack 12/12). Bundle `review_bundle_admission_m4_v1` (Z1–Z9). **Round 1: changes required**: Z1–Z7, Z9 accepted, no defect; Z8 blocker (five dedicated controls). Round 2 controls z01–z05 on real chains D–G + 5 mutants: `d8c9633`, suite 83/83, full run 39/39, pack 12/12. **Round 2: M4 APPROVED at `d8c9633`** (Z8 closed, Z10 accepted; milestone only, no merge, deploy or activation). **Target done.** **Pulled forward (owner free this week): activation decision.** `ACTIVATION_admission_capture_v1.md`, A1 parity rehearsal (recorder under `ARES_PARITY=1`, 10/10), `tools/run_activation_checks.sh` (40/40), design §8 Finviz wording: `e51d24a`, `4042de9`. Bundle `review_bundle_admission_activation_v1` (A1–A6). **Activation review v1 APPROVED** (Q-A1, Q-A4, Q-A5, Q-A6 accepted). **Activated Mon 16 Nov**: squash `4ff6bfe` (one parent, 38 files, no `logs/`, inverse pre-tested), VPS fast-forwarded 07:45 UTC, md5s match, 40/40 checks on the live tree under the venv (07:46–07:52 UTC). **Inspection Tue 17 Nov**, all four cycles together (A5 deviation: owner unavailable Mon evening, so the report was not inspected before the 16:10 monitor): admission tool PASS (`4ff6bfe` → `0c35f4c` `859b5cc` `624052c` `763a662`; 12 records, 4 heartbeats, no health file), monitor tool PASS, parity 10/10 MATCH, cycle commits touch `logs/` only, older evidence append-only. 13:31 BOBS, TGTX, GRDN expired; 21:01 MANE dropped (drift −5.4%), MBGL and LFTO re-signalled (queue 4/10). SGRY peak $26.89 (15.5%) from a 13:31 pre-open IBKR print (known issue 13). **Inspection Wed 18 Nov** (`ec432f7` `894e7ca` `b3b0b85` `4557f86`): 13:31 report FAIL on lineage because my docs push `33e476e` made the VPS rebase the cycle commit, PASS when replayed onto `763a662`; 16:10 monitor PASS on both tools but ran 80 min (IBKR hang, known issue 4, third time); 17:30 monitor FAIL on both tools' time checks (overlapped the hung run); 21:00 report INCONCLUSIVE, rule 8 (LFTO dropped on drift and re-queued in the same run). No health line, no tracebacks. **Owner's decision: no rollback, no change**; logged as a deviation from activation §6. NWE expired; BILL queued, LFTO re-queued (4/10). **Inspection Thu 19 Nov** (`4f8c084` `46c2aab` `4bb650c` `54aca74`): admission tool PASS (11 records), monitor tool PASS, parity 10/10 MATCH, no health line. MBGL expired; MDLN queued (4/10); SGRY peak $26.98 (15.9%), trail $24.28. Thu–Fri dashboards and the checkpoint missed (owner busy); **inspected Mon 23 Nov** (`4d66b26` … `27617e1`, 8 cycles): admission tool PASS, monitor tool PASS (4 cycles), parity 20/20 MATCH, no health line. WWW expired; LFTO, BILL dropped on drift; BIP queued (2/10). **Checkpoint held Mon 23 Nov:** target done; activation pulled forward and done; step 3 done | checkpoint 3 days late (owner busy Fri); activation pulled forward with the owner's go-ahead |
| Nov 23 – Nov 27 | **Step 3b group A** (environment and investigation, no Ares code): A1 tzdata tracebacks, A2 the 13 Nov "55 screened", A3 wedged-gateway detection proposal (known issue 3), A4 SSH key-only proposal (known issue 5). Done when one findings-and-proposals bundle has been reviewed; A4 applied by the owner only after approval, if time. Thu 26 Nov NYSE closed, Fri 27 Nov early close: inspect and record, not a target | Mon 23 Nov: 8 cycles (19–20 Nov) inspected, all PASS. Group A findings `docs/FINDINGS_step3b_group_a.md`, bundle `review_bundle_step3b_group_a_v1`. **Review round 1: Q-G1 tzdata ACCEPT** (resolved 16 Sep; venv `tzdata` recorded as required in the README), **Q-G2 ACCEPT** (winter pre-open scan, known issue 11), **Q-G3 ACCEPT** (issue 3 not observed; issue 4 first in group B; probe log-only first), **Q-G4 CHANGES REQUIRED / HOLD**: design approved, execution held until an independent recovery path is located and tested. Owner tested the Recovery Console; new A5 (OOM = 22 Oct Hermes event) and A6 (no unknown login in four weeks); A4.1 corrected (2.4 days, not 7). **Review round 2: all ACCEPT. Target met Mon 23 Nov: group A APPROVED / COMPLETE.** A4 approved for owner execution, **applied the same day 08:05–08:22 UTC** (key-only, password refused, rollback rehearsed): issue 5 closed. Mon 23 Nov: 4 cycles inspected, all PASS; BSP queued (3/10). Tue 24 – Thu 26 Nov (Thanksgiving): 12 cycles, monitor tool all PASS, admission tool PASS except 2 INCONCLUSIVE (BSP drop and re-queue in one run, rule 8, as LFTO 17 Nov); queue BSP, ANF, SNY. Fri 27 Nov checkpoint: target met (Mon 23 Nov) | |
| Nov 30 – Dec 4 | **Step 3b group B, design for known issue 4** (monitor overlap lock, explicit timeouts on IBKR calls, separate client ids, gateway probe log-only first). Design only, no code. Done when the design is reviewed. Also: `auth.log` failed-password lines after key-only; journal retention days | Mon 30 Nov: 4 cycles (Fri 27 Nov, early close) inspected, all PASS; SGRY new peak $27.16, trail $24.44; queue BSP, ANF, SNY. Design `docs/DESIGN_step3b_group_b_issue4.md` with VPS evidence E1 (ib_insync 0.9.86, `RequestTimeout` 0, so the hangs were `qualifyContracts`) and E2 (only three `Error 326` in `cron.log`). **Review round 1: CHANGES REQUIRED** (Q-B4: a report that cannot get the lock must skip and alert, not run unlocked; all else accepted). **Round 2 (v2): APPROVED.** Stage 1 = timeouts + breaker + lock; stage 2 = client ids + log-only probe, at least one inspected week later. **Target met Mon 30 Nov.** Side checks: 0 failed password lines since 23 Nov 08:20 UTC; journal about 8 days (was 2.4). A4 follow-ups: 24.239.153.156 key logins = owner (company network); `authorized_keys` keeps the DigitalOcean console ECDSA key beside the owner's ed25519, no change. Fri 4 Dec checkpoint not held (owner on holiday) | checkpoint missed (holiday) |
| Dec 7 – Dec 11 | none set (owner on holiday) | No work. Cycles ran unattended; all 40 cycles 30 Nov – 11 Dec **inspected Mon 14 Dec**: monitor tool 10/10 PASS, admission tool PASS except 1 INCONCLUSIVE (2 Dec 21:01, LFTO and MWH dropped on drift and re-queued in one run, rule 8); parity 99/99 MATCH, no health line, `logs/` only. **AMP closed** at the 10 Dec 21:02 report, trailing stop, $475.17, −3.44%, −$7.07 after costs (recorded `exit_date` 2026-12-09 from the cached bar, known issue 8); clean sample 14, W 3/14. LIND (signal 30 Nov, expired, re-signalled 7 Dec) promoted 10 Dec, filled 11 Dec at $40.45; 5/5 slots (TMO, SGRY, BRZE, TBBB, LIND). Queue ARXS, NDAQ (2/10) | holiday |
| Dec 14 – Dec 18 | **Step 3b group B, issue 4 stage 1 implementation**: B4.1 request timeouts (20 s), B4.2 two-failure breaker, B4.4 shared run lock (monitor skips, report waits ≤900 s then skips + alert, never unlocked) and holder file; offline tests per the design. Branch `ops/issue4-stage1` only: no merge, no VPS, no stage 2. Done when the implementation review bundle has been reviewed. Owner no longer pastes dashboards; inspection reads the cycle commits. Deployment not before January (24 Dec early close, 25 Dec closed) | Mon 14 Dec: stage 1 built on `ops/issue4-stage1` (`ef257a7`): data_feed controls 16/16, launcher lock controls 12/12 (real `flock`, dry-run launchers), full run 40/40. VPS evidence E3 (`reqHistoricalData` timeout returns `[]`; `_run` uses `RequestTimeout`; `/usr/bin/flock`). **Round 1: CHANGES REQUIRED**: B4.1 timeout recovery (session not reliably abandoned when `isConnected()` false or `disconnect()` fails); B4.1 config, B4.2, B4.4, Q-I1, Q-I2, Q-I3 (a) accepted. VPS evidence E4 (0.9.86 `IB.isConnected` = `_apiReady`; `IB.disconnect` returns early unless `connState` CONNECTED). Fix `1bdd65e` (`_ib_abandon()`; controls 25/25 with c08–c08c, v1 fails exactly those four). **Round 2: APPROVED at `1bdd65e`** (Q-I4 conditional socket close accepted). Clean-checkout full run at `1bdd65e`: 40/40, 0 uncommitted (reviewer's qualification; `docs/EVIDENCE_issue4_stage1_checks_1bdd65e.txt`). Implementation acceptance only: no merge, VPS or stage 2. **Target met Mon 14 Dec** | target met (Mon 14 Dec) |
| Dec 21 – Dec 25 | none set (holiday week: 24 Dec early close 18:00 UTC, 25 Dec closed) | Tue 22 Dec: checkpoint for 14–18 Dec held (target met). All 24 cycles 14–21 Dec inspected: admission tool and monitor tool PASS; parity 49 MATCH + 11 LIND dual-precision peak (known class, stops and exits identical). No fills or closes | |
| Dec 28 – Jan 1 | none set (1 Jan closed) | | |
| Jan 4 – Jan 8 | **Step 3b group B, issue 4 stage 1 deployment review** (merge `ops/issue4-stage1`, VPS pull, pre/post checks, rollback, first-cycle inspection). Target to be confirmed at that checkpoint | | |
| after activation | first-cycle inspections (report the same evening, all four cycles the next morning), then routine inspections and evidence collection → step 4 | | no date until there is enough evidence to judge |

## What runs (cron, weekdays only)

| UTC | MYT | Job | What it does |
|---|---|---|---|
| 13:00, 16:00, 17:25 | 21:00, 00:00, 01:25 | `restart_gateway.sh` | starts IB Gateway **only if no gateway process exists** |
| 13:30, 21:00 | 21:30, 05:00 | `run_ares.sh` → `daily_report.py`, `build_dashboard.py` | scan, fill pending, check exits, dashboard to Telegram, commit `logs/` |
| 16:10, 17:30 | 00:10, 01:30 | `run_monitor.sh` → `monitor_trades.py` | live-price exit check, Telegram, commit `logs/` |

**Winter time (D-005).** From Mon 2 Nov the NYSE session is 14:30–21:00 UTC, and
the UTC (and MYT) times above are kept. The 13:30 report runs before the open,
so fills move to the 21:00 report, and its scan sees the previous day's final
bar instead of a one-minute one (known issue 11). The 21:00 report runs at the
close. Checked 6 Nov: its scan sees final price and RSI, but `vol_ratio`
short by 2–22% (known issue 11). The 13:30 report's IBKR prices are
extended-hours trades (known issue 13).

Production state is in `logs/` (`virtual_trades.json` is authoritative), and is
backed up to GitHub by the bot's own commits.

## Code

- **Trading:** `daily_report.py`, `monitor_trades.py`, `build_dashboard.py`,
  `engine/{data_feed,indicators,signals,screener,sample,tracker}.py`, the four
  launchers, and `config/`.
- **Parity check (Phase 4), kept and frozen:**
  `engine/{parity_*,tracker_compat,exit_policy}.py`.
  - Report path only. Observes and never writes trading state; output goes to
    `logs/tracker_parity_v1.jsonl`.
  - Off-switch: comment out `export ARES_PARITY=1` in `run_ares.sh`.
- **Monitor-path recorder (active since `5fd13e9`):** `engine/monitor_observer.py`
  plus 46 registered observation lines in `monitor_trades.py`.
  - Observes only, and writes `logs/monitor_{observation,heartbeat,health}_v1.jsonl`.
  - Each cycle is checked with `tools/inspect_monitor_cycles.py`.
  - Rollback and procedure: `ACTIVATION_monitor_recorder_v1.md` §3.5.
- **Admission-path recorder (step 3), ACTIVE since `4ff6bfe` (2026-11-16):**
  `engine/admission_observer.py` plus registered capture lines in
  `engine/tracker.py`, `daily_report.py` and `monitor_trades.py`. Writes
  `logs/admission_v1.jsonl`, `logs/admission_heartbeat_v1.jsonl` and, only on
  observation failure, `logs/admission_health_v1.jsonl`, from every report and
  monitor cycle.
  - Inspect: `python3 tools/inspect_admission_cycles.py --verbose <R> <C1> …`
    (exit 0 PASS, 1 FAIL → roll back, 2 INCONCLUSIVE → hold, find the cause).
  - All checks: `bash tools/run_activation_checks.sh <repo>` (40 commands).
  - Rollback and procedure: `ACTIVATION_admission_capture_v1.md` §3.5, §6.
- **Tests:** `tests/`, `tools/`. Only needed if trading or parity code changes.
  Run `for t in tests/test_*.py; do python3 "$t" || echo "FAIL $t"; done`; all
  must exit 0 (they did on 2026-10-12).

## How deployment actually works

Merging to `main` does **not** reliably reach the VPS. Each launcher runs Python
**first** and git **afterwards**, and it pulls only if its push fails. To deploy,
outside the cron times above:

```sh
cd /root/ares/Ares && git pull --ff-only && git log -1 --oneline
```

The same applies to docs-only pushes from the laptop: after any push to
`main`, run `cd /root/ares/Ares && git pull -q --ff-only` on the VPS before the
next cycle. Otherwise the cycle's push is rejected, the launcher rebases the
cycle commit onto the docs commit, and the admission tool's lineage check fails
(18 Nov, logbook 2026-11-17 → 18).

## Known issues with live consequence (unrepaired)

1. **The bot cannot detect a delisting.** WBD was cash-acquired by SKYD and
   delisted on 2026-10-06. The bot kept holding it with no price for a week,
   until it was closed by hand on 2026-10-12 (commit `22142a4`; see the
   logbook). A future acquisition will look the same: "No live price", a
   1-row cache file and a parity failure, while the position blocks a slot.
2. **The monitor's decisions were not recorded.** The monitor-path recorder
   (activated `5fd13e9`, 2026-10-13) records them from the 16:10 UTC cycle on
   Oct 13. **Confirmed 2026-10-15**: 4 cycles inspected, PASS, including MANE's close. Known
   producer limitation: it can write non-finite values marked complete; the
   inspection (`tools/inspect_monitor_cycles.py`) rejects them.
3. **The gateway restart only acts when no gateway process exists at all.** A
   running but wedged gateway is never restarted.
   - **Not observed (step 3b A3, accepted 23 Nov).** In all three hangs (1 Oct,
     23 Oct, 17 Nov) the gateway was alive and served the next run within
     seconds; each hang was issue 4. Kept open. Any health probe is a group B
     change: reviewed design first, log-only before it may restart anything.
     `docs/FINDINGS_step3b_group_a.md` §A3.
4. **All Ares processes use IB `clientId=10`, and only `connect` has a
   timeout.** A stalled monitor can block the report (Oct 1).
   - **Recurred Fri 23 Oct.** The 16:10 UTC monitor hung for 80 min, still
     holding `clientId=10`.
   - The gateway rejected the 17:30 run's first connect ("clientId 10
     already in use?"), so TMO got no live price.
   - No decision was affected, and the dashboard gave no warning.
   - Where the run hung is unknown. See the logbook, 23 → 27 Oct.
   - **Recurred Tue 17 Nov (third time).** The 16:10 UTC monitor ran
     16:10:05 → 17:30:15. All five observations are stamped 17:30:15, so it
     blocked inside `get_live_price` on its first symbol (TMO), before any
     evaluation: `qualifyContracts` and `reqHistoricalData` are called
     without a timeout. The 17:30 run overlapped it; its first connect timed
     out, so TMO got no price that cycle.
   - `run_monitor.sh` has no lock, and both runs `tee` to
     `/tmp/ares_monitor.txt`, so the two Telegram posts can mix (they did not
     on 17 Nov). No decision was affected. Logbook 2026-11-17 → 18.
   - **Step 3b A3 ruling (23 Nov):** this is the observed failure mechanism
     (shared `clientId=10`, no request timeouts); investigate it first in
     group B.
   - **Group B:** design v2 approved 30 Nov (`docs/DESIGN_step3b_group_b_issue4.md`).
     Stage 1 (20 s request timeouts, two-failure breaker, shared run lock)
     implementation approved 14 Dec at `1bdd65e` on `ops/issue4-stage1`;
     not deployed, so the live VPS still has the hang. Stage 2 (client ids,
     log-only probe) at least one inspected week after stage 1 deployment.
5. **SSH password login is enabled on the VPS**, and outsiders are trying
   passwords. Since 2026-10-22, a DigitalOcean cloud firewall allows inbound
   TCP 22 only (port 4002 verified dropped from outside). SSH itself is
   unchanged.
   - **Step 3b A4 (23 Nov):** `PasswordAuthentication yes` comes from
     `50-cloud-init.conf`; root has no SSH key; 13251 failed password
     attempts in the 2.4 days the journal holds (from 20 Nov 21:39 UTC), 1
     successful login (the owner).
   - **Review:** the key-only design is approved (`10-` drop-in,
     `PermitRootLogin prohibit-password`, the step order). Round 1 held it
     until an independent recovery path was tested (the Web Console logs in
     over SSH, so it is not one). **Round 2 (23 Nov): APPROVED** after the
     owner tested the DigitalOcean Recovery Console (local root login).
     **Applied by the owner Mon 23 Nov, about 08:05–08:22 UTC**: key-only
     (`10-ares-keyonly.conf`), key login and password refusal verified,
     rollback rehearsed. **Issue 5 closed.** Follow-ups: failed-password
     lines stop, DigitalOcean temp key leaves `authorized_keys`, journal
     retention re-measured about 30 Nov. Findings §"A4 applied".
     **30 Nov:** 0 failed password lines since 23 Nov 08:20 UTC; journal
     now holds about 8 days (was 2.4). Temp-key check still open.
   - Four weeks of `auth.log` (A6, accepted): about 261,500 failed password
     attempts, no unidentified successful login. A5 (accepted): the console's
     "Out of memory" lines are the 22 Oct Hermes MT5 lock-up.
6. **The Finviz screener returns nothing (since Mon 19 Oct 13:32 UTC).**
   - Finviz moved and redesigned its screener page: `/screener/stocks`, no
     HTML tables.
   - `finvizfinance` 1.5.0, the newest version, silently returns `None`.
   - Every report screens only SPY/QQQ/IWM ("3 screened"), so no new signals
     come in. The fixed-watchlist fallback never fires, and the dashboard
     gives no warning.
   - Decision 2026-10-20: **wait, no change** (FROZEN). Revisit at the weekly
     checkpoint. Details are in the logbook.
   - Checkpoint 2026-10-23: still broken after 5 weekdays (10 reports, 0
     signals). Since SKYD closed, 1 slot is idle and the queue is empty. Step
     3 needs admissions to observe.
   - **Decision:** hold, and check whether the 23 Oct 21:32 MYT dashboard
     still says 3 screened. If it does, Finviz becomes next week's first
     target: identify the cause, then a reviewed fix in a joint session with
     the reviewer.
   - 23 and 26 Oct: still 3 screened (6 weekdays, 12 reports). **This is
     week 26–30 Oct's first target.**
   - **27 Oct: fixed (D-004).** `engine/screener.py` now reads the new
     page's JSON block, using the same screens and filter codes as before.
     Tests 26/26; a live laptop run gave 329 unique candidates.
   - The user decided to skip the reviewer round, because this restores
     behaviour rather than adding it.
   - Deploy: VPS `git pull`. Then confirm at the first report that it
     screens far more than 3 and that `cron.log` has no `Screen [...] error`
     line.
   - **Verified: resolved.** Every report since 27 Oct 13:32 UTC has screened
     103. Signals resumed on 27 Oct 21:01 (RRC, SGRY) and 28 Oct 21:01
     (ICLR, KNSA, BRZE). Still open: a total screener failure shows only as
     "3 screened".
7. **Intra-session admissions fill at that session's open, which came before
   the decision** (found 2026-10-20, corrected r2, r3 and r4). 11 fills (9
   `clean_v3`) are bounded: each holds if its admitting run started at its
   cron slot. None can be established from history: even a matching cron
   launch does not show which process made the commit. They are booked at a price that wasn't available when the
   pending was created (−0.79% to +3.49% against the decision price).
   - Recorded, not fixed (FROZEN). Audit:
     `archive/AUDIT_2026-10-20_admission_routes.md`.
   - Step 3 will record the decision time and price, plus the fill bar, so
     the gap is measured on every trade.
   - From 2 Nov (D-005), the 13:30 report runs before the open, so its
     admissions are no longer exposed. Monitor promotions still are.
   - **New instance, 29 Oct: BRZE.** The 16:10 UTC monitor promoted it
     (live $45.75); the 21:00 report filled it at the 29 Oct open, $45.80
     (+0.11%). The monitor's own record times the decision, so this one is
     established, not bounded. Now 12 fills (10 `clean_v3`).
   - **New instance, 4 Nov: TBBB.** The 17:30 UTC monitor promoted it (live
     $64.51) in the cycle that closed RRC; the 21:01 report filled it at the
     4 Nov open, $63.80 (open $63.74 + slippage; −1.10%). Established. Now 13
     fills (11 `clean_v3`).
8. **The OHLCV cache accepts a history that goes backwards** (found
   2026-10-23).
   - `download_stock` (`engine/data_feed.py:72-80`) saves whatever yfinance
     returns. On 22 Oct 13:30 UTC, Yahoo returned AMP without its 21 Oct
     row, which replaced a cache that had it.
   - Both 22 Oct reports used the 20 Oct bar for AMP's daily exit check. AMP
     was far from its SL and TP, so there was probably no effect.
   - Recorded, not fixed (FROZEN). Self-check answered: yes, the 23 Oct
     re-download restored 21 and 22 Oct.
   - A milder variant on 26 Oct: Yahoo had no 26 Oct row for AMP at 13:30.
     The 21:00 report does not refresh a 7.5 h-old cache, so both 26 Oct
     reports used the 23 Oct bar.
9. **Exits are booked at the stop or TP level, not at the observed price.**
   - ITUB on 26 Oct: IBKR showed $7.28 after a gap of about −22% overnight
     (Yahoo $7.50, 8.4 M shares). The stop was $9.32, and the exit was
     booked at $9.31.
   - Booked −8.0% (−$13.92). At the observed price it would be about −26%
     to −28% (−$41 to −$44).
   - So the clean sample's −$96.38 is about $27–30 too good: roughly −$123
     to −$126.
   - The same defect books TP exits below a higher live price (SKYD, 23 Oct).
   - **INSM, 29 Oct.** The 13:30 report scaled out half at $113.89 after a
     gap. The monitor has no scale-out branch, so at 16:10 it closed the
     other half because live $113.26 ≥ TP $108.11, booked at $108.00. The
     half meant to ride was sold 2 h 40 min later at the level. At the live
     price it would book about $3.91 more.
   - Net with ITUB and INSM: the clean sample's −$80.13 (12 closed) is about
     −$103 to −$106 at observed prices.
   - **RRC, 4 Nov.** The 17:30 monitor saw $51.44, below the $51.95 stop, and
     booked $51.90 (−$14.34 after costs). At the observed price about $1.34
     more. Clean sample −$94.47 (13 closed) is about −$119 to −$122 at
     observed prices.
   - Recorded, not fixed (FROZEN). It bears on step 4, which exit policy is
     authoritative. The monitor recorder captures `observed_live` against
     `booked_exit_price`. The report path's parity record has the IBKR price.
10. **Queue validation checks price drift only** (found 2026-10-29, in the step
    3 work; the implementation review v2 bundle calls it K-9).
    - `_validate_queued` (`engine/tracker.py:410`, `:413` on `main`) reads `RSI` and
      `EMA_20`. `add_indicators` produces `rsi` and no EMA column.
    - So RSI is always 50 and EMA20 is always 0. The overbought check and the
      below-EMA20 check can never fire.
    - Confirmed in production: all 92 validation events in
      `logs/queue_events.jsonl` (72 kept, 12 promoted, 8 dropped) have
      `rsi: 50.0` and `ema20_ok: true`.
    - Present before M1, and unchanged by it. Recorded, not fixed (FROZEN).
      This matters for step 4, and for any reading of queue outcomes.
11. **The 13:30 report scans today's bar about one minute after the open**
    (found 2026-10-30).
    - Evidence: `vol_ratio` on 13:30 signals is BCE 0.01× (28 Sep), INSM
      0.02× (12 Oct), SKHY 0.26× (15 Oct), FFIV 0.05× and FTNT 0.4× (29 Oct).
      PCVX 1.57× (5 Oct) is the one exception. Every 21:00 signal is 0.61× to
      7.93×. Yahoo serves today's row within seconds of the open (SGRY's,
      38 s after it, on 28 Oct).
    - So price, RSI and `vol_ratio` come from a one-minute bar, and the
      volume trigger cannot count towards confluence.
    - 29 Oct: FTNT was queued at $129.80 (conf 2), then dropped at 21:00 for
      +7.2% drift, and re-queued at $139.10 (conf 3). FFIV keeps its conf 2
      entry although the 21:00 scan gave conf 3, because a queued symbol
      keeps its first entry.
    - Inferred from the ratios, not from a stored bar: the 21:00 run
      replaced the 29 Oct rows in the cache.
    - Stops from 2 Nov (D-005): the 13:30 report then runs before the open.
      It comes back at the March DST change. Recorded, not fixed (FROZEN).
    - **Confirmed stopped, 2 Nov 13:32.** The scan reproduced Friday 21:00's
      final-bar FFIV exactly (conf 3, $338.34, vol 2.75×). Queue live prices
      equalled Friday 21:01's.
    - **Also affects exits (found 3 Nov).** Held symbols outside the screened
      100 are re-downloaded only by the 13:30 report (20 h cache window,
      `tracker.py:840`), and the 21:00 report reuses that file. The RSI and
      divergence exits therefore judge the 13:30 row: in summer, normally a
      one-minute bar; in winter, the previous session's final bar (bar a
      session old at 21:00). Stops and TP use the live price. Evidence:
      parity bar dates, 30 Oct 13:31 and 2 Nov 21:01. Logbook, 30 Oct → 3 Nov.
      It also makes the entry-day skip (`tracker.py:865`, bar date ==
      `entry_date`) skip a day-1 trade whose file is on the 21:00 cycle (TBBB,
      5 Nov 13:31).
      Also the recorded `exit_date`: AMP was closed by the 10 Dec 21:02
      report on the live price, but booked with `exit_date` 2026-12-09, the
      cached row's bar date (parity `bar_date` 2026-12-09).
    - **Winter form at 21:00 (D-005 check, 6 Nov).** The 21:00 scan runs at
      16:00 ET. Against the final bars, its price is within $0.02 and RSI
      within 0.1 on all 8 winter signals, but `vol_ratio` is short on all 8
      by 2–22% (median about 12%). The summer 17:00 EDT baseline was within
      +3% on 9 of 9. A short ratio can only remove a signal: a breakout
      (`vol_ratio ≥ 1.5` gate, `signals.py:107`) with a final ratio up to
      about 1.8× can be rejected; in mean reversion it costs a confluence
      vote. Logbook, 3 → 6 Nov.
    - **CVI, 6 Nov 21:01:** vol 1.21× at the close against 1.70× final (+40%,
      the widest so far; price +$0.05), so conf 2 instead of 3. It was
      evicted from the full queue, but would have been at conf 3 too. It was
      re-queued at conf 3 by the 9 Nov pre-open scan. Logbook, 6 → 10 Nov.
    - **Winter form at 13:30: a thinner candidate list (step 3b A2, accepted
      23 Nov).** The 13:30 UTC Finviz screen runs at 08:30 ET. In November it
      returned 52–324 unique candidates (median 199) against 229–1072 (median
      512) at 21:00, and twice fell under the 100 cap: 13 Nov 52 (55
      screened), 17 Nov 99 (102 screened). All five screens returned; not a
      fault. This does not make the winter schedule strategically equivalent;
      schedule or cap changes are a V4-boundary matter. Findings §A2.
12. **The trailing stop starts only at the first new high** (found 2026-11-03).
    - At fill, `trailing_stop = stop_loss` and `peak_price = entry`
      (`tracker.py:192-193`). The 10% trail is recomputed only when the price
      exceeds the peak (`tracker.py:876`, `monitor_trades.py:207`).
    - So a wide volatility stop protects the trade until the first tick
      above entry, and peak × 0.90 protects it from then on.
    - BRZE, 2 Nov 16:10: a $0.014 new high moved the stop $35.08 → $41.23
      (−23.4% → −10.0% of entry). SGRY, 28 Oct: $18.27 → $21.02.
    - Two trades with the same path below entry, one tick apart, end up with
      stops about 13 points apart. The 23 Sep dead-band table holds only when
      SL is above entry × 0.90.
    - Code behaviour, not a regression. Recorded, not fixed (FROZEN). It bears
      on step 4, which exit policy is authoritative.
13. **In winter the 13:30 report judges held positions at extended-hours IBKR
    prices** (found 2026-11-06).
    - `get_live_price` takes the last 1-minute `TRADES` bar with
      `useRTH=False` and drops its timestamp (`data_feed.py:56-59`). At 08:30
      ET no regular-session bar of that day exists.
    - Evidence, against the final daily close: the 13:31 prices on 4 and 5 Nov
      differ by −1.24% to +1.93% (TMO, AMP, SGRY, BRZE, TBBB); the 21:00
      prices are within −0.23% to +0.49%. SGRY's $23.40 (4 Nov) is above
      every regular-session high from 2 to 5 Nov.
    - Peaks and trails advance on these prices (AMP 4 and 5 Nov, SGRY 4 Nov:
      its trail $21.06 rests on that print). A stop or TP can fire on one;
      none has yet.
    - Summer had the same at 21:00 (17:00 EDT, logbook 12 Oct finding F).
      Recorded, not fixed (FROZEN). It bears on step 4.

## Open questions (not being worked on)

- the five monitor exits that cannot be recovered
- which exit policy is authoritative
- `MIN_CLOSED_SAMPLE`
- why `get_live_price` returns `None` (four possible causes)
- the monitor's missing per-trade exception guard
- the monitor's exit-date basis
- the pending-path drift guard
- PCVX fill realism (permanently unanswerable)
- the Hermes record says "halted", but Hermes is live
