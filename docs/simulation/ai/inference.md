---
status: draft
---

# Running LeRobot on the arm

The plugin `lerobot_robot_par6` makes the PAR6 arm a LeRobot robot of the type `par6`. LeRobot's own programs then
drive the arm from a PC: `lerobot-replay` plays a dataset episode's actions back, `lerobot-rollout` runs a trained
policy, and `lerobot-record --policy` records a policy's episodes as a dataset. The plugin streams joint position
targets to the arm in [SOFT_RTI](../../rti/soft/index.md) mode, and reads the arm's state and its wrist camera.

!!! warning "What has run on the arm"
    `lerobot-replay` has run on the arm, from a Windows PC. A trained policy (`lerobot-rollout`, `lerobot-record
    --policy`) has not run on the arm yet. Treat a policy's first run like [the first run](#the-first-run) below: a
    low speed cap, and you at the emergency stop.

Recording demonstrations is the [recorder](recording.md)'s job. LeRobot's own teleoperated recording needs a leader
device, and there is none for this arm yet ([Teleoperation for data collection](teleoperation.md)).

## Installing

1. Make the LeRobot environment of [Exporting to LeRobot](export.md#what-you-need): Python 3.12 or newer, with
   LeRobot 0.7.0 or newer, and the `robotclient` folder copied from the robot as for
   [recording](recording.md#on-the-pc).
2. Copy the folder `lerobot_robot_par6` from the runtime's folder on the robot next to `robotclient` on the PC, and
   install it, editable:

=== "Windows"

    ```powershell
    scp -r <user>@192.168.0.84:Desktop/RCB-Runtime/lerobot_robot_par6 C:\par6\
    C:\par6\lr\Scripts\python -m pip install -e C:\par6\lerobot_robot_par6
    ```

=== "Linux and macOS"

    ```bash
    scp -r <user>@192.168.0.84:Desktop/RCB-Runtime/lerobot_robot_par6 ~/par6/
    ~/par6/lr/bin/python -m pip install -e ~/par6/lerobot_robot_par6
    ```

One install brings two packages: the plugin and the `robotclient` folder next to it. It also asks for NumPy and
Pillow, which LeRobot brings. The install is editable: copying a newer `robotclient` or `lerobot_robot_par6` folder
over the old one is enough, with no new install. LeRobot finds the plugin by itself: it imports every installed
package whose name starts with `lerobot_robot_`, and that import registers the type `par6`.

## Using it

Give LeRobot's program the robot's type and address. The dataset here is one made by [the export](export.md):

```bash
lerobot-replay --robot.type=par6 --robot.host=192.168.0.84 \
    --dataset.repo_id=local/freedrive --dataset.root=datasets/freedrive --dataset.episode=0
```

Every LeRobot program that drives a robot takes the same `--robot.` settings. From Python, in the same environment:

```python
from lerobot_robot_par6 import PAR6, PAR6Config

robot = PAR6(PAR6Config(host="192.168.0.84", max_speed_deg_s=10))
robot.connect()
obs = robot.get_observation()          # j1.pos .. j6.pos, gripper.pos, wrist
# the measured pose as the target: nothing moves
robot.send_action({name: obs[name] for name in ("j1.pos", "j2.pos", "j3.pos", "j4.pos", "j5.pos", "j6.pos")})
robot.disconnect()
```

## Settings

| Setting | Default | What it does |
|---|---|---|
| `--robot.host` | (required) | The robot's address. |
| `--robot.port` | `29000` | The robot's command port. |
| `--robot.fps` | `30` | The rate of LeRobot's loop and of the stream, in Hz: the robot expects a target this often. Keep the dataset's rate, the camera's 30. Above 0. |
| `--robot.camera` | `true` | Observations carry the wrist camera's image, `wrist`. With `false` they carry the joints and the gripper only. |
| `--robot.width` | `640` | The image's width in pixels: the dataset's, the export's `--width`. |
| `--robot.height` | `360` | The image's height in pixels: the dataset's, the export's `--height`. |
| `--robot.max_speed_deg_s` | `30.0` | The speed cap: how far each joint's target may move per second, in deg/s. `0`: no cap. A negative value is refused. [The speed cap](#the-speed-cap) |
| `--robot.gripper_speed` | `100` | The jaws' speed for the gripper's targets, 0 (slowest) to 255 (fastest) on the gripper's scale. |
| `--robot.gripper_current` | `200` | The gripper motor's current limit for its targets, in mA: from 1 to the gripper XML's `<Ilim>`. The jaws press with up to this. |
| `--robot.transport` | `udp` | The real-time link: `udp` or `tcp` ([UDP or TCP](../../rti/soft/transport.md)). |

The settings LeRobot gives every robot, such as `--robot.id`, are accepted; the plugin does not use them.

**The ports.** The plugin connects to the robot's command port (TCP 29000) and camera server (TCP 30050). With `udp`
it sends targets to the robot's UDP port 30001, and the robot sends its state to the PC's UDP port 30002: the PC's
firewall must let the state packets in ([Windows](#windows)). With `tcp` both directions share one TCP connection to the robot's port
30003, which needs no rule on the PC; a lost packet then holds up everything behind it until it is sent again.

## What connecting does

1. It connects as the client `lerobot` and waits up to 3 s for the robot's status.
2. It refuses an arm that is not homed. The plugin never homes the arm: home it from the dashboard
   ([Homing](../../par6/05-operating/homing.md)). For LeRobot, a homed arm is a calibrated one.
3. It refuses an arm with an error latched; warnings do not count. The plugin never clears an error: find out why it
   happened and clear it from the dashboard.
4. Before it touches the arm, it opens what can fail on the PC: the UDP port 30002 (with `udp`), and the camera, which
   must send a frame within 5 s (with `camera`).
5. It enables a disabled arm ([`enable`](../../programming/commands/robot-control/enable.md)).
6. It sets the robot's recipe to `record`, unless that is active already
   ([`set_recipe`](../../programming/commands/diagnostics/set_recipe.md)). The recipe carries each joint's reply
   time, which the observations need. The old recipe is put back at the end.
7. It starts the real-time link in SOFT_RTI mode at `fps`
   ([`rti_connect`](../../programming/commands/real-time-interface/rti_connect.md)) and waits for the first state
   packet, up to 2 s.
8. It claims real-time control. The first target is the arm's measured pose: nothing moves at connect.

| Refusal | What to do |
|---|---|
| `the arm at 192.168.0.84 sent no status within 3 s` | Check that the robot runs and that the PC's address is in its allowed list ([Step 5: Network](../../rcb/05-software-setup/step-5-network.md)). |
| `the arm at 192.168.0.84 is not homed: home it from the dashboard, then connect again (this plugin never homes the arm)` | Home it. |
| `the arm at 192.168.0.84 has errors (<keys>): find out why and clear them from the dashboard, then connect again` | Clear the errors. |
| The UDP port 30002 is taken, with the commands that find the program holding it | Close that program, or use `--robot.transport=tcp` ([Windows](#windows)). |
| `no state packet from the arm within 2 s (...)` | A firewall blocks the state packets ([Windows](#windows)), or use `--robot.transport=tcp`. |
| `the arm's state packets carry no joint positions (j_p)` | The robot's packets lack the tag `j_p`. |
| A refusal of the robot (`CommandRejected`) | The robot's reason, for example another program holds control. |

When a step fails, the plugin undoes the steps before it: it ends the stream, puts the recipe back and disconnects.
An arm it enabled stays enabled.

## Observations

| Name | Type | What |
|---|---|---|
| `j1.pos` .. `j6.pos` | float | J1 to J6 at the image's moment, in rad. |
| `gripper.pos` | float | The gripper's position at that moment, 0 open to 1 closed. |
| `wrist` | uint8 array, height x width x 3 | The camera's newest image, RGB. With `camera` only. |

The names, units and image are the same as in [an exported dataset](export.md#the-dataset). The plugin makes each
observation with the export's own code: it takes the camera's newest frame, waiting up to 1.5 intervals for one newer
than the last, and the state at that frame's moment, each joint interpolated on its own measurement times. It resizes
the image the same way. So a policy sees the arm as it saw it in its training data. The state waits up to 10 ms for
the packet after the frame's moment, then takes the newest packet's values. Without the camera, the state is the
newest packet's values.

## Actions

| Name | Needed | What |
|---|---|---|
| `j1.pos` .. `j6.pos` | yes | Joint position targets, in rad, under [the speed cap](#the-speed-cap). |
| `gripper.pos` | no | The gripper's target, 0 open to 1 closed. Values outside are taken as 0 or 1. |

The gripper's target goes to the robot with [`set_gripper`](../../programming/commands/gripper/set_gripper.md) (the
value times 255, with `gripper_speed` and `gripper_current`) when it differs by 2/255 or more from the target in
force, at most 10 times a second; a target held back is sent a moment later. The cap does not apply to the gripper.

An action without one of the joints, or with a value that is not a finite number, raises `ValueError`, and nothing
is sent. LeRobot gets back what is in force: the joints' targets as sent, after the cap, and the gripper's target
(until the first one: its position at connect). `lerobot-record` stores that as the action.

### The speed cap { #the-speed-cap }

Each new target of a joint lies at most `max_speed_deg_s` x Δt from that joint's previous target, where Δt is the
time since the previous target, counted as at most two intervals so that a pause never lets a target jump. So a far
target is walked to, not jumped to: a replay's first action from wherever the arm stands, LeRobot's return to a start
pose between policy episodes, a policy's bad output. At the default 30 deg/s, a joint 90 deg away takes 3 s. Each
joint is capped on its own: a joint with a short way to go arrives first, so on the way to a far target the joints do
not move in step.

With `0` there is no cap: each target goes to the robot as it comes, and the robot's own real-time limits are the
only ones ([Specification and limits](../../rti/specification-and-limits.md)).

### Pauses: the keep-alive

The robot ends a SOFT_RTI stream after three command intervals without a target, 100 ms at 30 fps: it brakes the arm
to rest, latches `RTI_LINK_LOST` and disables the arm ([Error and event codes](../../programming/references/error-codes.md)).
LeRobot's loops pause longer than that, for example while they save an episode's video. So whenever no target has
gone out for 1.5 intervals, 50 ms at 30 fps, the plugin sends the target again. Meanwhile the arm keeps walking
towards the last action under the cap, then holds there.

When LeRobot asks the robot to hold, the plugin makes the targets in force the aim: the joints stop where their
targets are, and the gripper keeps its target.

## When it stops

Before each observation and each action the plugin reads the robot's status. It raises `RuntimeError`, which ends
LeRobot's program, when:

| Message | Cause |
|---|---|
| `the arm left the stream (mode IDLE, errors: none)` | The robot is no longer in SOFT_RTI mode, or an error is latched (warnings do not count): a stop from the dashboard or another program, the emergency stop, or an error such as `RTI_LINK_LOST`. |
| `the PAR6 link is lost: <reason>` | The state stream or the connection broke. |
| `no camera frame from the arm` | The camera sent no frame. |
| `no state packet from the arm` | No state packet has arrived. |

## Disconnecting

When LeRobot disconnects the robot, the plugin:

1. Stops the keep-alive and releases the stream
   ([`rti_release`](../../programming/commands/real-time-interface/rti_release.md)): the robot brakes the arm to rest
   within its real-time limits and holds it there. From the arm's top real-time speeds this takes at most about
   0.15 s; from the default cap of 30 deg/s, about 0.05 s.
2. Waits 0.5 s, then ends the stream
   ([`rti_disconnect`](../../programming/commands/real-time-interface/rti_disconnect.md)): the robot unpairs and
   switches to IDLE mode. The arm stays enabled; the plugin never disables it, because J2 and J3 would sink. With
   gravity compensation on, as at every start, the arm is then in freedrive: it holds itself up against gravity and
   can be moved by hand. With gravity compensation off, every joint holds still.
3. Closes the real-time link and the camera.
4. Puts the old recipe back.
5. Disconnects, which frees control of the robot.

It never raises: a step that fails is logged as a warning, and the next steps still run. When the robot refuses the
release (the stream was lost already, or it never started), the plugin ends the stream without waiting.

!!! warning "The plugin of runtime 4.0.0 does not brake"
    The plugin released with runtime 4.0.0 ends the stream with `rti_disconnect` alone, which switches to IDLE mode
    without braking: an arm still moving at that moment, for example walking to a far target under the cap, coasts
    in freedrive until friction stops it, or, with gravity compensation off, stops as hard as the drives can. Use the
    plugin of runtime 4.0.1 or newer.

## The first run on the arm { #the-first-run }

1. Home the arm, and clear everything from its reach.
2. Stand at the [emergency stop](../../par6/02-safety/emergency-stop.md).
3. Guide the arm near the first pose of the episode you replay.
4. Replay one of your own freedrive episodes with a low cap:

```bash
lerobot-replay --robot.type=par6 --robot.host=192.168.0.84 --robot.max_speed_deg_s=10 \
    --dataset.repo_id=local/freedrive --dataset.root=datasets/freedrive --dataset.episode=0
```

### What a replay of a hand-guided demonstration looks like

LeRobot's replay plays the actions at the recorded pace; it cannot slow an episode down. A demonstration guided by
hand moves much faster than a low cap: its joints can peak at 65 to 255 deg/s. Through a 10 deg/s cap each
joint runs at the cap, stops and reverses abruptly, and the slow parts keep the hand's small back-and-forth. The arm
looks jerky, and the robot may log `COMMAND_JUMP_WARNING`, a warning only. That is the episode played through the cap,
not a fault: a smooth motion sent through the plugin runs smoothly. For the same reason the arm falls behind the
episode. When the replay ends, LeRobot disconnects, and the plugin brakes the arm to rest wherever it
is ([Disconnecting](#disconnecting)).

## Windows { #windows }

- **The firewall.** Over UDP the robot sends its state packets to the PC's UDP port 30002. Allow Python through
  Windows' firewall on private AND public networks: a direct cable is often a public network. Without it, connecting
  ends with `no state packet from the arm within 2 s`. `--robot.transport=tcp` needs no rule.
- **A taken port.** When another program holds the PC's UDP port 30002, the plugin refuses before it touches the arm.
  This command gives that program's process number (PID), and `tasklist /fi "PID eq <pid>"` its name:

    ```powershell
    netstat -ano -p udp | findstr :30002
    ```

## Limits

- **One arm per plugin.**
- **Not together with the recorder:** both take control of the robot.
- **The dataset's rate:** run at the `fps` and image size the policy was trained with.
