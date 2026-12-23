# Validation

Evidence for each component, with the environment it was observed in. The trials referred to are listed in [RESULTS.md](RESULTS.md). The on-robot validation procedure (the lab ladder) is in [professor_demo.md](professor_demo.md).

## Evidence per component

**Wake phrase** (far-field front end, whole-token "come here" matcher). Live wakes in the logged trials (2026-09-14 to 2026-09-23); 49 of 57 recorded "come here" and 0 false wakes on replay. Environment: GO2 onboard Jetson Orin NX; replay of recorded audio.

**Turn toward the voice** (built-in DOA plus closed-loop odometry turn). Live successes with the caller at the robot's left (2026-09-14), right (2026-09-15, 2026-09-18) and in the blind trial. Failures: a right-side call read +141 deg (2026-09-15) and a left-side call read +2 deg (2026-09-18). Environment: GO2 onboard Jetson Orin NX.

**Relisten** ("Where are you?", second call). One live trial on 2026-09-23: second call heard and approached; sit completion not captured. Environment: GO2 onboard Jetson Orin NX.

**YOLO acquisition, ALIGN / WALK, bounding-box stop, sit.** Demonstrated in the logged live trials. Environment: GO2 onboard Jetson Orin NX.

**Motion gate, mcf check, e-stop, shutdown stop, dry run.** Unit and process tests; the remote-stick e-stop latched on the robot on 2026-09-15, 2026-09-18 and 2026-09-23. Environment: test suites; GO2 (remote-stick e-stop).

**Boot service.** Live boot path exercised on 2026-09-18 (cold boot, first attempt `NOT READY`, systemd retry launched live) and used again on 2026-09-23. Environment: GO2 onboard Jetson Orin NX.

**"Good boy" stand-up and return to IDLE.** Seen in two runs filmed by the caller (runs 2 and 3 of the [demo video](https://youtu.be/Ky4fMO8ooio)): the robot stands after "good boy"; no trial log or trial IDs were captured for those runs. Environment: GO2, filmed runs.

**Face detection after sitting.** Not working: no face detected from the seated camera view. Environment: GO2 (experimental component).

## Limitations

The full list. The README carries the main five.

- One caller. Nobody closer to the robot than the caller.
- Person detection carries no identity. The robot approaches the person it detects, who may not be the caller.
- The voice bearing is occasionally wrong (a held DOA register, or a side caller read as straight ahead); the relisten step and the full-circle scan recover some of these.
- The trials show execution, not robustness or performance; timings are single-trial values.
- LiDAR distance reads long while walking at close range; the bounding-box fraction carries the stop.
- The mcf forward gait drifts left about 0.1 to 0.2 m over 3 s of walking.
- YOLO runs on the Jetson CPU (about 1 to 2 Hz measured in April 2026).
- The camera publisher script that feeds `/camera/image_raw` lives on the robot's payload, not in this repository.

## Summary, formerly on the front page

| Component | Evidence | Environment |
|---|---|---|
| Wake phrase | Live wakes; 49 of 57 and 0 false wakes on replay | GO2; recorded audio |
| Turn toward the voice | Left, right and blind-trial successes; 2 wrong bearings | GO2 |
| Relisten | 1 live trial; sit completion not captured | GO2 |
| Acquire, align, walk, stop, sit | Logged live trials | GO2 |
| Motion gate, e-stop, shutdown stop, dry run | Unit and process tests; remote-stick e-stop on the robot | Tests; GO2 |
| Boot service | Live start after a cold boot, one systemd retry | GO2 |
| "Good boy" stand-up | 2 filmed runs, no trial logs | GO2, filmed |
| Face detection after sitting | Not working | GO2, experimental |

- One caller, and nobody closer to the robot than the caller.
- Person detection carries no identity. The robot approaches the person it detects, who may not be the caller.
- The voice bearing is occasionally wrong; the relisten step and a full-circle scan recover some of these.
- The trials show execution, not robustness or performance; timings are single-trial values.
- Person detection runs on the Jetson CPU, at about 1 to 2 Hz when last measured.
