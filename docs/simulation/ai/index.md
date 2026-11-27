---
status: draft
---

# Overview

A PC records training data from the PAR6 arm, and runs what was learned on it. The learning itself is done with
LeRobot. The data path has four steps:

| Step | What | Runs on | Page |
|---|---|---|---|
| 1. Record | Demonstrations, episode by episode: the robot's state every control tick and every frame of its wrist camera, each at its own moment, with checks after each episode. | The recording PC: `python -m robotclient.recording` | [Recording training data](recording.md) |
| 2. Export | The recorded episodes into a LeRobot dataset: one row per camera frame, the arm's state at that image's moment, and the action. | A PC with LeRobot: `python -m robotclient.recording export` | [Exporting to LeRobot](export.md) |
| 3. Train | A policy from the dataset. | LeRobot's own training tools, outside this guide | LeRobot's documentation |
| 4. Run | LeRobot's programs drive the arm: a trained policy, or a dataset's episode played back. | A PC with LeRobot and the plugin `lerobot_robot_par6` | [Running LeRobot on the arm](inference.md) |

## What you need

- **The arm, homed, with the MSG gripper and its wrist camera.** The camera's frames are the rows of a dataset and
  the images a policy sees.
- **A PC on a cable to the robot:** Windows, Linux or macOS. Recording needs Python 3.11 or newer and the `mcap`
  package. The export and the plugin need Python 3.12 or newer with LeRobot 0.7.0 or newer.
- **Two folders from the robot's runtime:** `robotclient` (the Python client, with the recorder and the export) and
  `lerobot_robot_par6` (the plugin), side by side on the PC.

## How the steps fit together

- **The demonstrations are given by moving the arm:** by hand in freedrive, or by a program that drives it. The
  recorder moves nothing but the gripper's jaws, on a key. Each episode records how the arm was driven, and the
  export makes the action from that: in freedrive, where the arm went next; otherwise what the robot was commanded.
- **The names match.** A dataset's state and action are `j1.pos` .. `j6.pos` (rad) and `gripper.pos` (0 open to 1
  closed), and its image is `wrist`. The plugin's observations and actions carry the same names, so a policy trained
  on an exported dataset runs on the arm without renaming.
- **The timing matches.** The export pairs each camera frame with the joints at that image's moment, each joint on
  its own measurement time. The plugin makes each live observation with the export's own code, so a policy sees the
  arm as it saw it in its training data.
- **The recordings keep everything.** Each episode stores every packet and every JPEG exactly as received. An export
  can be made again at any time, with other settings.

Teleoperation with a leader device is not available yet ([Teleoperation for data collection](teleoperation.md)), and
the page [Vision-Language-Action](vla.md) is still planned.
