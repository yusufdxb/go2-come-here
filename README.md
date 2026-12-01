# come-here

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![ROS 2](https://img.shields.io/badge/ROS%202-Humble-22314E.svg)](https://docs.ros.org/en/humble/)
[![Status](https://img.shields.io/badge/status-research%20prototype-orange.svg)](#validation)

A "come here" behavior for the [Unitree GO2](https://www.unitree.com/go2) quadruped: say *"come here"* and the robot turns toward your voice, walks up to you, stops about 0.8 m away and sits. Everything runs on the robot's Jetson Orin NX, with no network dependency at runtime.

<p align="center">
  <a href="https://youtu.be/Ky4fMO8ooio"><img src="docs/media/demo-thumbnail.jpg" width="480" alt="come-here demo video: a frame from the third live run, the GO2 walking toward the caller"></a>
</p>
<p align="center"><sub>Three live runs on the GO2 (click to watch). Sped-up stretches are labeled; speech plays at real speed.</sub></p>

## Headline result

**From the wake phrase to seated at the caller in about 12.8 s, fully onboard**<br><sub>One blind on-robot trial, caller position undisclosed.</sub>

## What it does

- Wakes on the spoken phrase "come here" and replies "I am coming."
- Turns toward the voice; without a confident direction estimate it does not walk.
- Finds the caller on camera, walks up, stops once they fill most of the frame height, and sits.
- If nobody is in view after the turn, asks "Where are you?" once and turns toward the next call.
- Stands back up on "good boy" and listens for the next "come here".

## Results

| Measure | Value | Basis |
|---|---|---|
| Wake phrase to seated, blind trial | about 12.8 s | 1 on-robot trial |
| Wake phrase to seated, caller at the right | about 12.5 s | 1 on-robot trial |
| "come here" detected on audio replay | 49 of 57 | Recorded audio |
| False wakes on audio replay | 0 | Recorded audio |
| Logged live trials, successes and failures | 7 | [docs/RESULTS.md](docs/RESULTS.md) |

## Quick start

```bash
source scripts/demo_env.sh
./scripts/demo_preflight.sh                                              # never moves the robot
ros2 launch come_here_bringup professor_demo.launch.py                   # dry run: robot never moves
ros2 launch come_here_bringup professor_demo.launch.py dry_run:=false    # live
ros2 run come_here_behavior estop_console                                # second terminal
```

`professor_demo.launch.py` is the supported launch file for this behavior; [docs/professor_demo.md](docs/professor_demo.md) is its operator runbook. Build and test steps are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#build-and-test).

## Architecture

- `come_here_audio`: wake phrase detection with Whisper, the microphone front end and the voice direction.
- `come_here_perception`: person detection with YOLO on the front camera.
- `come_here_behavior`: the state machine, the GO2 bridge and the motion gate.
- `come_here_bringup`: launch files and the demo configuration.
- `come_here_msgs`: message definitions.

The motion gate rejects malformed velocity commands and clamps valid ones, an e-stop latches in both the bridge and the state machine, and the bridge refuses all motion unless the robot reports its `mcf` sport mode. The state diagram and safety design are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Validation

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

## Limitations

- One caller, and nobody closer to the robot than the caller.
- Person detection carries no identity. The robot approaches the person it detects, who may not be the caller.
- The voice bearing is occasionally wrong; the relisten step and a full-circle scan recover some of these.
- The trials show execution, not robustness or performance; timings are single-trial values.
- Person detection runs on the Jetson CPU, at about 1 to 2 Hz when last measured.

## Documentation

- [docs/RESULTS.md](docs/RESULTS.md): every logged trial, notes on the trials, the wake phrase replay, the demo video and the trial log format.
- [docs/VALIDATION.md](docs/VALIDATION.md): evidence per component, and the full list of limitations.
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md): state machine, stages, safety, packages and topics, build and test, training, roadmap.
- [docs/professor_demo.md](docs/professor_demo.md): operator runbook, safety rules, lab validation ladder and recovery steps.

MIT license, see [LICENSE](LICENSE). Maintainer: Yusuf Guenena · <yusuf.a.guenena@gmail.com>
