# T-030 log

## 2026-11-22

- Numbered in the P2 breakdown. The live 72 h run waits for T-027 to be flashed, T-029 to
  land, and a session with Maciej. The code PR ships only the procedure and the log-summary
  tool.

- Plan: add a quiet-room check on Voice PE with auto_gain at 0 dBFS. A quiet room with no
  speech must not trip T-029 liveness (15 s, RMS < 16 → `MicrophoneUnavailable`); count any
  liveness trips in the logs.

## 2026-11-22 (plan)

- Plan rewritten for the live run: monitors (hub log follower, 30 s /healthz, 5 min
  resources), pass/abort criteria with proposed thresholds, Maciej's part, report format.
  Hub logs carry no transcript text; the optional passive WS client and transcript
  retention (options A/B) wait for the manager's decision. Branch local only, not pushed.

## 2026-11-22 (decisions, code)

- Manager decisions: option A (no API client, no transcript text stored; the passive
  client, its events file and option B are dropped), the proposed thresholds accepted,
  production frozen for the 72 h. TV hours and real wakes stay real criteria: Maciej
  (20:17) will note TV times and do 3–5 real wakes per room per day; a day without notes
  is TV unknown and real-wake N/A, not FAIL.
- Added `tools/soak_summary.py` (stdlib, offline; optional `--notes` CSV for TV-hours,
  real-wake hit rate and latency), `tools/soak_monitor.sh` (`log` and `sample` modes,
  read-only, size guard), and tests on a synthetic fixture in `tests/data/soak/`.

## 2026-11-22 (review 1)

- PR #45 review at 4d5177d: REQUEST CHANGES. B1: under `set -euo pipefail` a failed
  cgroup grep (host process or exited pid) or a transient nvidia-smi/du/df/docker/curl
  failure would end the sampler and its disk guard. Fixed: no `set -e`, each step is
  non-fatal, a missing du/df value counts as 0 and is logged (`missing`) on every
  iteration, and the guard still trips. `tests/test_soak_monitor.py` runs the real script
  with failing stubs (two iterations survive; the guard still aborts and kills only the
  tmux session) plus `bash -n` and shellcheck when installed. Test knobs SOAK_INTERVAL,
  SOAK_RES_EVERY, SOAK_ITERATIONS.
- Nit: `soak_summary.py --health health.jsonl` tolerates and counts bad lines (HTML
  body, no answer); fixture and test added.

## 2026-11-25 (soak results)

- Live soak: start 22 Nov 20:45:45 CET (Maciej 22 Nov 20:44: "Go with the soak test"),
  resumed 24 Nov 07:11:24 CET after the host outage (Maciej 24 Nov 07:11: continue this
  run, accept the gap), ended 25 Nov 20:45:45 CET through `timeout 73h`. Production
  unchanged (`833650c`, image `26df0492eca9`, RestartCount 0; StartedAt changed only at
  the two host reboots).
- Result: FAIL as written (criteria 3 and 4). Criteria 2, 7 and 8 PASS; 1 is not met as
  written but there was no hub fault; 5 and 6 are N/A (no TV or real-wake notes reached
  the developer). Main finding F1: liveness loops (15 s trip, 1 s re-arm) on voice-pe-03
  and voice-pe-02 on 25 Nov. Details in `soak-2026-11-25-results.md`; carry-forward added
  to the README.

## 2026-11-29 (PR #46 review fixes)

- The manager's review of PR #46 at `eb642cf` asked for docs fixes only; the overall FAIL
  (criteria 3 and 4) stays. Fixed in `soak-2026-11-25-results.md`, using only the existing
  probe data:
  - Mute is ruled out for F1 (Maciej, 25 Nov, via the manager); the cause stays open.
  - F1 windows (11.1, 12.7 and 14.4 min) are now reported separately from the ~16.7 s
    in-burst cadence (about 5.3, 7.3 and 4.2 min of looping). The cycle is measured: 1 s
    sleep plus connect, 1.25–3.60 s from `closed` to `connected to`. The bug is described
    against `SatelliteSession.run()` (`hub/session.py` L238–255): a successful `_arm()`
    resets the backoff to 1 s, so every trip retries after 1 s.
  - Criterion 3: the excluded connects are shown by category; without F1 the rates are
    3 and 4 reconnects over 63.46 h, 1.13 and 1.51 per 24 h. The review's 0.76 and 1.13
    subtract the first boot connect twice.
  - The recovery claims (≤ 18.83 s) now cite a reproducible `hub.log` method.
  - Criteria 2 and 7 are qualified: a wake audit, and RAM per container instance with the
    gaps.
  - The `timeout 73h` end claim is replaced by the journal evidence: both resumed panes
    ended at 25 Nov 20:45:45 CET.
  - Nits: criterion 4 wording, the missing hourly table, the unverified accept, and the
    sample gap starting at 22 Nov 23:53.
- Maciej (29 Nov, via the manager): about 1.5 reconnects per day per Wi-Fi device is
  acceptable. The background rate without F1 is 1.13 (voice-pe-02, within) and 1.51
  (voice-pe-03, at about the tolerance) per 24 h. Criterion 3 still fails as measured, and
  the excess comes from F1, so F1 is the priority follow-up, not Wi-Fi tuning. F1 is not
  started here.
- Wording correction to the 25 Nov entry's "15 s trip, 1 s re-arm": it is a 15 s trip,
  then a 1 s retry, because each successful arm resets the backoff to 1 s
  (`SatelliteSession.run()`, `hub/session.py` L248), so the 30 s cap is never reached.
