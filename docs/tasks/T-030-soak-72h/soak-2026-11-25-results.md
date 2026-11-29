# T-030 72 h soak results (22–25 Nov 2026)

The soak ran on production `833650c` with both configured satellites. All times are CET
(Europe/Warsaw); piotr and the hub log use UTC. Nothing was recorded, no API client was
connected, the volume was never changed, and production was frozen for the whole window.
The monitors were `tools/soak_monitor.sh` (`log` and `sample`) and the summary was
`tools/soak_summary.py`, both at `4aee1e6`. The raw files stay on piotr in
`~/probe/t030-20261122/`, outside git. Numbers marked *(log method)* come from the
`hub.log` method under **Method**, not from `soak_summary.py`.

## Result: FAIL as written (criteria 3 and 4); no hub fault

The hub never crashed: no ERROR or CRITICAL lines, no watchdog, RestartCount 0. The fail
comes from repeated audio-liveness trips (finding F1 below), which also drive the reconnect
count over its limit.

Maciej said on 29 Nov (via the manager) that about 1.5 reconnects per day per Wi-Fi device
is acceptable. Without F1, the background rate is 1.13 per 24 h on voice-pe-02, within that,
and 1.51 on voice-pe-03, at about his tolerance. Criterion 3 still fails as measured, and
the excess comes from F1, so F1 is the priority follow-up, not Wi-Fi tuning. Criteria 5 and 6 are N/A because no TV or real-wake notes reached the
developer.

| | Time (CET) |
|---|---|
| Start | 22 Nov 20:45:45 (19:45:45Z) |
| Resumed after the outage | 24 Nov 07:11:24 (06:11:24Z), continuing this run with the gap accepted (Maciej, 24 Nov 07:11) |
| End | 25 Nov 20:45:45: both monitor panes of the resumed tmux session ended (below), and tmux `t030` is gone |

**What stopped the monitors.** Two sets of monitors ran.
- **First set (22 Nov):** started under `timeout 73h` at 20:45:45. The host power-off at
  23:53 ended them.
- **Second set (resumed in the same probe dir):** both tmux panes started on 24 Nov at
  07:11:24 and ended together on 25 Nov at 20:45:45, after 1 d 13 h 34 min 21 s. The
  evidence is piotr's user journal, which logs the start and end of both
  `tmux-spawn-…scope` units.
- **Last data:** the last `health.jsonl` sample is 20:45:26 and the last `res.csv` sample
  20:44:51. The tmux server then exited, and the user session closed at 20:45:55.
- **What we can't confirm:** the end matches a `timeout` set at resume to the original
  end, as the developer's 24 Nov status said ("ends Wed 25 Nov 20:45:45 CET, and the
  monitors stop themselves then"). The resume command line itself is not in any log we
  can read. It was not a `timeout 73h` from either start, which would have ended at
  21:45:45 on 25 Nov or on 27 Nov.

## Gaps

The host was powered off from 22 Nov 23:53:39 to about 08:23 on 23 Nov (about 8.5 h), with
an orderly shutdown from the power button; the hub logged `stopped by signal`. A second
orderly stop came on 23 Nov at 22:09:00 (the hub logged `stopped by signal`; the host boot
time is 22:09:36, kernel 7.0.0-44). We do not know the cause of either beyond these
lines.

- **No samples** from 22 Nov 23:53:28 (the last pre-outage `/healthz` sample) to 24 Nov
  07:11:24. The monitors did not survive the power-off.
- **Hub log still complete.** `docker logs` keeps a container's log across host reboots
  (it is the same container), so `hub.log`, taken at resume with `--since START`, has the
  hub's lines for the whole window except while the hub was down. That includes the
  23 Nov 08:23–22:09 instance, which was thought lost. `hub-boot1.log` (the pre-outage
  copy) is contained line for line in `hub.log`, so the summary ran on `hub.log` alone
  (`hub-all.log` is a copy of it, to avoid counting 20 lines twice).
- **Continue, not restart.** Maciej chose on 24 Nov at 07:11 to continue this run and
  accept the gap, rather than start a fresh 72 h clock. A fresh run started on an
  earlier relay was stopped after about 40 s; its directory has been deleted.

Coverage:
- Hub log: the hub was up for 63.46 of the 72 h. It was down from 22 Nov 23:53:39 to
  23 Nov 08:23:29 (8 h 29 min 50 s) and from 23 Nov 22:09:00 to 22:11:33 (2 min 33 s).
- `/healthz` and resource samples: about 40.7 h (22 Nov 20:45–23:53 and 24 Nov
  07:11–25 Nov 20:45).

## Production (read-only check, 25 Nov 20:52)

- **Checkout:** `~/src/piotr_voice_hub` at `833650c`, clean. Image
  `piotr-voice-hub:latest` = `26df0492eca9`.
- **Containers:** hub, Piper and speaker recognition are all `healthy` with RestartCount
  0. StartedAt is `2026-11-23T21:11:25Z` (22:11:25 CET) for all three, from the second
  boot, unchanged since the resume check on 24 Nov 07:10. The two StartedAt changes in
  the window are the host reboots, not container restarts.
- **`/healthz`:** voice-pe-02 and voice-pe-03 both connected and idle.
- **Firmware:** both satellites show `esphome_version=2026.4.0` on every connect.
- **VRAM:** 4473 / 16311 MiB in total; hub plus Piper 4450 MiB.
- **Disk:** `/` 66 % (619 GB free). The probe dir is 2.2 MB.

## Summary numbers (`summary.json`)

Hub log: 2776 lines, from 22 Nov 21:01:56 (the first line after START) to 25 Nov 20:44:47.
It contains 2 `hub running` lines, at 23 Nov 08:23:29 and 22:11:33 (the two boots), 0
ERROR/CRITICAL lines and 6 traceback lines.

| | voice-pe-02 (living room) | voice-pe-03 (study) |
|---|---|---|
| Speech segments | 993 | 1305 |
| Accepts | 0 | 1 |
| Liveness trips (`no live audio for 15 s`) | 44 | 23 |
| Connect failures | 1 | 1 |
| Reconnects (`connected to` lines after the first) | 45 | 24 |
| Stuck `processing` | 0 | 0 |
| Connected in `/healthz` samples (4802 samples, 0 bad lines) | 99.94 % | 99.92 % |
| Longest run of non-idle samples | 1 | 1 |

- **Hourly table not reproduced here.** The per-hour counts that `soak_summary.py`
  prints are in `summary.json` on piotr.
- **The one accept:** voice-pe-03, 23 Nov 14:33:53. "Ryszardzie" alone, then the request
  within 3 s. Speaker hint Maciek 0.61, accepted cue 0.12 s after the segment line, ended
  by the 30 s reply timeout (no consumer). A real wake or not is **unverified** (no
  notes); the tool counts it as a false-accept candidate with the TV state unknown.
- **The 6 traceback lines** are 3 WARNING `graceful disconnect failed; forcing it` events
  logged with `exc_info` (at 24 Nov 05:30 and 25 Nov 03:17), each with a chained
  traceback. They are handled; the hub went on and reconnected.

## Criteria

| # | Criterion | Result | Why |
|---|---|---|---|
| 1 | Hub up 72 h, no restarts, no CRITICAL or tracebacks | **FAIL as written; no hub fault** | RestartCount 0, no CRITICAL or watchdog. StartedAt changed only at the two host reboots, both clean `stopped by signal`. The 6 traceback lines are the handled forced-disconnect warnings above. |
| 2 | No stuck state | PASS, qualified | 0 stuck `processing` and no `still busy`. Wake audit *(log method)*: the log has one wake (2 candidate segments, one utterance on voice-pe-03), and it ended in exactly one accept, with processing ending 30.2 s later at the reply timeout. The 30 s sampling cannot prove the 25 s `listening` bound in general. For the one wake, the audio lengths bound it at about 10 s. |
| 3 | ≥ 99.5 % connected, re-arm ≤ 60 s, ≤ 3 reconnects / satellite / 24 h | **FAIL** | Connected 99.94 % and 99.92 % (`soak_summary.py`). Every trip re-armed within 18.83 s *(log method)*. Reconnects were 16.6 and 8.7 per 24 h. Without F1 they are 1.13 and 1.51 per 24 h (worked below), within or at about Maciej's tolerance of about 1.5 per day per Wi-Fi device (29 Nov, via the manager), so the excess comes from F1. |
| 4 | 0 liveness trips on voice-pe-03 in quiet hours; recovery ≤ 60 s | **FAIL as written** | Two night trips on voice-pe-03 (24 Nov 05:30 and 25 Nov 03:17). Each came at the same second as a voice-pe-02 trip, so a shared cause (F2) seems more likely than a quiet-room trip, though the log cannot rule one out. The F1 loops were in daytime. Recovery ≤ 18.83 s *(log method)*. |
| 5 | False accepts on voice-pe-02 with the TV on ≤ 1 / 24 h | **N/A** | No TV notes, so TV-hours are unknown. voice-pe-02 had 0 accepts in the whole window. |
| 6 | Real wakes ≥ 90 %, latency median ≤ 1.0 s, max ≤ 2.0 s | **N/A** | No real-wake notes. The one (unverified) accept had a latency of 0.12 s. |
| 7 | Hub RAM growth ≤ 10 % and not monotonic; hub + Piper VRAM 4471 ± 100 MiB | PASS for the sampled time, qualified | RAM: see the table below. VRAM: hub + Piper 4450–4546 MiB across all 481 samples. |
| 8 | Probe dir ≤ 200 MB, no hub log lost to rotation | PASS | 2.2 MB; `/` 64–66 %. The hub log is complete from START except the hub's downtime. |

Hub RAM per container instance (`docker stats`, `res.csv`, every 5 min). Hour 1 against
hour 72 can't be compared, because there were three instances and one has no samples:

| Instance (CET) | Samples | Hub RAM |
|---|---|---|
| 22 Nov 19:42 to 23:53 | 37 (20:45–23:48) | 591.7 → 591.9 MiB |
| 23 Nov 08:23 to 22:09 | none (no monitors) | — |
| 23 Nov 22:11 to the end | 444 (24 Nov 07:11 to 25 Nov 20:44) | 680.7 → 734.5 MiB (+7.9 %, max 739.4). Mean of six equal slices: 707, 724, 724, 723, 726, 728 MiB, so flat after the first slice. |

Piper (1181 MiB) and speaker recognition (446 MiB) were flat over the last instance.

### Criterion 3: reconnects worked out

Every `connected to` line is either a boot connect or follows one liveness trip. The
connect failure at 03:17 on 25 Nov was a retry inside the same event, so it adds no
connect.

| `connected to` lines | voice-pe-02 | voice-pe-03 |
|---|---|---|
| Boot connects (23 Nov 08:23 and 22:11) | 2 | 2 |
| After F1 trips (25 Nov) | 41 | 19 |
| After other trips | 3 (24 Nov 05:30, 08:04; 25 Nov 03:17) | 4 (23 Nov 18:01; 24 Nov 05:30, 15:52; 25 Nov 03:17) |
| **Total** | **46** | **25** |

- **Denominator:** 63.46 h, the hub's uptime in the window.
- **All non-boot connects:** 44 and 23, so 16.6 and 8.7 per 24 h.
- **Without F1 and the boot connects:** 3 and 4, so **1.13 and 1.51 per 24 h**. Both are
  within the plan's ≤ 3, so the FAIL comes from F1.
- **Against Maciej's tolerance** (about 1.5 reconnects per day per Wi-Fi device, 29 Nov,
  via the manager): voice-pe-02 at 1.13 is within it, and voice-pe-03 at 1.51 is at about
  it. The manager's relay expected about 0.76 and 1.13. That figure subtracts the first
  boot connect twice (see the last point), which this count does not.
- `soak_summary.py`'s "reconnects" (45 and 24) is the total minus the first line, which is
  already a boot connect. Subtracting both boot connects from that figure as well would
  count the first one twice (giving 2 and 3).

### Method (hub.log, reproducible)

The recovery times and cadence come from `hub.log` with this stdlib snippet. It pairs each
session `unavailable: …; re-arming` line with the next `closed`, `connected to` and
session `listening listen_id=` lines for the same satellite:

```python
import re, datetime as dt

pat = re.compile(r"(\S+ \S+) \w+ \S+?(session|esphome)\[(voice-pe-0\d)\]: (.*)")
ev = []
for line in open("hub.log"):
    if m := pat.match(line):
        ts, kind, sat, msg = m.groups()
        t = dt.datetime.strptime(ts, "%Y-%m-%d %H:%M:%S,%f")
        if kind == "session" and msg.startswith("unavailable:") and "re-arming" in msg:
            ev.append((t, sat, "trip"))
        elif kind == "esphome" and msg == "closed":
            ev.append((t, sat, "closed"))
        elif kind == "esphome" and msg.startswith("connected to"):
            ev.append((t, sat, "conn"))
        elif kind == "session" and msg.startswith("listening listen_id"):
            ev.append((t, sat, "listen"))
for i, (t, sat, k) in enumerate(ev):
    if k == "trip":
        nxt = {k2: t2 for t2, s2, k2 in reversed(ev[i + 1 :]) if s2 == sat}
        print(t, sat, *((nxt[k2] - t).total_seconds() for k2 in ("closed", "conn", "listen")))
```

Over all 69 trips (67 liveness, plus the 2 that ended in a connect failure), the time
from the trip to `listening` was 1.37–18.83 s, median 1.64 s. The two longest, 18.83 s
each, were the 25 Nov 03:17 event, when the first connect timed out. The 0.12 s accept
latency is from `soak_summary.py`.

## Findings

- **F1: liveness loops on a live satellite.**
  - **Not mute.** Maciej confirmed on 25 Nov (relayed by the manager) that no box was
    muted at any of these times. The cause is still open: a very quiet room below the
    RMS 16 floor (`auto_gain` 0 dBFS), frames not arriving, or something else. The hub
    logs one reason for all of these.
  - **Windows, from the first trip to the last** *(log method)*:

    | Satellite | Window (CET, 25 Nov) | Length | Trips | Bursts |
    |---|---|---|---|---|
    | voice-pe-03 | 09:38:11–09:49:14 | 11.1 min | 19 | 7 |
    | voice-pe-02 | 13:35:07–13:47:50 | 12.7 min | 26 | 10 |
    | voice-pe-02 | 16:05:21–16:19:43 | 14.4 min | 15 | 10 |

  - **Cadence inside bursts** (trips ≤ 20 s apart): 16.4–20.0 s, median 16.7 s. Trips
    times about 17 s gives about 5.3, 7.3 and 4.2 min of looping. Between bursts the
    satellite stayed armed with no trip for up to 4.5, 1.8 and 5.0 min.
  - **One cycle, measured over the 60 F1 trips:**
    - trip → `closed`: ≤ 0.05 s;
    - `closed` → `connected to`: 1.25–3.60 s, median 1.48 s (the 1 s sleep plus the
      connect);
    - `connected to` → `listening`: 0.04–0.48 s;
    - then 15 s with no live audio until the next trip.
  - **The bug, in `src/piotr_voice_hub/hub/session.py`, `SatelliteSession.run()`
    (L238–255):**
    - On `MicrophoneUnavailable` it logs, calls `_recover()`, sleeps `backoff`, then
      doubles it, capped at `BACKOFF_MAX_SECONDS` = 30 (L98).
    - The next loop iteration calls `_arm()`, and a successful arm sets
      `backoff = BACKOFF_FIRST_SECONDS` = 1 s (L248) before `_listen_until_accepted()`.
    - A trip comes 15 s after an arm that succeeded, so every retry happens after 1 s.
      That is about 3.5 reconnects a minute while the condition lasts.
    - design.md §4.1 and the §9 reliability list say the session "backs off (up to 30 s)"
      until live audio resumes.
  - No fix in this PR. F1 is the priority follow-up, ahead of any Wi-Fi tuning, because
    the reconnect rate without it is within or at about Maciej's tolerance. It needs a
    decision and its own task.
- **F2: simultaneous trips on both satellites.** On 24 Nov at 05:30:28 both streams
  stopped at the same moment and voice-pe-02 needed a forced disconnect. On 25 Nov at
  03:17:23 both stopped, then both connects timed out at 03:17:39. Both recovered within
  18.83 s. A common cause such as Wi-Fi or the network is likely; we cannot read more from
  the hub.
- **F3: `soak_summary.py` nits (carry-forward, no tool change in this PR).**
  - It treats the Piper logger's `[pl_PL-bass-high]` suffix as a satellite, so an empty
    `pl_PL-bass-high` row appears.
  - It counts each chained traceback separately, so it reports 6 for 3 events.
  - `hub-boot1.log` was not needed, because `hub.log` already holds the whole container
    log; the procedure can drop that copy.

## Manual test checklist (read-only, done 25 Nov 20:52)

- [x] tmux `t030` is gone and no `soak_monitor` process is left.
- [x] Production `833650c`, image `26df0492eca9`; hub, Piper and speaker healthy, with
      RestartCount 0 and StartedAt 23 Nov 22:11:25.
- [x] `/healthz`: both satellites connected and idle; VRAM 4473 MiB; disk 66 %.
- [x] `python3 tools/soak_summary.py ~/probe/t030-20261122/hub-all.log --health
      ~/probe/t030-20261122/health.jsonl --json ~/probe/t030-20261122/summary.json`
      (no `--notes`: no notes) gives the numbers above.
- [x] Mute ruled out for F1 (Maciej, 25 Nov, relayed by the manager).
- [ ] Manager or Maciej: decide on the F1 backoff (and the open cause), and whether to
      rerun the soak, with notes, after any change.
