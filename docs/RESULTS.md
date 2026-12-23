# Results

Live end-to-end trials on the physical GO2, running onboard the Jetson Orin NX. The full sequence is wake phrase, caller direction, turn, visual person acquisition, approach, stop, sit. Each entry below is one trial, successes and failures alike. Only the trials listed here are claimed as live end-to-end results; the trial logs from 2026-09-14 and 2026-09-15 also hold dry runs, staged tests and attempts that did not complete.

These runs show that the complete behavior executes on hardware. They show execution, not robustness or performance; timings are single-trial values.

## Logged trials

These are the trials with saved logs, not every run.

1. **2026-09-14, trial `19700105T111547-001`** (robot clock unset). Caller at the robot's left, about 90 deg. Bearing +34 deg, turn, one search turn, align, walk, bounding-box stop, sit. Result: success.
2. **2026-09-15, trial `20260915T224403-001`.** Caller at the robot's right. Bearing read +141 deg, nobody acquired. Result: failed (`acquire_timeout`).
3. **2026-09-15, trial `20260915T225451-001`.** Caller at the robot's right. Bearing -100 deg, turn, walk, bounding-box stop, sit. Result: success.
4. **2026-09-15, trial `20260915T230644-001`.** Blind trial (caller position undisclosed). Bearing -59 deg, turn, align, walk, bounding-box stop, sit; `DONE: sitting` about 12.8 s after wake-phrase detection. Result: success.
5. **2026-09-18, trial `20260918T204123-001`.** Caller at the robot's left. Bearing read +2 deg (straight ahead), so no turn; nobody in the camera view and, on that build, no search turn for a straight-ahead bearing; the robot did not move. Result: failed (`acquire_timeout`).
6. **2026-09-18, trial `20260918T204123-002`.** Caller at the robot's right. Bearing -74 deg, turned -71 deg, one 23 deg align turn, walk, bounding-box stop (0.83 of frame height), sit; `DONE: sitting` about 12.5 s after wake-phrase detection. Result: success.
7. **2026-09-23, trial ID not captured.** Caller position not recorded. First call read +0.09 rad (ahead), no turn, nobody in view; the robot asked "Where are you?", heard a second "come here" at +0.19 rad, acquired the caller, walked and stopped on the bounding box, entering the sit state about 13.0 s after the first wake-phrase detection. Result: approach completed; the sit-complete log line and trial ID were not captured.

## Notes on the trials

**Boot service.** On 2026-09-18 the systemd service started the live stack by itself after a cold boot of the Jetson: its first attempt exited `NOT READY` because the robot network interface was not up yet, systemd retried, and the retry launched live with the robot standing. Both 2026-09-18 trials and the 2026-09-23 trial ran on a stack started this way.

**Relisten.** The 2026-09-23 trial is the one live run of the relisten step, which is on `main` since `f7192c9` (the behavior node reported `git=f7192c9a95`). It was added after the 2026-09-18 straight-ahead failure: when nobody is in view after the voice turn, the robot asks "Where are you?" once and turns toward the next "come here" before any search sweep.

**Source state.** For the 2026-09-14, 2026-09-15 and 2026-09-18 trials the robot checkout was recorded as `047825b` with uncommitted changes, which were committed afterwards on this line; Git history does not fully reconstruct the exact executed source state.

**Operator note.** In the 2026-09-15, 2026-09-18 and 2026-09-23 trials a bump of the remote's stick while the robot was handled latched the e-stop, as designed; each time it was released from `estop_console` before the next trial.

## Wake phrase replay

On replay of recorded audio, the far-field front end and whole-token matcher detected 49 of 57 recorded "come here" with 0 false wakes.

## Demo video

The [demo video](https://youtu.be/Ky4fMO8ooio) shows three live runs on the GO2, each played start to finish. Waiting and some walking stretches are sped up 2x and labeled; every spoken line plays at real speed.

## Trial log format

Each trial appends a JSON line to `~/come_here_trials/trials.jsonl` (git commit, wake source and latency, acquisition latency, ALIGN/WALK counts, lost events, stop reason, final bounding box, e-stop, success). `ros2 run come_here_behavior trial_report` prints a PASS/FAIL table and records operator verdicts.

## Summary table

**From the wake phrase to seated at the caller in about 12.8 s, fully onboard**

One blind on-robot trial, caller position undisclosed.

| Measure | Value | Basis |
|---|---|---|
| Wake phrase to seated, blind trial | about 12.8 s | 1 on-robot trial |
| Wake phrase to seated, caller at the right | about 12.5 s | 1 on-robot trial |
| "come here" detected on audio replay | 49 of 57 | Recorded audio |
| False wakes on audio replay | 0 | Recorded audio |
| Logged live trials, successes and failures | 7 | [docs/RESULTS.md](RESULTS.md) |
