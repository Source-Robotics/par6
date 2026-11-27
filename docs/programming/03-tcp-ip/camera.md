---
status: new
---

# Camera stream

The MSG gripper carries a USB camera at the wrist, plugged into the robot's control box. The robot relays it over the
network as the camera sends it: JPEG images, never decoded or re-encoded on the robot. Each image comes with the moment
it was taken, on the robot's clock, and the control loop's tick at that moment, so a program can pair it with the
robot's joint data without sharing a clock between the robot and the PC.

A Python program reads the images with `robotclient.CameraClient`. A browser or a video player opens the plain video
stream. The dashboard shows the camera, its state and its settings in its
[Camera tab](../../dashboard/04-monitoring/camera.md).

## The camera server

`camera_server.py` relays the camera. The supervisor starts it with the other programs of the robot service
(`autorun.service`), and it runs whether or not a camera is plugged in. It runs at normal priority on the cores kept
for general work, away from the real-time loop, never touches the arm, and logs to `logs/camera.log`.

- **Which camera.** As shipped it opens the camera whose USB id the active gripper's XML declares
  (`device="auto"`, see [Configuration](#configuration)). After a gripper change it follows the new gripper within
  about 1 s. A gripper whose XML declares no camera has none.
- **Unplugged and plugged in again.** The server opens the camera again about 1 s after it reappears.
- **A camera that stops sending.** After 5 s without a frame the server closes the camera and opens it again; while it
  stays silent, again after 10, 20 and 40 s, then every 80 s.
- **Broken frames.** A frame the camera driver flags as bad, or a JPEG that does not end, is dropped and counted; no
  client receives it.
- **One port.** Everything is served over HTTP on TCP port **30050**. At 1280 x 720 and 30 frames per second the
  stream is about 11 Mbit/s for each client that receives every frame.
- **Connections.** At most 8 at a time, counting the preview of each browser that shows the dashboard's Camera tab.
  The ninth gets `503 Service Unavailable`. A connection that has not sent its whole request within 5 s is closed,
  and so is a client that takes nothing of a waiting frame for 10 s.
- **Its health.** The server publishes its state once a second. When that stops for 10 s, or never starts within 60 s
  of the server's start, the robot reports the warning `P_CAMERA:PROCESS_HUNG_WARNING`; nothing else stops.

!!! warning "No login, no address check"
    Anyone who can reach port 30050 can watch the camera. The command port's list of allowed PCs does not apply here.
    Run the robot on an isolated network, as [Step 5: Network](../../rcb/05-software-setup/step-5-network.md)
    describes.

## The endpoints

| Path | Answer | For |
|---|---|---|
| `/frames` | An HTTP answer, then every frame, each a 60-byte header and the camera's JPEG ([below](#the-frames-stream)) | Programs: `CameraClient` |
| `/stream` | Every frame as MJPEG: `multipart/x-mixed-replace; boundary=frame`, each part with `Content-Type: image/jpeg` and its `Content-Length` | Browsers, video players |
| `/preview` | The same MJPEG stream at the preview rate (`preview_fps`, 15 frames per second as shipped) | The dashboard's Camera tab |
| `/snapshot.jpg` | The newest frame, as one JPEG (`image/jpeg`). `503 Service Unavailable` with the text `no frame yet` while no camera is open or before its first frame | Anyone |
| `/` | A web page that shows `/stream` | A browser |

Any other path answers `404 Not Found`. A query string (`?...`) is ignored. The server speaks HTTP/1.0; every answer
carries `Cache-Control: no-cache`, and every answer except `/frames` also `Access-Control-Allow-Origin: *`.
`/snapshot.jpg`, `/` and the error answers close the connection once sent; the three streams run until the client
closes them.

When the camera closes and opens again (a setting changed, an unplug, a stall), the streams stay connected: their
frames stop and start again.

For example, from the PC: `http://192.168.0.84:30050/` in a browser (the robot's address in these examples), or
`curl -o now.jpg http://192.168.0.84:30050/snapshot.jpg` for one picture.

## A client that falls behind

The server keeps no queue. When a frame arrives and the previous frame is still on its way to a client, that client
skips the new frame. So a slow client receives fewer frames instead of older and older ones, and it never slows the
other clients or the robot.

The network buffers on the robot and on the PC still hold a few frames. A program that reads more slowly than the
camera sends gets those older frames first, before the skipping starts. A program that wants the current image reads
with `latest_only=True` ([below](#cameraclient)). Each header's `send_time` says when the robot sent that frame, on
the robot's clock.

On `/frames`, a gap in the header's `frame` numbers is the frames skipped for this client. The dashboard's Camera tab
lists each client with the number of frames skipped for it.

## The /frames stream

A program sends `GET /frames HTTP/1.0` followed by an empty line. The server answers:

```text
HTTP/1.0 200 OK
Cache-Control: no-cache
Content-Type: application/x-rcb-camera-frames; protocol=1
```

followed by an empty line. The number after `protocol=` is the camera protocol, **1**. Then every frame follows as a
header and the camera's JPEG bytes, back to back.

### The frame header (camera protocol 1)

60 bytes, little-endian. `f64` is an IEEE 754 double, `u32` and `u16` unsigned integers. The last column names the
`CameraFrame` attribute that `CameraClient` makes of the field.

| Offset | Field | Type | Unit | Meaning | `CameraFrame` |
|---|---|---|---|---|---|
| 0 | `magic` | 4 bytes | | The ASCII text `RCBF`. Anything else is not a frame header. | |
| 4 | `version` | u16 | | The camera protocol: 1. | |
| 6 | `header_length` | u16 | bytes | The header's length: 60 in protocol 1. The JPEG starts this many bytes after the header's start. | |
| 8 | `frame` | u32 | | The server's frame counter, from 1 at the server's start; it goes on across reopens of the camera. A gap: frames skipped for this client. | `frame`, `skipped` |
| 12 | `driver_seq` | u32 | | The camera driver's frame number. A gap: frames the driver lost, or broken frames the server dropped. It starts again from 0 when the camera is opened again. | `driver_seq`, `lost` |
| 16 | `width` | u16 | pixels | The image's width: the camera mode the camera took. | `width` |
| 18 | `height` | u16 | pixels | The image's height. | `height` |
| 20 | `flags` | u32 | | The bits below. | `camera_clock`, `calibrated`, `auto_exposure` |
| 24 | `exposure_time` | f64 | s | When the image was taken, on the robot's monotonic clock. What exactly it marks depends on the flags: see [Frame times](#frame-times). | `exposure_time` |
| 32 | `rti_tick` | f64 | ticks | The control loop's tick at `exposure_time`, with a fraction. Not a number (NaN) when the robot cannot tell: flag 8 is then clear. | `rti_tick` (`None` when flag 8 is clear) |
| 40 | `exposure_us` | u32 | µs | The exposure's length, at a fixed exposure. 0 under automatic exposure, or when the camera's exposure settings could not be read. | `exposure_us` |
| 44 | `pts` | u32 | the camera's clock | The camera's own timestamp of the frame, raw (when it began the frame, in its own clock: 15 MHz on the MSG camera; the 32 bits wrap around). 0 when it was not read. | `pts` |
| 48 | `send_time` | f64 | s | When the server took the frame from the camera driver and queued it for the clients, on the robot's monotonic clock. | `send_time` |
| 56 | `jpeg_length` | u32 | bytes | The length of the JPEG that follows the header. | `len(jpeg)` |

The flags:

| Bit | Name | Set when |
|---|---|---|
| 1 (`0x01`) | camera clock | `exposure_time` comes from the camera's own clock. Clear: it is the driver's timestamp. |
| 2 (`0x02`) | calibrated | `exposure_time` includes the calibrated offset to the image's moment. |
| 4 (`0x04`) | automatic exposure | The camera chooses its exposure itself; `exposure_us` is 0. |
| 8 (`0x08`) | tick | `rti_tick` is valid. |

`exposure_time` and `send_time` are seconds of the robot's `CLOCK_MONOTONIC` (Python's `time.monotonic()` on the
robot). That clock counts from the robot's start, not from a date: compare it only with other times on the robot's
clock. A PC's clock is a different one.

A reader checks `magic` and `version`, reads `header_length` bytes, takes the fields it knows from the start of them,
then reads `jpeg_length` bytes of JPEG. The protocol number changes only for an incompatible change of this layout; a
new field would come after the last one, with a larger `header_length`, which an older reader skips.

A reader without `robotclient`, in Python; any language with sockets does the same
([Clients in other languages](other-languages.md)):

```python
import socket
import struct

HEADER = struct.Struct("<4sHHIIHHIddIIdI")          # camera protocol 1: 60 bytes, little-endian

sock = socket.create_connection(("192.168.0.84", 30050), timeout=5)
sock.sendall(b"GET /frames HTTP/1.0\r\n\r\n")
buf = bytearray()


def fill(n):
    """Receive until buf holds at least n bytes."""
    while len(buf) < n:
        part = sock.recv(65536)
        if not part:
            raise ConnectionError("the camera server closed the stream")
        buf.extend(part)


while b"\r\n\r\n" not in buf:                       # the HTTP answer first
    fill(len(buf) + 1)
answer, _, rest = bytes(buf).partition(b"\r\n\r\n")
if not answer.startswith(b"HTTP/1.0 200") or b"protocol=1" not in answer:
    raise RuntimeError(answer.decode("latin-1"))
buf[:] = rest

for _ in range(30):
    fill(HEADER.size)
    (magic, version, header_length, frame, driver_seq, width, height, flags,
     exposure_time, rti_tick, exposure_us, pts, send_time, jpeg_length) = HEADER.unpack_from(buf)
    if magic != b"RCBF" or version != 1:
        raise RuntimeError("not a camera protocol 1 frame")
    fill(header_length + jpeg_length)
    jpeg = bytes(buf[header_length:header_length + jpeg_length])
    del buf[:header_length + jpeg_length]
    tick = rti_tick if flags & 0x08 else None
    print(frame, f"{exposure_time:.6f}", tick, width, height, len(jpeg))
sock.close()
```

## Frame times

### Where `exposure_time` comes from

**The camera's own clock (flag 1).** A USB video camera stamps every frame with its own timestamp, in its own clock.
The camera server reads the camera's metadata along with the video: in every USB packet the camera's clock, and the
moment the robot received the packet. From those pairs, over the last 4 s and fitted again every second, it ties the
camera's clock to the robot's monotonic clock, and turns each frame's timestamp into a time on the robot's clock.
Consecutive frames come out within about 2 µs of their true spacing, and the fit holds the camera's clock to about
9 µs. The raw timestamp is the header's `pts`.

**The driver's timestamp (flag 1 clear).** The moment the frame's first USB packet arrived. It comes in 4 ms steps and
1.2 to 5.1 ms after the camera's own time. Frames carry it:

- for about the first 0.2 s after the camera opens, until the camera's clock is known (40 pairs);
- with a camera that sends no metadata;
- for a frame whose camera time disagrees with the driver's timestamp (the driver's more than 25 ms later, or more than
  0.5 ms earlier);
- once no pair has come for 2 s, until pairs come again;
- after the metadata failed while the video went on, until the camera is opened again;
- while the fit is rebuilt because the camera's clock jumped (for example, the camera restarted).

The Camera tab says which of the two the frames carry, and why.

**The image's moment (flag 2, calibrated).** The camera's timestamp marks when the camera begins a frame, not when the
picture was taken. A calibrated frame's time is moved to the image's moment: the middle of the exposure of the
image's centre row. The offset is a constant for each camera and mode, measured with an LED by
`api_tests/81_camera_led_timing.py` and stored in the gripper XML (`timing_auto_us`,
[below](#the-gripper-xml-camera)). On the MSG camera in room light it is +0.80 ms (`timing_auto_us="795.2"`): the
camera exposes for 30.05 ms there.

The server sets flag 2 only when all of these hold; otherwise `exposure_time` stays the camera's own time, and the
Camera tab says why:

- the frame's time comes from the camera's own clock (flag 1);
- the open camera is the active gripper's own camera, by its USB id: the calibration belongs to that camera;
- the camera runs in the mode the calibration was measured in (`timing_mode`, such as `1280x720@30`);
- the camera's controls say whether its exposure is automatic or fixed;
- for automatic exposure, the gripper XML has `timing_auto_us`; for a fixed exposure, both `timing_offset_us` and
  `timing_us_per_unit`.

The camera reads its rows out one after another (a rolling shutter): on the MSG camera the bottom row is read out
30.23 ms after the top one (`timing_readout_us="30230"`). A calibrated `exposure_time` is the centre row's moment; row
`r` (counted from 0 at the top) of an image `height` rows high was taken at

```text
exposure_time + (r - height / 2) * timing_readout_us / height / 1e6        (seconds)
```

!!! warning "The calibration holds for the light it was measured in"
    Under automatic exposure the camera picks its exposure from the light. Indoors the MSG camera exposes about as long
    as its frame rate allows (30.05 ms at 30 frames per second); in brighter light it shortens the exposure, and the
    image's moment moves later, by up to half a frame (about 16 ms at 30 frames per second). Measure the calibration
    in the light you record in ([The camera's checks](#the-cameras-checks)).

### `rti_tick`

The control loop's tick at the frame's time, with a fraction; one tick is 4 ms. The camera server reads the loop's
recent ticks and their times from the robot's shared memory as each frame arrives, and interpolates between the two
ticks around the frame's time. When the frame's time lies outside the ticks it holds (the loop stalled or just
started), it fits a straight line through the nearest 0.5 s of ticks, at most 0.5 s beyond them and only with 25
ticks or more; otherwise the frame has no tick (flag 8 clear, `rti_tick` NaN in the header and `None` in
`CameraFrame`). When the control loop starts again (a restart of the robot service), its ticks count from 0 again.

The same counter is the `tick` of the real-time interface's state packets
([`RTIClient`](../commands/real-time-interface/RTIClient.md)) and the `tick` tag of the telemetry stream
([Telemetry tags](../references/telemetry-tags.md)). A program pairs an image with the robot's data by tick, without
any clock shared between the robot and the PC. A tick's joint angles were measured about 3 to 4.5 ms before the tick,
each joint its own age; the robot's recordings keep each joint's measurement time, so a recording pairs every joint
with the image at its true moment.

## CameraClient

`robotclient.CameraClient` receives the `/frames` stream on a PC. It uses only Python's standard library, like the rest
of `robotclient`, and leaves the JPEG to you: decode it with an image library such as Pillow or OpenCV. Each frame
comes as a `CameraFrame`: the JPEG bytes, the header's fields as listed in
[the frame header](#the-frame-header-camera-protocol-1), `received` (when this PC had the whole frame, on this PC's
`time.monotonic()`), and per frame the numbers `skipped` and `lost`. Every method, parameter, default and attribute:
[`CameraClient`](../commands/status/CameraClient.md).

**Connecting.** `CameraClient().connect(host)` opens `/frames` on port 30050 and returns the client, so the calls can
be chained. It checks the camera protocol in the server's answer and raises `VersionMismatch` when the robot speaks
another one (`allow_mismatch=True` connects anyway, and reads the frames with this client's layout). The robot also
reports its camera protocol in [`get_versions()`](../commands/status/get_versions.md) and in its status's
`protocols` (`"camera": 1`). With the camera unplugged or switched off, `connect()` succeeds; `read()` then waits and
raises `RobotTimeout`.

**Every frame, in order** (the default, for recording). `read()` returns the next frame the robot sent, and
`frames()` yields them one after another. Frames wait in the network buffers until you read them; a program that
reads more slowly than the camera sends gets frames skipped by the robot (`skipped`), never a queue that grows.

**Only the newest frame** (`latest_only=True`, for a controller). A background thread receives all the time and keeps
the newest frame. `read()` returns the newest frame no earlier call returned, waiting for one if needed; `latest()`
returns the newest frame at once, possibly the same one again (compare `frame`), or `None` before the first. Frames
the PC passes over are not counted in `skipped`; the `frame` numbers show them.

**Counting.** The client's `frames_received`, `skipped` and `lost` add up since `connect()`. `close()` stops it; the
client also works as a context manager (`with CameraClient() as cam:`), which closes it at the end.

**Errors.** `VersionMismatch` is a kind of `RobotConnectionError`, so one `except RobotConnectionError` catches both.

| Exception | When |
|---|---|
| `RobotConnectionError` | `connect()`: the camera server cannot be reached, does not answer within `timeout`, breaks the connection, or answers with something other than camera frames (for example `503` when it has 8 clients already). `read()`, `latest()`, `frames()`: the client is not connected, or the robot closed or broke the stream; every later read raises the same error, so `close()` and connect again. |
| `VersionMismatch` | `connect()`: the robot speaks another camera protocol, and `allow_mismatch` is false. |
| `RobotTimeout` | `read()`, `frames()`: no frame within `timeout`, for example while the camera is unplugged or switched off. |
| `RuntimeError` | `connect()` on a client that is connected already; `latest()` on a client connected without `latest_only=True`. |

### Example: recording every frame

Ten seconds of frames, each JPEG saved as the camera sent it, with its time and tick in a table:

```python
import csv
from pathlib import Path

from robotclient import CameraClient

out = Path("wrist_frames")
out.mkdir(exist_ok=True)

cam = CameraClient().connect("192.168.0.84")              # every frame, in order
try:
    with open(out / "frames.csv", "w", newline="") as f:
        table = csv.writer(f)
        table.writerow(["file", "exposure_time", "rti_tick", "camera_clock", "calibrated", "skipped", "lost"])
        for n, frame in enumerate(cam.frames()):
            name = f"{frame.frame:08d}.jpg"
            (out / name).write_bytes(frame.jpeg)          # the camera's JPEG, unchanged
            table.writerow([name, frame.exposure_time, frame.rti_tick, frame.camera_clock,
                            frame.calibrated, frame.skipped, frame.lost])
            if n == 299:                                  # 10 s at 30 frames per second
                break
finally:
    cam.close()
print(f"{cam.frames_received} frames, {cam.skipped} skipped by the robot, {cam.lost} lost by the driver")
```

### Example: a controller that wants the newest image

```python
import io

from PIL import Image                                     # pip install pillow
from robotclient import CameraClient, RobotTimeout

cam = CameraClient().connect("192.168.0.84", latest_only=True)
try:
    for _ in range(200):
        try:
            frame = cam.read(timeout=1.0)                 # the newest frame not returned before
        except RobotTimeout:
            print("no frame for 1 s: is the camera plugged in and switched on?")
            continue
        image = Image.open(io.BytesIO(frame.jpeg))
        age_ms = (frame.send_time - frame.exposure_time) * 1e3    # both on the robot's clock
        # ... compute the next command from `image` here ...
        print(frame.frame, frame.rti_tick, image.size, f"{age_ms:.1f} ms old when sent")
finally:
    cam.close()
```

## Configuration

### `config/system.xml` `<camera>`

One element, with attributes only. As shipped:

```xml
<camera enabled="1" device="auto" width="1280" height="720" fps="30" preview_fps="15" controls="exposure_dynamic_framerate=0;white_balance_temperature=4240"/>
```

| Attribute | Default | Values | Meaning |
|---|---|---|---|
| `enabled` | `1` | `0`, `1` | `1`: open the camera whenever one is found, and stream it. `0`: leave the camera closed. |
| `device` | `auto` | `auto`, `usb:vvvv:pppp`, a path under `/dev/` | `auto`: the camera whose USB id the active gripper's XML declares; a gripper that declares none has no camera. `usb:vvvv:pppp`: the first camera with that USB id (vendor and product, four lower-case hexadecimal digits each). A path: that video device, such as `/dev/v4l/by-id/...` (keeps its name when the camera is plugged in again) or `/dev/video0`. |
| `width` | `1280` | 16 to 4096, whole | The image width asked for, in pixels. |
| `height` | `720` | 16 to 4096, whole | The image height asked for, in pixels. |
| `fps` | `30` | 1 to 240 | The frame rate asked for, in frames per second. |
| `preview_fps` | `15` | 1 to 30 | The rate of `/preview`, the dashboard's preview, in frames per second. `/frames` and `/stream` carry every frame. |
| `controls` | `exposure_dynamic_framerate=0` | `key=value;key=value` | The camera's own controls ([below](#the-cameras-own-controls)). |

The camera always streams MJPEG. It takes the mode nearest to `width`, `height` and `fps` that it has; the Camera tab
lists its modes and shows the one it took, and every frame header carries its size.

The default applies when the element or an attribute is missing. The camera server reads the element at its start and
again within about 1 s of the file changing; the Camera tab writes it.

- A change of `enabled`, `device`, `width`, `height` or `fps` closes the camera and opens it again: the streams pause
  briefly. A change of `controls` is applied without that.
- A value outside its range, or not valid, is replaced by its default, with a warning in `logs/camera.log` and in the
  Camera tab. An attribute the server does not know is reported the same way and ignored.
- When the file does not parse (a hand edit gone wrong), the camera keeps the settings it runs with, and the Camera
  tab shows the problem until the file is fixed.

### The camera's own controls

`controls` holds the camera's own settings (brightness, exposure, white balance and the others the camera offers) as
`key=value` pairs separated by `;` (a `,` works too), each value a whole number, each key once. A list that breaks
these rules is replaced as a whole by the default, with a warning.

- **The keys** are the camera's control names in lower case, with every run of other characters made one `_`:
  "Exposure Time, Absolute" is `exposure_time_absolute`. The Camera tab shows every control the camera reports, by
  name.
- **When.** The server applies the list at every opening of the camera and whenever the list changes. It sets the
  automatic modes first (the keys that start with `auto_` or end in `_automatic`, `_auto` or `_automatic_continuous`),
  then the other controls, because a camera ignores a manual value while its automatic mode is on.
- **Every control not in the list goes back to the camera's own default** (each writable integer, on / off or menu
  control that the camera does not ignore at that moment). A camera keeps a value until it loses power, so without this
  a control taken out of the list would stay where it was.
- **A control the camera ignores now** (its automatic mode is on) is kept, and takes effect once that mode is off. The
  Camera tab notes it: *`key`: not used while its automatic mode is on (kept for when it is off)*.
- **A control this camera does not have**, or a value it refuses, is listed as a problem in the Camera tab and in
  `logs/camera.log`; the other controls are still applied.

The default, `exposure_dynamic_framerate=0`, turns the camera's dynamic frame rate off. With it on, the camera lowers
its frame rate in the dark (to 16.6 frames per second on the MSG camera), and a recording must not change its rate
without notice. The shipped file also sets `white_balance_temperature=4240`, which the camera uses only while its
automatic white balance is off.

The camera server itself reads two controls, for the header and the calibration:

| Key | What the server takes from it |
|---|---|
| `auto_exposure` | `1` is manual exposure; any other value is automatic exposure (header flag 4, `exposure_us` 0). |
| `exposure_time_absolute` | At manual exposure, the exposure in units of 100 µs: `exposure_us` = value x 100. |

When neither can be read, the exposure kind is not known and no frame is calibrated.

!!! note "Keep automatic exposure for recording"
    At a fixed exposure the MSG camera drops its gain: a fixed exposure short enough for 30 frames per second gives a
    black picture under ordinary room light. Automatic exposure is the default, and the shipped calibration is for
    automatic exposure only.

### The gripper XML `<camera>`

Each gripper's XML in `grippers/` may declare the camera it carries. Every MSG variant has:

```xml
<camera usb_id="0bda:5844" frame="msg_camera_optical_frame" timing_mode="1280x720@30" timing_readout_us="30230" timing_auto_us="795.2" timing_run="led_20261125_155006"/>
```

| Attribute | Meaning |
|---|---|
| `usb_id` | The camera's USB id, `vvvv:pppp` (upper or lower case). With `device="auto"` the server opens the camera with this id. A gripper without a `<camera>` element, or without `usb_id`, has no camera. |
| `frame` | The camera's optical frame in the [PAR6 description package](../../simulation/description-package.md) (`msg_camera_optical_frame` in `par6_msg.urdf`). The camera server does not read it. |
| `timing_mode` | The camera mode the calibration was measured in, written `WIDTHxHEIGHT@FPS`, such as `1280x720@30`. In any other mode the frames are not calibrated. |
| `timing_auto_us` | Under automatic exposure: µs from the camera's own frame time to the image's moment. Written by `api_tests/81_camera_led_timing.py --apply`. |
| `timing_offset_us` | At a fixed exposure: µs from the camera's frame time to the image's moment at an `exposure_time_absolute` of 0. Not in the shipped files. |
| `timing_us_per_unit` | At a fixed exposure: how many µs the offset changes per unit of `exposure_time_absolute`. A fixed exposure is calibrated only with both values: offset = `timing_offset_us` + `timing_us_per_unit` x `exposure_time_absolute`. Not in the shipped files. |
| `timing_readout_us` | The rolling shutter: µs from reading the top row to reading the bottom row. Not applied to the frame times; for a program that wants a row's own moment ([Frame times](#frame-times)). |
| `timing_run` | The measurement the calibration came from: its folder under the runtime's `temp_data/camera_timing/`. For reference only. |

The server reads only the active gripper's XML (`config/system.xml` `<active_gripper>`), once a second. A change of the
`timing_*` attributes alone is taken without reopening the camera; a change of any other attribute opens the camera
again. A gripper XML that does not parse leaves the camera as it is until the file is fixed.

To use another camera, declare its USB id in the gripper's XML, or set `device` in `config/system.xml`. A camera that is
not the active gripper's own (by USB id) streams normally, but its frames are never calibrated.

The robot's user must be in the Linux group `video` to open the camera; `scripts/setup_system.sh` adds it
([Step 4: The service](../../rcb/05-software-setup/step-4-service.md)). Without it the camera is not found: the Camera
tab shows *No camera* (*no camera with USB id ... plugged in*), or, with `device` set to a path, *Camera error* with
*Permission denied*.

## The camera's checks

Two scripts in the runtime's `api_tests/` measure the camera's timing on the robot:

- `api_tests/80_camera_timing.py`, the arm check. It swings the wrist a few degrees while the robot records its joints
  and every frame, and measures how far the picture trails the joint data (the arm's own lag between the motors'
  encoders and the wrist) and the camera's rolling-shutter readout; it also checks each frame's tick against the
  recording. **It moves the arm.**
- `api_tests/81_camera_led_timing.py`, the LED check. An LED on one of the control box's isolated outputs, in the
  camera's view, is switched about a hundred times at random moments; from the rows where its light changes, the check
  measures the readout and, under automatic exposure (`--auto`), the image's moment, which its `--apply` writes into
  the gripper XMLs as `timing_auto_us`. **Nothing moves, but it needs that LED**, and it refuses to run while the arm
  is enabled.
