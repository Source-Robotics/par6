---
status: new
---

# Camera

The **Camera** tab shows the wrist camera: a live preview, the state of the robot's camera server, the camera's
settings and every control the camera reports. It is in the dashboard's row of tabs, between **Recordings** and
**PID Config**, with a camera icon.

The camera itself, its stream for programs and its configuration files:
[Camera stream](../../programming/03-tcp-ip/camera.md).

The tab updates once a second. The left half holds the preview, the right half the camera server's state; the settings
and the camera's controls are below them.

## The preview

The preview is the camera server's `/preview` stream, at the **Dashboard preview** rate (15 frames per second as
shipped). Your browser fetches it straight from the camera server, at the address you opened the dashboard with and
port 30050; the video never passes through the dashboard. So the browser must reach port 30050 as well as 8081.

- It runs only while the Camera tab is the one shown and the camera is streaming. Another tab stops it, and coming
  back starts it again.
- When the camera server restarts, the preview starts again by itself.
- Each browser that shows the preview takes one of the camera server's 8 connections.

Under the preview:

| Control | What it does |
|---|---|
| **Snapshot** | Opens the newest frame, as a JPEG, in a new browser tab (`/snapshot.jpg`). |
| **Full-rate stream** | Opens the camera server's own page in a new browser tab: every frame, at the camera's full rate (`/`). |
| *programs: http://&lt;robot&gt;:30050/frames (camera protocol N)* | Where a program reads the frames, and the camera protocol the server speaks. |

## The camera server's state

Under the heading **Camera**: a headline, a message, the details, then any problems (in red) and notes (in grey).

| Headline | Meaning | Messages |
|---|---|---|
| **Streaming** | The camera is open and frames arrive. | *no frame for 3 s or more*: the camera stopped sending without going away. The server opens it again after 5 s without a frame, then after 10, 20 and 40 s, then every 80 s. If it stays silent, unplug it and plug it in again. |
| **No camera** | No camera to open. The server looks again every second. | *the active gripper declares no camera*: the gripper's XML has no `<camera>` element; choose a camera under **Which camera**, or declare the camera in the gripper's XML. *no camera with USB id `vvvv:pppp` plugged in; found ...*: the gripper's camera is not plugged in, has another USB id, or cannot be opened (the robot's user is not in the `video` group); the cameras found are listed, and **Which camera** can choose one. *`/dev/...` not found*: the device path set in `config/system.xml` does not exist. *lost: ...*: the camera was unplugged; it is opened again about 1 s after it comes back. |
| **Switched off** | **Camera on** is off: the camera is left closed. | *switched off (the Camera tab / system.xml &lt;camera enabled&gt;)* |
| **Camera error** | The camera was found but could not be opened. | The device and the error. *Permission denied* adds *is the robot's user in the 'video' group? (scripts/setup_system.sh)*: see [Step 4: The service](../../rcb/05-software-setup/step-4-service.md), then restart the robot service. |
| **Starting** | The camera server has just started. | |
| **The camera server is not running** | The server has published no state for 5 s. | *It starts with the robot service (camera_server.py; logs/camera.log).* Its log is in the [Logs](../05-diagnostics/logs.md) tab (`camera.log`, and `CAMERA.out.log` for a crash). |

The details:

| Line | Shows |
|---|---|
| **Gripper** | The active gripper, and the USB id of the camera its XML declares, or *(declares no camera)*. |
| **Device** | The open camera's device path and USB id. |
| **Mode** | The mode the camera took: width x height at frames per second; then the frames per second and Mbit/s delivered over the last 2 s. Only while a camera is open, as are the three lines after it. |
| **Frames** | Frames since the camera server started; *lost by the driver*; *broken and dropped* (flagged as bad by the camera driver, or a JPEG that does not end: never sent to a client); *camera reopened N times* (after an unplug, or after 5 s without a frame). |
| **RTI tick on each frame** | *yes*: the frames carry the control loop's tick. *no (no recent rows of RTI's trace: RTI not running?)*: the control loop has not run in the last second, and the frames carry no tick. |
| **Frame times** | Where the frames' times come from (below). |
| **Clients** | Each connection that receives frames: its kind (`raw` for a program on `/frames`, `stream` for `/stream`, `preview` for a dashboard preview), its address and port, and how many frames were skipped for it because the previous one was still on its way. *none* when there is none. |

**Frame times** reads one of two ways:

- *the camera's own clock (fit ±X µs, the camera's clock Y MHz); the driver's timestamps come Z ms after it*: the
  frames' times come from the camera's own clock. X is how closely the camera's clock fits the robot's, Y the camera's
  clock rate as measured against the robot's, Z the median lag of the driver's timestamps behind it. Then either
  *calibrated to the image's moment (run R)*, R being the measurement the calibration came from, or *not calibrated:*
  and why:
    - the open camera is not the active gripper's camera (by USB id), so the gripper's calibration does not apply;
    - there is no timing calibration for the mode the camera runs in;
    - the camera's exposure mode is not known (its controls could not be read);
    - the calibration is for fixed exposures only, and the camera is on automatic exposure;
    - the calibration is for automatic exposure only, and the camera is on a fixed exposure;
    - the fixed-exposure calibration is incomplete (`timing_us_per_unit` is missing in the gripper XML).
- *the driver's timestamps (4 ms steps):* and why: the camera's clock is not known yet (in the first fraction of a
  second after an open: *N clock pairs so far (needs 40)*), the camera sends no metadata, no clock pairs came for a
  while, or the camera's clock does not fit the robot's and the fit starts over.

What the two kinds of time and the calibration mean: [Frame times](../../programming/03-tcp-ip/camera.md#frame-times).

**Problems** (red) lists what was not applied: a setting in `config/system.xml` that is not valid (its default is used
instead), a control this camera does not have or refuses, a configuration file that does not parse (the camera keeps
its settings until the file is fixed). **Notes** (grey) lists controls that are stored but not used while their
automatic mode is on.

## Settings

The row under **Settings**. Each change is saved at once into `config/system.xml` and the camera server applies it
within about 1 s. A change of **Camera on**, **Mode (MJPEG)** or **Which camera** closes the camera and opens it
again: every stream pauses briefly, the programs that read the camera included. **Dashboard preview** applies without
that.

| Control | Choices | What it sets |
|---|---|---|
| **Camera on** | on / off | Whether the camera server opens the camera (`enabled`). Off leaves it closed: **Switched off**. |
| **Mode (MJPEG)** | Every size and frame rate the camera offers, as *W x H at F fps* | The mode the camera streams in (`width`, `height`, `fps`). A mode set by hand in the file that the camera does not offer shows with *(asked)*. |
| **Dashboard preview** | 5, 10, 15 or 30 fps | The preview's rate (`preview_fps`). It changes only the preview: programs and the full-rate stream get every frame. A rate set by hand in the file shows with *(system.xml)*. |
| **Which camera** | *the gripper's camera (auto)*, and *USB vvvv:pppp* for each camera found | Which camera to open (`device`). *auto* opens the camera the active gripper's XML declares, and follows a gripper change. A device path set by hand in the file shows as that path. |

The settings row shows the values in force; it is built again when the settings, the camera's modes or the cameras
found change.

!!! note "One camera for every program"
    The settings and controls here change the camera for every program that reads it, a recording included. A
    recording's frames are calibrated only in the calibrated mode and kind of exposure
    ([Frame times](../../programming/03-tcp-ip/camera.md#frame-times)).

## The camera's own controls

Under **The camera's own controls (stored in system.xml, applied at every open)**: every control the camera reports,
except read-only ones, two to a row. Each shows the camera's name for it and its current value:

| The camera's control | Shown as |
|---|---|
| On / off | A switch. |
| Menu | A list of the camera's choices. A value that is not among them shows with *(not in the camera's menu)*. |
| Integer | A slider, above it *Name: value (default D, min..max)*, the camera's own default and range. The value is saved when you let go of the slider. |
| Other kinds (buttons, text, 64-bit values, bit masks) | Not shown. |

A control the camera ignores while its automatic mode is on (for example the exposure time under automatic exposure)
is greyed out, with *(switch its automatic mode off to change it)* after its name. Switch the automatic mode off
first, then set the value.

A control you change is stored in `config/system.xml`, in the `controls` list, by its key (the control's name in
lower case, every run of other characters made one `_`). The camera server applies it within about 1 s without
reopening the camera, and again at every opening, so the camera has it after an unplug or a restart too. A value the
camera changes by itself, under an automatic mode, shows as it changes.

**Controls back to the defaults** sets the list back to `exposure_dynamic_framerate=0`. The camera server then puts
every other control back to the camera's own default, and keeps the camera's dynamic frame rate off: with it on, the
camera lowers its frame rate in the dark, and a recording must not change its rate without notice.

*No camera open.* stands in place of the controls while no camera is open.

## What is saved where

| What | Where | Applies |
|---|---|---|
| **Camera on**, **Mode (MJPEG)**, **Dashboard preview**, **Which camera** | `config/system.xml`, `<camera>`: `enabled`, `width`, `height`, `fps`, `preview_fps`, `device` | Within about 1 s, and after every restart |
| Each control you change, and **Controls back to the defaults** | `config/system.xml`, `<camera controls>` | Within about 1 s, and at every opening of the camera |
| The timing calibration | The gripper's XML, `<camera timing_...>`, written by the camera's LED check, not by this tab | Within about 1 s |

The tab stores nothing in the browser. Every attribute of `<camera>` and of the gripper's `<camera>`:
[Configuration](../../programming/03-tcp-ip/camera.md#configuration).
