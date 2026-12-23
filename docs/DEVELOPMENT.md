# Development

How the behavior works, how it is kept safe, and how to build and test it. The operator runbook, safety rules, lab validation ladder and recovery steps are in [professor_demo.md](professor_demo.md). All demo parameters live in [`come_here_bringup/config/professor_demo.yaml`](../come_here_bringup/config/professor_demo.yaml), one comment per value.

## Behavior

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> LISTENING: "come here" heard
    LISTENING --> TURN_TO_SOUND: confident voice bearing beyond 0.2 rad
    LISTENING --> ACQUIRE_PERSON: voice ahead
    TURN_TO_SOUND --> ACQUIRE_PERSON: closed-loop turn on odometry yaw
    ACQUIRE_PERSON --> ALIGN: 2 fresh detections, off-center
    ACQUIRE_PERSON --> WALK: 2 fresh detections, centered
    ALIGN --> WALK: bearing inside 0.15 rad
    WALK --> ALIGN: bearing beyond 0.30 rad after 1.5 s
    ALIGN --> ACQUIRE_PERSON: caller lost (stop)
    WALK --> ACQUIRE_PERSON: caller lost (stop)
    ACQUIRE_PERSON --> LISTENING: nobody seen, "Where are you?" (once)
    ACQUIRE_PERSON --> IDLE: 10 s without the caller
    WALK --> ARRIVED: bbox height >= 82% of frame, or walk budget reached on the caller
    ARRIVED --> SIT: align, settle, sit, speak
    SIT --> IDLE: "good boy", operator reset (estop_console) or remote, then stand and settle 3 s
```

## Stages

**Wake.** ReSpeaker Mic Array v2.0 beamformed channel, an adaptive energy gate with pre-roll, faster-whisper `base.en` int8 on the CPU (capped at 2 threads), fuzzy match on "come here". The robot says "I am coming."

**Direction.** The ReSpeaker built-in DOA (DOAANGLE, offset -90 deg on this mount), one bearing per matched utterance. The bridge turns in place until `/utlidar/robot_odom` yaw has moved by that bearing. Without a confident bearing the robot does not walk.

**Acquire.** YOLO11n person detection, once per new camera frame, only inside a +/-35 deg gate around the voice bearing. Two consecutive fresh detections are required before any motion. If nobody is in view after the voice turn (4 fresh empty frames or 2 s), the robot says "Where are you?" once and turns toward the next "come here" (8 s wait); if that fails too, it scans a full circle in 45 deg steps.

**Align and walk.** The stock `mcf` gait cannot combine forward motion and yaw cleanly, so ALIGN turns in place (yaw only) and WALK goes straight (0.6 m/s, no yaw), with hysteresis and minimum phase times. The bridge republishes Move at 20 Hz to keep the gait latched.

**Stop.** The person's bounding box filling 82% of the frame height (LiDAR and pinhole distance read long at close range). Backstops: caller lost for 0.3 s, no valid detection for 1.5 s, a dead camera, a 20 s approach limit and a commanded walking-distance budget.

**Arrive.** Final yaw-only align, 1 s standing still, Sit, "Made it." / "Here I am.", stay seated until "good boy" or an operator reset.

**Good boy.** "good boy" is matched as its own whole-token phrase and is never a wake. While the robot is seated it sends RiseSit (Sport API 1010); after `stand_settle_s` (3 s) the behavior returns to IDLE and accepts the next "come here". Set by `praise_enabled` and `praise_stands_up` in the demo config.

`skip_turn_to_sound:=true` restores the camera-only behavior. `scripts/install_come_here_service.sh --enable` installs a systemd service that starts the stack at boot (dry run unless `.come_here_live` exists in the checkout).

## Safety

- **Motion gate** (`go2_bridge_node` + pure `motion_gate.py`): rejects malformed, non-finite and absurd velocity commands (they stop the robot), clamps valid ones, rejects combined forward + yaw, and stops the robot 0.5 s after commands stop arriving.
- **E-stop**: `/come_here/estop` true latches in both the bridge and the state machine. Release does not resume motion; a new "come here" is required.
- **Motion mode**: the bridge sends a read-only CheckMode and refuses all motion unless the robot reports `mcf`. Nothing in this repository sends SelectMode, and the bridge refuses to start with api id 1001 (Damp) configured on the Sport topic.
- **Shutdown**: Ctrl+C or SIGTERM publishes StopMove before the process exits (verified by a process-level test with an independent subscriber).
- **Dry run**: `dry_run:=true` (the demo default) sends Sport requests to `/come_here/dry_run/sport_request` instead of the robot.

## Packages

- `come_here_msgs`: message definitions.
- `come_here_audio`: Whisper wake phrase detector and far-field front end, ReSpeaker DSP tuning, microphone selection, DOA provider.
- `come_here_perception`: YOLO person detector, LiDAR distance resolver, face detector (experimental).
- `come_here_behavior`: state machine (`come_here_fsm.py`), behavior node, GO2 bridge, motion gate, trial log, operator tools.
- `come_here_bringup`: `professor_demo.launch.py` (supported) and `come_here.launch.py` (experimental).

Main topics: `/come_here/wake_phrase`, `/come_here/person_detection`, `/come_here/cmd_velocity` (`[vx, yaw_rate]`), `/come_here/estop`, `/come_here/state`, `/come_here/trial_summary`, `/come_here/bridge_status`, `/come_here/audio_health`.

## Build and test

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
for p in come_here_behavior come_here_audio come_here_perception come_here_bringup; do
  (cd $p && python3 -m pytest test -q)
done
```

Run pytest from inside each package: every package ships a `test/__init__.py`, and running them all in one pytest invocation collides. Tests that import the GO2 bridge need the Unitree `unitree_api` message package and are skipped without it.

## Training

`training/` holds an optional LoRA fine-tuning pipeline for the Whisper detector (`record_samples.py`, `finetune_whisper.py`, `evaluate.py`). It is not needed at runtime.

## Roadmap

- Measure wake range with the robot's own noise using the new front end.
- Capture trial logs and trial IDs for the "good boy" stand-up runs.
- Get face detection working from the seated camera view.

## The behavior and the packages in brief

- Wakes on the spoken phrase "come here" and replies "I am coming."
- Turns toward the voice; without a confident direction estimate it does not walk.
- Finds the caller on camera, walks up, stops once they fill most of the frame height, and sits.
- If nobody is in view after the turn, asks "Where are you?" once and turns toward the next call.
- Stands back up on "good boy" and listens for the next "come here".

- `come_here_audio`: wake phrase detection with Whisper, the microphone front end and the voice direction.
- `come_here_perception`: person detection with YOLO on the front camera.
- `come_here_behavior`: the state machine, the GO2 bridge and the motion gate.
- `come_here_bringup`: launch files and the demo configuration.
- `come_here_msgs`: message definitions.

The motion gate rejects malformed velocity commands and clamps valid ones, an e-stop latches in both the bridge and the state machine, and the bridge refuses all motion unless the robot reports its `mcf` sport mode. The state diagram and safety design are in [docs/DEVELOPMENT.md](DEVELOPMENT.md).
