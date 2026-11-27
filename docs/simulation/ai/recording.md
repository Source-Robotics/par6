---
status: new
---

# Recording training data

`python -m robotclient.recording` records demonstrations on a PC, episode by episode: every control tick's state
packet from the robot and every frame of its wrist camera, each stored at the moment it happened. You start and end
each episode with a key. After each episode the recorder checks it, and asks whether it succeeded and for a note. It
runs on Windows, Linux and macOS, and records one robot or several at once.

The recorder never moves the arm. You move it: by hand in freedrive, or with another program. The only thing the
recorder moves is the gripper's jaws, on the `g` key.

## What it records

For each robot, in every episode:

| Data | How it reaches the PC | Rate |
|---|---|---|
| The robot's state packet: every value of the active recipe (`record` while the recorder runs), exactly as the robot sent it | The robot's recorder link, TCP port 30004: every tick's packet, none left out | 250 a second, one per 4 ms tick |
| The wrist camera's frames: each JPEG exactly as the camera sent it (1280 x 720 as shipped), with its header: the image's moment on the robot's clock, the control loop's tick at that moment, and the frame's flags | The robot's camera server, TCP port 30050 | 30 a second |
| The robot's status, each time it changed: mode, state, errors, control holder and the other [status fields](../../programming/references/status-fields.md) | The command connection, TCP port 29000 | when it changes |
| What the recorder did to the robot: each press of the gripper key | | each press |
| The robot's clock against the PC's | Worked out from the packets | every 0.5 s |

### Timing

Every item is stored at the moment it happened, on the PC's clock, not at the moment it arrived:

- **A packet** at the robot's time stamp in it (the tag `timestamp`).
- **A camera frame** at its image's moment. For a calibrated camera that is the middle of the exposure of the
  image's centre row.
- **The robot's clock on the PC's.** Each packet carries the robot's time, and the PC notes when it arrives. The
  smallest difference between the two over the last 2 s is the clocks' offset plus the shortest delay on the way: a
  fraction of a millisecond on a cable. It is worked out again every 0.5 s, so a drift between the two clocks is
  followed. Each new estimate is stored in the episode.
- **Within one robot**, frames and packets also share the control loop's tick: each frame carries the tick at its
  moment, each packet its own tick. That pairing does not depend on any clock.
- **Several robots** each get their own clock estimate. How closely two robots' times agree has not been measured
  yet.

A packet's joint angles are older than the packet: each drive measured its angle when the robot's command reached it,
2.9 to 4.5 ms before the packet's time stamp, each joint at its own time. The `record` recipe carries the time of
each joint's reply (`j_rx`; the gripper's: `g_rx`), so [the export](export.md) pairs each joint with a camera frame
at the joint's own measurement time.

## Before you start

### On the robot { #on-the-robot }

| What | Why | Where |
|---|---|---|
| The PC's address in the robot's allowed list | The recorder connects to the command port, 29000. | [Step 5: Network](../../rcb/05-software-setup/step-5-network.md) |
| The camera on, and its frame times calibrated | An episode with a frame that has no tick, no time from the camera's own clock, or no calibration fails its `frame_flags` check. The camera is on as shipped (`config/system.xml`, `<camera enabled="1">`), and the shipped MSG gripper files carry the calibration for automatic exposure. The dashboard's [Camera tab](../../dashboard/04-monitoring/camera.md) says whether the frame times are calibrated, or why not; [Camera stream](../../programming/03-tcp-ip/camera.md) explains the frame times. | [system.xml](../../rcb/config/system-xml.md), [The gripper XML](../../rcb/config/gripper-xml.md) |
| No other program on the recorder link | The robot serves one program on its recorder link at a time. The recorder refuses to start while another program holds it, and names that program's address. | The status field `telemetry` shows who is connected. |

Nothing else needs to be set on the robot:

- **The recipe.** The recorder sets the recipe `record` at the start and puts the robot's old recipe back at the end
  ([`set_recipe`](../../programming/commands/diagnostics/set_recipe.md)). `record` ships with the runtime: every
  [telemetry tag](../../programming/references/telemetry-tags.md) except the drives' gains
  ([Telemetry recipes](../../rcb/config/recipes.md)).
- **The packet format.** The recorder reads both formats. Binary, as shipped, is exact and costs the control loop
  least. Text is rounded to each tag's decimals, and with the `record` recipe it costs the control loop about 0.5 ms
  more per tick ([`set_telemetry_format`](../../programming/commands/diagnostics/set_telemetry_format.md)).
- **The UDP telemetry destination** does not matter
  ([`set_telemetry_destination`](../../programming/commands/diagnostics/set_telemetry_destination.md)): the recorder
  link is a connection of its own.

With a gripper that has no camera, record with `--no-camera`. [The export](export.md) needs the camera's frames, so
such episodes cannot become a LeRobot dataset.

### On the PC { #on-the-pc }

The recorder is part of the Python client, `robotclient`, and needs one package besides Python: `mcap`, which brings
`zstandard` and `lz4` with it. Take the `robotclient` folder from the robot, so that the client matches the robot's
software. It is in the runtime's folder on the robot, `~/Desktop/RCB-Runtime/robotclient` on the reference robot
([Step 3](../../rcb/05-software-setup/step-3-install.md)). The examples use the robot's address `192.168.0.84`, and
`<user>` for your user name on the robot.

=== "Windows"

    1. Install Python 3.11 or newer. `py --version` shows it.
    2. Copy `robotclient` to a folder on the PC, for example `C:\par6`:

        ```powershell
        mkdir C:\par6
        scp -r <user>@192.168.0.84:Desktop/RCB-Runtime/robotclient C:\par6\
        ```

    3. Install the package and start the recorder from the folder that holds `robotclient`:

        ```powershell
        py -m pip install mcap
        cd C:\par6
        py -m robotclient.recording 192.168.0.84
        ```

=== "Linux and macOS"

    1. Install Python 3.11 or newer. `python3 --version` shows it.
    2. Copy `robotclient` to a folder on the PC, for example `~/par6`:

        ```bash
        mkdir -p ~/par6
        scp -r <user>@192.168.0.84:Desktop/RCB-Runtime/robotclient ~/par6/
        ```

    3. Make an environment, install the package and start the recorder from the folder that holds `robotclient`:

        ```bash
        python3 -m venv ~/par6/venv
        ~/par6/venv/bin/python -m pip install mcap
        cd ~/par6
        ~/par6/venv/bin/python -m robotclient.recording 192.168.0.84
        ```

On this page `python` stands for the Python you installed the package in: `py` on Windows, the environment's
`python` on Linux and macOS. The environment of [Exporting to LeRobot](export.md#what-you-need) runs the recorder as
well, and the `lerobot` recording format needs it.

**Connect the PC to the robot by cable.** With the `record` recipe a robot sends about 1.1 MB/s of packets, and its
camera about 2 MB/s more. A wireless link that drops packets or frames fails the episode's checks. The recorder only
opens connections to the robot, so the PC's firewall needs no rule for it.

### At the arm { #at-the-arm }

1. Home the arm ([Homing](../../par6/05-operating/homing.md)).
2. Enable it ([`enable`](../../programming/commands/robot-control/enable.md)). With gravity compensation on, as at
   every start, an enabled, homed arm in IDLE mode is in freedrive: it holds itself up against gravity and can be
   moved by hand ([Freedrive](../../par6/05-operating/freedrive.md)).
3. Then start the recorder. Once it runs it holds control of the robot ([below](#what-it-does-to-the-robot)):
   another program's commands that change something, the dashboard's included, are refused until 30 s after the
   recorder's last such command.

!!! warning "Recording by hand puts you within the arm's reach"
    The arm is enabled while you guide it. Keep the [emergency stop](../../par6/02-safety/emergency-stop.md) within
    reach, and read [Moving the arm by hand](../../par6/02-safety/moving-by-hand.md) first. The `g` key moves the
    gripper's jaws at once, also while the arm is disabled, and they press with up to `--grip-current` on whatever
    is between them: keep fingers out of the jaws.

## Starting the recorder

```bash
python -m robotclient.recording 192.168.0.84
python -m robotclient.recording 192.168.0.84 --task "pick up the red cube" --operator op1
python -m robotclient.recording 192.168.0.84 --episode-s 20 --reset-s 10
python -m robotclient.recording 192.168.0.84 --format mcap,lerobot
python -m robotclient.recording arm1=192.168.0.84 arm2=192.168.0.85 --gripper arm2
python -m robotclient.recording 192.168.0.84 --out D:\recordings --no-camera
```

It connects to each robot, sets the recipe, and waits until each robot's packets and frames arrive. Then it names
the session's folder, shows each robot's links and the task, and lists the keys:

```text
Connecting to arm1 (192.168.0.84) ...
Recording into recordings/2026-11-27_13-49-02 as mcap.
  arm1: packets receiving (512); camera receiving (61); clock spread 0.004 ms
Task: 'pick up the red cube'
keys: Enter = start / end an episode, d = end+delete, g = gripper open/close, r = delete the last episode (to record it again), t = the task, s = links, q = quit
```

When it ends it says how many episodes it kept, and where: `3 episode(s) kept in recordings/2026-11-27_13-49-02.`

### What it does to the robot { #what-it-does-to-the-robot }

- **It sets the recipe.** At the start it sets each robot's recipe to `--recipe` (`record`), unless that recipe is
  active already, and puts the old recipe back at the end. One recipe serves every receiver, so a PC paired with the
  robot in a real-time mode gets the same packets meanwhile.
- **It takes the recorder link.** While it runs, no other program can use the robot's recorder link.
- **It holds control.** Setting the recipe takes control of the robot, as any command that changes something does,
  and each press of the gripper key takes it again. The robot frees control when the recorder ends, or 30 s after
  the last of these commands. Meanwhile another program's commands that change something are refused, the
  dashboard's included. Stop, pause, disable and the emergency stop work for everyone, always.
- **It moves the gripper on the `g` key.** Nothing else: it never moves the arm and never changes the robot's mode.
- **It connects as the client `recorder`,** the name the robot's activity log and control messages show.

## Options

| Option | Default | What it does |
|---|---|---|
| `robots` (one or more) | (required) | Each robot as `name=address`, or as the address alone. A robot without a name is called `arm` and its place in the list: `arm1`, `arm2`, ... The name is the robot's part of the file (`/arm1/...`) and what `--gripper` and the export's `--robot` take. Two robots with one name are refused. |
| `--format` | `mcap` | The format or formats, separated by commas: `mcap` (the raw episode, one file each), `lerobot` (each kept episode into the session's LeRobot dataset; needs LeRobot), or `mcap,lerobot` (both). An unknown format, or one whose package is not installed, is refused at the start. [The files](#the-files) |
| `--out` | `recordings` | The folder for the sessions, made when it does not exist. A relative path starts at the current folder. |
| `--task` | empty | The task, stored in every episode. The `t` key changes it for the next episodes. |
| `--operator` | empty | Who records, stored in every episode. |
| `--no-camera` | off | Record without the robots' cameras. Without it, the recorder stops at the start when a robot's camera sends no frames. |
| `--recipe` | `record` | The recipe each robot sends while the recorder runs; the old one is put back at the end. An empty value (`--recipe ""`) leaves each robot's recipe as it is. A recipe without `j_rx` and `g_rx` gives the export only the packets' time stamps to pair the joints on. |
| `--timeout` | `10` | Seconds to wait at the start for each robot's packets and, with the camera, its frames. |
| `--episode-s` | `0` | Seconds after which each episode ends by itself, then its checks and questions as after Enter. `0`: only Enter ends it. |
| `--reset-s` | `0` | Seconds after each episode's questions after which the next episode starts by itself. `0`: only Enter starts it. |
| `--gripper` | the first robot | The robot whose gripper the `g` key works, by name. A name that is not one of the robots is refused at the start. |
| `--grip-speed` | `100` | The `g` key's jaw speed, 0 (slowest) to 255 (fastest) on the gripper's scale. |
| `--grip-current` | `200` | The `g` key's current limit in mA: the jaws press with up to this. From 1 to the gripper XML's `<Ilim>` (1700 mA for the shipped grippers); the robot refuses more. |

`python -m robotclient.recording --help` lists them.

## Keys

In a terminal each key acts at once, with no Enter after it. A USB foot pedal that types a key works like that key.

| Key | When | What it does |
|---|---|---|
| Enter | Between episodes | Starts an episode. |
| Enter | While recording | Ends the episode, then its [checks](#the-checks) and [questions](#the-questions). |
| `d` | While recording | Ends the episode and deletes it, with no checks and no questions. |
| `g` | At any time, except while you type a task or a note | The gripper: opens it when it is closed, closes it when it is open ([below](#the-gripper-key)). |
| `r` | Between episodes | Deletes the last kept episode, to record it again: the next episode takes its number. Once only: the episode before it stays. Refused with the `lerobot` format: the episode is in the dataset by then. |
| `t` | At any time, except while you type a task or a note | Asks for the task of the next episodes: type it, then Enter. Enter alone keeps the task. The episode being recorded keeps the task it started with. |
| `s` | At any time, except while you type a task or a note | Shows each robot's links: packets, camera, clock ([below](#the-links)). |
| `q` | Between episodes, while recording, and during the reset countdown | Quits. An episode being recorded is kept, its checks in its file, without questions. |
| Ctrl+C | At any time | Quits like `q`. An episode that waits for its answers is kept without them. |

While a question waits for its answer, only that question's keys answer it; `g`, `s` and `t` still work. Between
episodes and while recording, any other key shows the list of keys.

**From a script.** When the input is not a terminal (a pipe or a file), each line is one key: an empty line is
Enter, and a key that takes text carries it on its line, as in `t pick up the red cube`. A note is the line after
the question.

### The gripper key { #the-gripper-key }

`g` sends [`set_gripper`](../../programming/commands/gripper/set_gripper.md) to the robot named by `--gripper`, with
`--grip-speed` and `--grip-current`: 0 (fully open) or 255 (fully closed). It acts at once in any mode, freedrive
included. The direction is the opposite of the last target the key sent. The first press goes by the jaws' measured
position: in the open half it closes, in the closed half it opens; with no position known, it closes. Only the first
press goes by the position, because jaws closed on a large part stand in the open half.

The line `gripper arm1: closing` or `gripper arm1: opening` confirms the press. When the robot refuses (another
program holds control, the robot has no CAN gripper, a current above `<Ilim>`), the line reads `gripper arm1:
REFUSED:` and the robot's reason, and the direction stays as it was. Each press is stored in the episode
(`/<robot>/events`).

### The links { #the-links }

The `s` key shows one line per robot, such as `arm1: packets receiving (31250); camera receiving (3750); clock
spread 0.006 ms`: each link's state and how many packets and frames arrived since the start, how steady the clock
estimate is, and the last error, if any. A lost link is tried again every second.

| Link | State | Meaning |
|---|---|---|
| packets | `connected, waiting for packets` | Connected; no packet yet. |
| packets | `receiving` | Packets arrive. |
| packets | `connected, no packets (is the robot's control loop running?)` | No packet for 1 s. |
| packets | `closed by the robot before any packet (another program holds its recorder link?)` | The robot closed the link at once. |
| packets | `lost (<reason>); reconnecting` | The link broke after packets had arrived. |
| camera | `connected, waiting for frames` | Connected; no frame yet. |
| camera | `receiving` | Frames arrive. |
| camera | `connected, no frames (camera unplugged or switched off?)` | No frame for 1 s. |
| camera | `refused: <reason>` | The camera server speaks another camera protocol: the client does not match the robot. Not tried again. |
| camera | `lost (<reason>); reconnecting` | The link broke. |
| camera | `off` | `--no-camera`. |

## An episode

1. **Enter starts it:** `episode 3 RECORDING (Enter = end, d = end and delete, g = gripper)`. With `--episode-s`
   the line adds when it ends by itself. The episode holds everything that happens from this moment.
2. **While it records,** a line every 2 s shows its length, each robot's packets and frames per second, and how many
   items wait to be written: `REC episode 3  12.0 s | arm1: 250 packets/s 30 frames/s | queued 0`.
3. **Enter ends it,** or `--episode-s`. The recorder waits up to 1 s for the items still on their way (a camera frame
   arrives 35 to 60 ms after its moment), checks the episode and shows the result: `episode 3 ended: 12.53 s; arm1:
   3133 packets, 376 frames, 0 ticks missing, 0 frames missing; checks: all passed`.
4. **When a check failed,** the line ends `checks: 2 FAILED`, each failed check follows on its own line, and the
   recorder asks `Enter = delete it, k = keep it (marked)`. Enter deletes the episode: `episode 3 deleted`, and no
   questions. `k` keeps it: its file lists the failed checks, so that the export leaves it out unless asked.
5. **The questions,** then `episode 3 kept`.
6. **With `--reset-s`,** the next episode starts after the countdown: `reset: the next episode starts in 10 s (Enter =
   now, q = quit)`. Enter starts it at once, `q` quits; `g`, `s` and `t` still work.

An episode holds what happened between its start and its end, judged by each item's own moment, not by when it
reached the PC. Items that arrive while no episode is open are kept for 1 s, so an item that happened just after the
start but reached the recorder before the episode had opened still goes in.

Before each episode the recorder checks that at least 1 GB is free on the disk of `--out`. With less it stops:
`STOPPED: only 0.85 GB free on the disk: no episode started`. The episodes kept so far stay.

### The checks { #the-checks }

Each robot's part of the episode is checked:

| Check | Fails when |
|---|---|
| `ticks` | A tick is missing between the episode's packets, the tick counter started again (the control loop restarted), or there was no packet. |
| `slow_ticks` | A tick took longer than 8 ms, twice the 4 ms tick (each packet's `period_ms`). |
| `error_flags` | An error flag was set in a packet: a drive's (`j_err`, `m_t_err`, `m_enc_err`, `m_vbus_err`, `m_d_err`, `m_vel_err`, `m_c_err`, `m_estop_err`, `m_w_err`), the gripper drive's (the same with `gm_`), the gripper's (`g_err`, `g_temp_err`, `g_tim_err`, `g_estop_err`) or the control board's (`cb_err`). Only the flags the recipe carries are checked; `record` carries them all. |
| `robot_errors` | An error or warning appeared in the robot's status that was not there when the episode started, such as `LOOP_DEGRADED`. Those present at the start, such as `NOT_HOMED`, do not count. |
| `mode` | The robot's mode changed during the episode. |
| `camera_gaps` | No frame; a gap between two exposures longer than 2.5 frame periods; or frames the camera driver lost, or the camera server left out because the PC fell behind. |
| `frame_flags` | A frame without its tick, without a time from the camera's own clock, or not calibrated. |
| `pairing` | A frame whose tick is not among the episode's packets. A frame exposed in the tick just before the first packet still counts as inside. |

The camera checks run only when the camera is recorded. Each check keeps its numbers in the file: how many, how long,
which flag, which errors. A failed check's line reads, for example, `arm1 camera_gaps: frames 376, gaps 1, longest_ms
100.0, frame_period_ms 33.33, lost 2, skipped 0`.

### The questions { #the-questions }

| Question | Answers | Stored as |
|---|---|---|
| `success? y / n / Enter = not said` | `y`, `n`, Enter | `success`: `true`, `false` or `null` |
| `note (Enter = none):` | one line of text | `note` |

The episode is kept with the answers. If the recorder is ended (Ctrl+C) while a question waits, the episode is kept
without them.

## The files { #the-files }

```text
recordings/                        --out
  2026-11-27_13-49-02/             one session: the PC's date and time at the start
    episode_001.mcap
    episode_002.mcap
    episode_003.mcap.part          being written, or left by a crash
    lerobot/                       --format lerobot: the session's LeRobot dataset
```

Each episode takes the next number: `episode_001`, `episode_002`, ... An episode ended with `d`, or deleted after a
failed check, still uses up its number; `r` gives the deleted episode's number back.

### The `mcap` format { #the-mcap-format }

MCAP is a file of time-stamped channels with compressed chunks, an index and metadata; MCAP viewers open it. Each
episode is one file, written as `episode_NNN.mcap.part` and renamed to `.mcap` when it is closed. A `.part` file is
one that a crash interrupted: the MCAP command-line tool's `mcap recover` repairs it, and a reader can also read it
as it is, in file order. Chunks are 1 MB, compressed with zstd, so a crash loses at most the last chunk, less than a
second. The layout is the recorder's raw format 1.

| Topic | Encoding (schema) | Each message |
|---|---|---|
| `/<robot>/telemetry` | `rcb.telemetry` (none) | A packet exactly as the robot sent it, binary or text. `robotclient.telemetry.decode_packet()` reads it. Sequence: its tick. |
| `/<robot>/state` | `cdr` (`rcb_msgs/msg/State`, `ros2msg`) | The same packet decoded, one field per tag, for viewers to plot. Tags with capitals are written in lower case (`TCP_p` becomes `tcp_p`). When the packet's tags change, a new definition and a new channel start. |
| `/<robot>/camera/wrist` | `cdr` (`sensor_msgs/msg/CompressedImage`, `ros2msg`) | The camera's JPEG, untouched. Its header's stamp is the image's moment. Sequence: the robot's frame counter. |
| `/<robot>/camera/wrist/info` | `json` (`rcb.CameraFrameInfo`) | Every field of the frame's header: `exposure_time` (the robot's clock, s), `rti_tick`, `camera_clock`, `calibrated`, `auto_exposure`, `exposure_us`, `frame`, `driver_seq`, `width`, `height`, `pts`, `send_time`, `skipped`, `lost`, and `jpeg_bytes`. Same log time and sequence as its image. |
| `/<robot>/clock` | `json` (`rcb.RobotClock`) | The robot's clock against the PC's, at each new estimate: `robot_s`, `pc_ns`, `robot_to_pc_ns`, `spread_ns`, `samples`. |
| `/<robot>/status` | `json` (`rcb.RobotStatus`) | The robot's status each time it changed, as the robot sent it ([`latest_status`](../../programming/commands/status/latest_status.md)). |
| `/<robot>/events` | `json` (`rcb.RecorderEvent`) | What the recorder did to the robot: each press of the gripper key, `{event: "gripper", target, position, speed, current, ok, error}`. |

**Times.** Each message has two times, both on the PC's clock in nanoseconds since 1970. The **log time** is when it
happened: for a packet the robot's `timestamp`, for a frame the image's moment, for a status or an event when it
reached or left the PC. A viewer lines images and values up by it. The **publish time** is when the message reached
the PC.

**Metadata.** Two records; every value is text, and structured values are JSON.

`recording`, written at the start:

| Key | What |
|---|---|
| `format` | The raw format's number: 1. |
| `recorder_version` | The client's version. |
| `episode`, `session` | The episode's number and the session folder's name. |
| `task`, `operator` | As given. |
| `recipe` | The recipe set on the robots, or `null` for `--recipe ""`. |
| `start_utc` | The start, in UTC. |
| `sources` | Each robot's `name`, `host` (its address) and `camera` (`"wrist"`, or `null` with `--no-camera`). |
| `robots` | Per robot: `versions` (the answer of [`get_versions`](../../programming/commands/status/get_versions.md)) and `status`: `mode`, `state`, `homed`, `recipe`, `telemetry`, `protocols`, `runtime_version` when the recorder started. |
| `robot_errors_at_start` | Per robot, the error and warning keys in its status when the episode started. |
| `pc` | The PC's `platform`, `python` version and network name (`node`). |
| `time_base` | One sentence on the two times above. |

`episode`, written at the end:

| Key | What |
|---|---|
| `episode`, `task` | The episode's number and task. |
| `start_utc`, `end_utc`, `start_ns`, `end_ns`, `seconds` | Its start and end, in UTC and in the log time's nanoseconds, and its length. |
| `counts` | Per robot: `packets`, `frames`, `frames_lost`, `frames_skipped`, `tick_gaps`, `tick_restarts`, `first_tick`, `last_tick`, and the clock offset at the first and last packet (`clock_offset_first_ns`, `clock_offset_last_ns`). |
| `items_before_start`, `items_after_end` | Items that arrived but happened outside the episode. |
| `unfinished_streams` | The streams that had not passed the end when the 1 s wait ran out. |
| `checks` | Per robot, each [check](#the-checks) with `ok` and its numbers. |
| `checks_failed` | One line per failed check; `[]` when all passed. |
| `action_source` | Per robot, how the arm was driven: `modes` (the modes seen, in order), `gripper` (`"key"` when the gripper key moved it, else `null`), `gripper_presses`, and `teleop` (`null`: no teleoperation device yet). |
| `camera` | Per robot, the camera's settings in the episode: `auto_exposure` and `exposure_us` (the values seen), and `calibrated`. |
| `success`, `note` | The answers. |
| `viewer_errors` | Only when a packet did not fit the decoded copy: how many, and the last reason. The raw packet is always written. |

**Size.** About 8 GB an hour per robot with its camera.

**Viewing.** An MCAP viewer opens an episode as it is: it shows the camera on `/<robot>/camera/wrist` and plots any
field of `/<robot>/state` against the same time line, for example `j_p` (J1 to J6, in rad) or `j_s` (their speeds,
in rad/s).

### The `lerobot` format { #the-lerobot-format }

With `--format lerobot`, each episode is written to a temporary MCAP file next to the others,
`episode_NNN.lerobot.mcap`. When the episode is kept, it is [exported](export.md) into the session's dataset,
`<session>/lerobot`, with the same code and the same rows as a later export, and the temporary file is deleted. The
next episode waits for the conversion, a few seconds. If the export fails, the temporary file stays and the episode's
line names the error. An episode kept with `k` despite a failed check goes in too, its failed checks in the dataset's
[`meta/rcb_episodes.jsonl`](export.md#rcb-episodes). The dataset holds the first robot's data. `r` does not work with
this format.

`--format mcap,lerobot` keeps the raw episode as well. Use it once LeRobot is installed: another export, with other
settings, can always be made from the raw episodes.

## Reading a recording in Python

```python
from mcap.reader import make_reader
from robotclient.telemetry import decode_packet

with open("episode_001.mcap", "rb") as f:
    reader = make_reader(f)
    for schema, channel, message in reader.iter_messages(topics=["/arm1/telemetry"]):
        state = decode_packet(message.data)      # {tag: value}
        print(message.log_time, state["tick"], state["j_p"])
    meta = {m.name: m.metadata for m in reader.iter_metadata()}
```

## When it stops or refuses

| Message | Exit code | Meaning |
|---|---|---|
| `REFUSED: no recording format 'x': the formats are mcap, lerobot` | 2 | `--format` names an unknown format. |
| `REFUSED: the mcap format needs the mcap package: pip install mcap (...)` | 2 | The `mcap` package is not installed in this Python. |
| `REFUSED: the LeRobot export needs Python 3.12+ and: pip install "lerobot[dataset]" mcap (...)` | 2 | `--format lerobot` without LeRobot. |
| `REFUSED: two robots with one name: [...]` | 2 | Two robots got the same name. |
| `REFUSED: --gripper arm3: no robot of that name` | 2 | `--gripper` names no robot of the list. |
| `STOPPED: arm1 (192.168.0.84): its recorder link is in use by <address>; close that program first (the robot serves one recorder at a time)` | 1 | Another program holds the recorder link. |
| `STOPPED: arm1 (192.168.0.84): no packets (link: ...)` | 1 | No packet within `--timeout`; the link's [state](#the-links) says why. |
| `STOPPED: arm1 (192.168.0.84): no camera frames (camera: ...; --no-camera records without it)` | 1 | No frame within `--timeout`. |
| `STOPPED: only 0.85 GB free on the disk: no episode started` | 1 | Less than 1 GB free when an episode was to start. |
| `STOPPED:` and the client's reason | 1 | The robot cannot be reached, the PC's address is not allowed, or the client does not match the robot's software. |

When it stops after the start, an episode being recorded or waiting for its answers is kept, and each robot gets its
old recipe back. A robot that refuses the recipe because another program holds control ends the recorder with that
refusal.
