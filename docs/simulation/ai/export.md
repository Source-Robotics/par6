---
status: new
---

# Exporting to LeRobot

`python -m robotclient.recording export` turns recorded episodes into a LeRobot dataset (format v3), written with
LeRobot's own writer. Each row is one camera frame: the wrist camera's image, the arm's state at that image's moment,
and the action. The recordings keep everything, so an export can be made again at any time, with other settings.

## What you need { #what-you-need }

- **Python 3.12 or newer**, with LeRobot 0.7.0 or newer and the `mcap` package: `pip install "lerobot[dataset]"
  mcap`. LeRobot brings PyTorch, NumPy, Pillow and its video encoder; nothing else is needed to write a dataset.
- **The `robotclient` folder** from the robot, copied as for [recording](recording.md#on-the-pc).
- **Episodes recorded with the wrist camera.** The rows are the camera's frames: an episode without frames is left
  out.

A Python 3.12 can be installed next to an older one. In its own environment:

=== "Windows"

    ```powershell
    py -3.12 -m venv C:\par6\lr
    C:\par6\lr\Scripts\python -m pip install "lerobot[dataset]" mcap
    cd C:\par6
    C:\par6\lr\Scripts\python -m robotclient.recording export recordings\2026-11-27_13-49-02 --out datasets\freedrive
    ```

=== "Linux"

    PyTorch from the package index brings the libraries for NVIDIA graphics cards, several GB. On a PC without one,
    install PyTorch's CPU build first, then LeRobot:

    ```bash
    python3.12 -m venv ~/par6/lr
    ~/par6/lr/bin/python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
    ~/par6/lr/bin/python -m pip install "lerobot[dataset]" mcap
    cd ~/par6
    ~/par6/lr/bin/python -m robotclient.recording export recordings/2026-11-27_13-49-02 --out datasets/freedrive
    ```

=== "macOS"

    ```bash
    python3.12 -m venv ~/par6/lr
    ~/par6/lr/bin/python -m pip install "lerobot[dataset]" mcap
    cd ~/par6
    ~/par6/lr/bin/python -m robotclient.recording export recordings/2026-11-27_13-49-02 --out datasets/freedrive
    ```

This environment also runs the recorder, its `lerobot` format, and [the plugin](inference.md).

!!! note "Windows: an ASCII path"
    Keep the dataset's path to plain ASCII characters. LeRobot 0.7 on Windows mishandles other characters when it
    appends videos.

## Running it

```bash
python -m robotclient.recording export recordings/2026-11-27_13-49-02 --out datasets/freedrive
python -m robotclient.recording export recordings/2026-11-27_13-49-02/episode_002.mcap --out datasets/freedrive
python -m robotclient.recording export recordings/session_a recordings/session_b --out datasets/all --codec h264
python -m robotclient.recording export recordings/2026-11-27_13-49-02 --out datasets/small --width 320 --height 180
```

It prints one line per episode and a summary:

```text
episode_001.mcap: dataset episode 0, 312 rows (freedrive)
episode_002.mcap: skipped (checks failed; --include-failed exports it)
episode_003.mcap part 1 of 2: dataset episode 1, 288 rows (freedrive)
episode_003.mcap part 2 of 2: dataset episode 2, 326 rows (freedrive)
3 episode(s), 926 rows -> datasets/freedrive (made); 1 skipped
```

## Options

| Option | Default | What it does |
|---|---|---|
| `inputs` (one or more) | (required) | Episode files (`.mcap`) and session folders. A folder gives its `.mcap` files in name order; a `.part` file is never read. |
| `--out` | (required) | The dataset's folder. It is made when it does not exist; when it does, the episodes are appended to the dataset in it. |
| `--robot` | each recording's first robot | Whose data, by the robot's name in the recording, such as `arm2`. |
| `--width` | `640` | The images' width in the dataset, in pixels. |
| `--height` | `360` | The images' height in the dataset, in pixels. |
| `--codec` | `av1` | The video codec: `av1`, LeRobot's default, or `h264`, which more video players play, in larger files. |
| `--include-failed` | off | Also export the episodes whose checks failed. Their failed checks are listed in [`meta/rcb_episodes.jsonl`](#rcb-episodes). |
| `--repo-id` | `local/` and the folder's name | The dataset's name for LeRobot. In the default, characters other than letters, digits, `.`, `_` and `-` become `_`. |

`python -m robotclient.recording export --help` lists them.

## Which episodes go in

Each episode is read and either written as one or more dataset episodes, or left out with its reason:

| Line | Why |
|---|---|
| `skipped (checks failed; --include-failed exports it)` | One of the [recorder's checks](recording.md#the-checks) failed, and the episode was kept all the same: with `k`, or when the recorder was ended before the question. |
| `skipped (no frame with the joints' data)` | No camera frame, or no frame for which both the state and the action are known. |
| `skipped (<reason>)` | The file cannot be read (a copy cut short, a crash's leftover), or `--robot` names a robot it does not have: `no robot 'arm2' in episode_001.mcap: it has arm1`. |
| `skipped (25 fps, the dataset 30)` | Its camera ran at another rate than the dataset's. |

The export refuses to start, with exit code 2, when LeRobot, `mcap` or Pillow is not installed (`REFUSED: the LeRobot
export needs Python 3.12+ and: pip install "lerobot[dataset]" mcap (...)`) or when the inputs hold no `.mcap` file
(`REFUSED: no .mcap file in [...]`).

## The dataset

The robot type is `par6`. The rate is the camera's, 30 frames a second, worked out from the first episode's frames.
Each row's task is the episode's task, as given to the recorder (`--task`, the `t` key).

| Feature | Type, shape | What |
|---|---|---|
| `observation.images.wrist` | video, height x width x 3 | The camera's frame: the JPEG decoded, RGB, resized to `--width` x `--height` with a bilinear filter. Nothing is cropped: the camera's 16:9 picture keeps its shape at 16:9 sizes such as 640 x 360 and is stretched at others. |
| `observation.state` | float32, 7 | `j1.pos` .. `j6.pos`: J1 to J6 at the image's moment, in rad. `gripper.pos`: the gripper's position at that moment, 0 open to 1 closed (the gripper's 0 to 255 scale divided by 255). |
| `action` | float32, 7 | The same names and units: what the arm was asked to do ([below](#the-action)). |
| `frame.time` | float64, 1 | The image's moment, in s from the dataset episode's first row: the true spacing of the frames. |
| `frame.tick` | float64, 1 | The robot's control-loop tick at the image's moment, with a fraction. |
| `frame.calibrated` | bool, 1 | The image's moment includes the camera's calibrated offset. |
| `frame.filled` | bool, 1 | A missing frame, filled with the image before it ([below](#gaps)). |
| `episode.success` | int64, 1 | The operator's answer: `1` yes, `0` no, `-1` not said. |
| `episode.note` | string | The operator's note. |

LeRobot adds its own columns, such as each row's index and its time stamp, `frame_index / fps`. The names of the state
and the action follow LeRobot's convention: LeRobot's policy runner finds the start pose and holds the arm by the
names ending `.pos`. [The plugin](inference.md) uses the same names, so a policy trained on the dataset runs on the
arm with no renaming.

### The state at the image's moment

A packet's joint angles are older than the packet: each drive measured its angle when the robot's command reached
it, 2.9 to 4.5 ms before the packet's time stamp, each joint at its own time. So each joint is interpolated on its own
measurement times to the image's moment. A joint's measurement time is the arrival of its reply (`j_rx`) less
0.21 ms, the reply's own time on the way. The gripper is interpolated the same way on its reply times (`g_rx`).
Images and joints are both on the robot's clock, so no clock between the robot and the PC is involved.

A recording made with a recipe that has no `j_rx` (or no `g_rx`) gives only the packets' time stamps; the export then
uses those, and its [sidecar](#rcb-episodes) says so (`joint_times`).

### The action { #the-action }

How the arm was driven decides what the action is:

| Episode | Action | Source name |
|---|---|---|
| The robot in IDLE mode throughout: freedrive, the arm guided by hand | The next row's state: where the arm went next. The last row has no next one and is left out. | `freedrive` |
| Any other mode: a program, a jog or a real-time stream drove the arm | What was commanded at the image's moment: the robot's joint targets (`j_pt`, rad) and the gripper's target (`g_pt` / 255) in the last packet at or before that moment. | `commanded` |

A mode change during an episode fails its `mode` check, so such an episode goes in only with `--include-failed`.

### Missing frames and gaps { #gaps }

- **A gap longer than 1.5 frame periods** is filled: each missing frame becomes a row with the image before it, the
  state at the missing frame's own moment, and `frame.filled` set.
- **A gap longer than 0.2 s** splits the episode: each part becomes a dataset episode of its own (`part 1 of 2`).
- **At the ends,** frames outside the joints' data are left out.

### `meta/rcb_episodes.jsonl` { #rcb-episodes }

LeRobot has no place for an episode's own data, so the export writes one JSON line per dataset episode into
`meta/rcb_episodes.jsonl` next to LeRobot's files. Appending to a dataset appends lines.

| Key | What |
|---|---|
| `episode_index` | The dataset episode's index. |
| `source` | The recording's file, as a full path. |
| `robot` | Whose data. |
| `part`, `parts` | Which part of the recording, from 0, and how many parts it was split into. |
| `rows` | The dataset episode's rows. |
| `action_source` | `freedrive` or `commanded`. |
| `joint_times` | `{"joints": ..., "gripper": ...}`: `measured` (each on its own measurement times) or `rows` (the packets' time stamps). |
| `checks_failed` | The recording's failed checks; `[]` when all passed. |
| `export` | The export's `width`, `height`, `codec` and `fps`. |
| `recording`, `episode` | All of the recording's [metadata](recording.md#the-mcap-format): versions, counts, checks, camera settings, answers. |

## Loading the dataset

In Python, from the environment with LeRobot:

```python
from lerobot.datasets import LeRobotDataset

ds = LeRobotDataset("local/freedrive", root="datasets/freedrive")
row = ds[0]                    # the image as a tensor, the state, the action, the frame.* columns
print(ds.num_episodes, len(ds), row["observation.state"], row["action"])
```

LeRobot's dataset viewer, installed with `pip install "lerobot[dataset_viz]"`, shows the images and plots each state
and action value:

```bash
lerobot-dataset-viz --repo-id local/freedrive --root datasets/freedrive --episode-index 0
```

Training a policy on the dataset is done with LeRobot's own tools and is not described in this guide.

## Exporting while recording

The recorder's `lerobot` format runs this export on each episode as it is kept, into the session's dataset
`<session>/lerobot`, with the default settings: see [The `lerobot` format](recording.md#the-lerobot-format).
