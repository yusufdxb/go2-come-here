# Come Here

Say "come here" and a Unitree GO2 robot dog turns toward your voice, finds a person with its camera, walks over and sits. Everything runs on the robot's own computer.

<a href="https://youtu.be/Ky4fMO8ooio"><img src="docs/media/demo-thumbnail.jpg" alt="Frame from the demo video: the GO2 on the lab floor, responding to the call."></a>
<sub>Three live runs on the robot. Sped-up stretches are labeled. <a href="https://youtu.be/Ky4fMO8ooio">Demo video</a></sub>

| Measured | Result |
|---|---|
| Logged live trials on the robot, from the call to sitting in front of the caller | **4 of 7** |
| Time from the call to sitting, caller's position not disclosed | 12.8 s (one trial) |
| "Come here" recognized in recorded audio | 49 of 57, no false wakes |

Every trial, with its log and outcome: [trials and logs](docs/RESULTS.md).

## What I built

- **Hearing:** a far-field front end with Whisper on the Jetson's processor, and the direction of the same utterance from a four-microphone array.
- **Turning and finding:** a closed-loop turn on odometry, then YOLO person detection near the voice's direction. If nobody is in view, the robot asks "Where are you?" and listens again.
- **Walking:** the GO2's gait does not mix walking and turning cleanly, so the state machine alternates between them and stops when the person fills 82% of the picture's height.
- **Safety:** one gate checks every velocity command, stops the robot 0.5 s after commands end and refuses to move outside the expected motion mode. The e-stop latches until a person releases it.

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/figures/flow-dark.svg"><img src="docs/figures/flow-light.svg" alt="Hear, turn, find, walk, stop and sit. All movement passes one motion gate before it reaches the robot."></picture>

The camera finds a person, it does not recognize who is calling. Five ROS 2 packages: audio, perception, behavior, launch files and messages.

## Run it

Without a robot, on ROS 2 Humble:

```bash
git clone https://github.com/yusufdxb/go2-come-here.git && cd go2-come-here
source /opt/ros/humble/setup.bash
colcon build --symlink-install && source install/setup.bash
cd come_here_behavior && python3 -m pytest test
```

On the robot, in dry run, which never moves it:

```bash
source scripts/demo_env.sh
./scripts/demo_preflight.sh
ros2 launch come_here_bringup professor_demo.launch.py
```

**Before a live run:** follow the [operator runbook](docs/professor_demo.md#safety-rules). One person holds the remote the whole time, a second sits at the e-stop console.

## Evidence

[Trials and logs](docs/RESULTS.md) · [Validation and limitations](docs/VALIDATION.md) · [State machine and safety design](docs/DEVELOPMENT.md) · [All documents](docs/README.md)

MIT license.
