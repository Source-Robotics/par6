---
status: draft
---

# Telemetry stream

Every control tick, 250 times a second on PAR6, the robot's control loop builds one packet with the values of its
active **recipe** and sends the same bytes to every receiver: the UDP telemetry, a program on the recorder link, and
the PC paired in a real-time stream. The recipe decides which values a packet carries; the **format** decides how they
are written: text, or binary (the default). This page covers the receivers, both formats, the recipes, and how to read
the packets. The values themselves, tag by tag, are in [Telemetry tags](../references/telemetry-tags.md).

## Who receives the packets

| Receiver | Transport | Packets | Can lose one |
|---|---|---|---|
| The UDP telemetry | UDP, from the robot's port 30030 to port 30003 of the telemetry destination | every tick | yes |
| The recorder link | TCP, a program connected to the robot's port 30004; one at a time | every tick while connected | no |
| The PC paired in RTI or SOFT_RTI mode | UDP to port 30002 of the paired PC, or the SOFT_RTI stream over TCP | every tick; in SOFT_RTI, the rate set by [`rti_set_state_rate()`](../commands/real-time-interface/rti_set_state_rate.md) | over UDP, yes |

All of them get the same packet in the same format: one recipe and one format for the whole robot. The packets come
from the control loop, in every mode, from its start; while it does not run, nothing is sent.

### The UDP telemetry

The robot sends every tick's packet over UDP to port 30003 of its **telemetry destination**. As shipped, that is
the robot itself (`127.0.0.1`): no packet leaves the robot until a program asks for them.

**A program on a PC asks for the packets** with
[`subscribe_telemetry()`](../commands/diagnostics/subscribe_telemetry.md). The robot then sends them to that PC, at
the address the program's connection comes from, for as long as the program is connected:

```python
address = robot.subscribe_telemetry()      # the packets now come to this PC's UDP port 30003
...
robot.unsubscribe_telemetry()              # back to the destination the robot started with
```

- The packets follow the connection. After `unsubscribe_telemetry()`, a disconnect or a lost connection (the robot
  notices within about 11 s), they go back to the destination the robot started with.
- No control of the robot is needed, and no other device gets a packet.
- One reader at a time: while another connected program has the packets, the call is refused (`REJECTED`) and the
  message names that program. A second program reads [the recorder link](#the-recorder-link) instead.
- [`TelemetryClient(robot_ip, transport="udp")`](#telemetryclient) and `tools/show_packets.py --udp` ask
  by themselves when they connect, and give the packets back when they close.

`config/system.xml` sets the destination the robot starts with, read each time the robot software starts:

```xml
<telemetry format="binary" destination="127.0.0.1"/>
```

| Attribute | Values | Default |
|---|---|---|
| `format` | `binary` or `text` (see [The two formats](#the-two-formats)) | `binary` |
| `destination` | an IPv4 address such as `192.168.0.42`, or `broadcast` | `127.0.0.1` |

A value the robot cannot use is replaced by its default, with a warning in the robot's log; a missing element or
attribute gives the default. After editing the file, restart the robot software
(`sudo systemctl restart autorun.service`, then home the arm again).

[`set_telemetry_destination()`](../commands/diagnostics/set_telemetry_destination.md), from the program that has
control of the robot, sends the packets to any address until the robot software restarts. It ends a reader's
subscription:

```python
robot.set_telemetry_destination("192.168.0.42")    # only this PC
```

It takes an IPv4 address or `"broadcast"`; a host name, `0.0.0.0` or an IPv6 address is refused (`BAD_ARGS`). The
port, 30003, is fixed. A UDP packet can be lost on the way, and when the robot's send buffer is full (a slow Wi-Fi
link), that tick's packet is dropped rather than delayed.

!!! warning "Broadcast can take a Wi-Fi network down"
    `broadcast` (`255.255.255.255`) sends 250 packets a second to every device on the robot's network. A Wi-Fi router
    repeats each of them at its slowest rate, which can fill a 2.4 GHz channel: the devices on that network lose
    their connection for as long as the robot sends. Choose `broadcast` only on a wired network with no Wi-Fi on it.
    The robot's log warns when the destination is `broadcast`, a subnet's broadcast address or a multicast group.
    Up to runtime 4.2.0, `broadcast` was the default.

### The recorder link

A program that must not miss a tick, such as a recorder of training data, connects over TCP to the robot's port
30004. From then on it gets every tick's packet on that connection, each preceded by its length: 4 bytes, an unsigned
big-endian number, then the packet. The SOFT_RTI stream over TCP frames its packets the same way.

- **One connection at a time.** The robot looks for a new connection every 25 ticks (0.1 s). While one program is
  connected, the robot accepts any other connection and closes it at once.
- **Nothing is lost while connected.** A program that stops reading for seconds is disconnected instead: once 2 MB
  are waiting on top of the system's own send buffer, the robot closes the connection and counts it in the status
  field `telemetry` (`tcp_drops`). The program connects again; the ticks it missed show as a gap in `tick`.
- **The arm is never affected.** The link carries no commands, and the control loop never waits for a slow or stuck
  reader.
- The UDP telemetry goes on while a program is connected, and the recorder link does not depend on the telemetry
  destination.

The recorder, `python -m robotclient.recording`, reads the robot over this link (see
[Recording training data](../../simulation/ai/recording.md)).

!!! warning "No address check"
    The robot accepts a recorder link from any address that reaches port 30004, and the UDP telemetry goes to whoever
    the destination names. Both show the arm's state to anyone on the network: run the robot on an isolated network
    ([Step 5: Network](../../rcb/05-software-setup/step-5-network.md)).

### The state packets of a real-time stream

In RTI and SOFT_RTI mode the PC paired by [`rti_connect()`](../commands/real-time-interface/rti_connect.md) gets the
same packet as its **state packet**: over UDP to its port 30002, or, for a SOFT_RTI stream over TCP, on that connection
with a 4-byte length before each packet. In RTI mode it comes every tick; in SOFT_RTI every tick unless
[`rti_set_state_rate()`](../commands/real-time-interface/rti_set_state_rate.md) lowers the rate.
[`RTIClient`](../commands/real-time-interface/RTIClient.md) reads both formats. More in
[State packet and recipes](../../rti/state-packet.md) and [UDP or TCP](../../rti/soft/transport.md).

## The two formats

| Format | A packet | Values | Use it for |
|---|---|---|---|
| `binary` (the default) | a 16-byte header, a map naming each tag and its number of values, then the values | exact 8-byte floats | everything, unless a program reads the text itself |
| `text` | `tag:value,value,...` | decimal text, rounded to the recipe's decimals | a program with its own text parser |

Both carry the same tags. Binary costs the control loop a few microseconds a tick, whatever the recipe. Text costs
more with every value: the `record` recipe as text costs the loop about 0.5 ms a tick more than as binary, measured on
the arm.

### Text

```text
j_p:0.00,-1.83,2.88,0.00,-0.52,3.14,tick:184211
```

- Values are separated by commas. Only the first value of a tag carries its name and a colon (`j_p:0.00`); the values
  after it without a colon belong to the same tag.
- Numbers are decimal text with the recipe's number of decimals (`precision` in the recipe, else the tag's default in
  [Telemetry tags](../references/telemetry-tags.md)). A value the robot does not have is written `nan`, and a tag with
  no value at all can be left out of the packet.
- `mode` is the mode's name, such as `mode:IDLE`.
- The tags come grouped by where the robot reads them, not in the recipe's order. Look a value up by its tag, never
  by its position.

### Binary (format 2)

Every number in the packet is little-endian.

| Offset | Size | Type | Field | Value |
|---|---|---|---|---|
| 0 | 4 | bytes | magic | `RCBT` |
| 4 | 2 | unsigned integer | format | `2` |
| 6 | 2 | unsigned integer | values_at | the byte offset of the first value; a multiple of 8 |
| 8 | 4 | unsigned integer | count | the number of values |
| 12 | 4 | unsigned integer | reserved | `0` |
| 16 | values_at − 16 | ASCII text | map | each tag and its number of values, padded with spaces up to values_at |
| values_at | 8 × count | 64-bit floats | values | every value, in the map's order |

The **map** lists the recipe's tags in the values' order as `tag:n`, separated by commas, where `n` is the tag's number
of values. The tag `mode` adds the list of modes: `mode:1:BOOTING|IDLE|...`; its one value is the mode's index in that
list, counted from 0, or −1 when the mode is not known. The `standard` recipe's map:

```text
j_p:6,j_s:6,j_err:6,tick:1,TCP_p:6,rti_seq:1,rti_state:1,mode:1:BOOTING|IDLE|ACTIVE_ERROR|HOMING|JOG|RTI|SOFT_RTI|EXEC|HAND_GUIDING|IMPEDANCE|SAFETY_STOP|FLASHING,period_ms:1
```

Every packet carries its map, so a single packet can be read alone, and a reader sees a recipe change in the very
packet that brings it. Every tag of the recipe is in every packet. A value the robot does not have, such as the
gripper's on an arm without one, is NaN. Whole numbers (`tick`, error flags, raw drive values) are exact.

The `minimal` recipe's packet, 88 bytes: the header `52 43 42 54 02 00 20 00 07 00 00 00 00 00 00 00` (`RCBT`,
format 2, values at byte 32, 7 values), the map `j_p:6,tick:1` padded with 4 spaces, then the six joint positions and
the tick, 8 bytes each.

The values are copied from the control loop's trace, the row of values it keeps in memory for every tick. Some values
change seldom and are refreshed in that row one fifth at a time: the drives' temperatures, voltages, error flags and
calibration flags (the joints' and the gripper's), the gripper's own error and calibration flags, the drives' gains and
limits, and the control board's readings. In a binary packet they can be up to 4 ticks older than the packet.

### Telling them apart

A binary packet starts with the 4 bytes `RCBT`. A text packet starts with a tag's name, which never begins with
them. [`decode_packet()`](#decode_packet) looks at these bytes and reads either.

### Choosing the format

[`set_telemetry_format()`](../commands/diagnostics/set_telemetry_format.md) switches every packet the robot sends from
the next tick on, until the robot software restarts; `config/system.xml` `<telemetry format=...>` sets the start
value:

```python
robot.set_telemetry_format("text")      # or "binary"
```

Any other value is refused (`BAD_ARGS`). The status field `telemetry` shows the format in use.

`set_telemetry_format()`, `set_telemetry_destination()`, `set_recipe()` and `reload_recipes()` need control of the
robot: the client takes it with the call, and the robot refuses the call while another client holds it
([Who is in control](../02-basic-theory/control-ownership.md)). The format and the recipe change the packets of every
receiver, the paired PC's included.

### Format numbers and older clients

The robot reports its telemetry format in the status field `protocols` (`"telemetry": 2`) and in
[`get_versions()`](../commands/status/get_versions.md). Format 2 means the robot sends text or binary packets; a
robot of format 1, with older robot software, sends text only.

| Client | Robot of format 1 | Robot of format 2 |
|---|---|---|
| `robotclient` of format 2 | works: it reads the text | works: it reads both formats |
| `robotclient` of format 1 | works | `RTIClient.connect()` raises `VersionMismatch`, whatever format the robot is set to |

Use the `robotclient` that comes with the robot's software. A program that parses the packets' text itself keeps
working once the robot is set to text; [`decode_packet()`](#decode_packet) reads both.

## Recipes

A recipe is an XML file in the `data_recipe/` folder of the robot software that names the tags a packet carries:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<recipe name="my_recipe">
    <field tag="j_p" precision="5"/>
    <field tag="j_t"/>
    <field tag="tick"/>
</recipe>
```

| Element or attribute | Meaning |
|---|---|
| `<recipe name>` | The recipe's name. Name the file after it (`my_recipe.xml`), in lower case: the command executor checks a name against the file names, the control loop against the names in the files. |
| `<recipe schema>` | Optional: the file's format, `1`. A file of a newer format, or whose `schema` is not a whole number from 1, is skipped, with a line in the robot's log. |
| `<field tag>` | One tag ([Telemetry tags](../references/telemetry-tags.md)), in the order the binary map lists them. An unknown tag is skipped, with a line in the robot's log. |
| `<field precision>` | Optional: the number of decimals in a text packet; without it, the tag's default. Binary values are always exact. |

A recipe without a single valid tag is skipped. When the robot has no recipe of the active name (no usable file in the
folder at the start, or the active recipe's file removed and the recipes reloaded), its packets carry only the joint
positions and the tick, while the status field `recipe` still names the recipe.

[`set_recipe(name)`](../commands/diagnostics/set_recipe.md) chooses the recipe; the robot switches on its next tick.
Each start of the control loop sets `standard`. A file added or edited while the robot runs needs
[`reload_recipes()`](../commands/diagnostics/reload_recipes.md) first. The status fields `recipe` and `recipes` name the
recipe in use and the recipe files on the robot.

```python
robot.reload_recipes()          # after adding data_recipe/my_recipe.xml
robot.set_recipe("my_recipe")
```

### The shipped recipes

The number after a tag is its number of decimals in a text packet, where the recipe sets one.

| Recipe | Tags | For |
|---|---|---|
| `standard` | `j_p` 3, `j_s` 2, `j_err`, `tick`, `TCP_p` 4, `rti_seq`, `rti_state`, `mode`, `period_ms` 3 | the default: monitoring, and a real-time stream's state |
| `minimal` | `j_p` 2, `tick` | the smallest packet |
| `commanded` | `j_p` 4, `j_pc` 4, `j_pt` 4, `TCP_p` 4, `TCP_p_c` 4, `TCP_p_t` 4, `tick` | measured, commanded and target positions |
| `diagnostics` | `j_err`, `tick`, `exec_t` 6, `timestamp` 6, `t_ext` 3, `g_err`, `rti_seq`, `rti_ok` 3, `rti_miss`, `rti_state`, `mode`, `period_ms` 3 | errors, the loop's timing, external torques, the real-time link's quality |
| `full` | `j_p` 4, `j_s` 3, `j_t` 3, `j_a` 3, `j_err`, `tick`, `exec_t` 6, `TCP_p` 4, `TCP_s` 3, `t_ext` 3, `TCP_f_ext` 3, `g_p` 3, `g_c` 2, `g_err` | joints, tool and gripper in one packet |
| `record` | every tag but the drives' gains and limits (`m_KPP` to `m_vel_lim`, `g_KPP` to `g_vel_lim`): 112 tags | recording training data, in the binary format |
| `tracking` | `j_p` 5, `j_pc` 5, `j_s` 4, `j_sc` 4, `j_ac` 3, `j_t` 3, `j_tc` 3, `j_t_inertia` 3, `j_t_coriolis` 3, `j_pt` 5, `tick`, `mode` | how closely each joint follows its commanded motion |
| `can_gaps` | `j_p` 5, `j_pc` 5, `j_s` 4, `j_t` 3, `m_p`, `timestamp` 6, `exec_t` 6, `period_ms` 3, `can_read_t` 6, `tick`, `mode` | the robot's own test of missed drive replies |
| `external_test` | `j_p` 4, `j_t` 4, `tick`, `rti_seq`, `rti_state`, `mode`, `period_ms` 3 | the robot's own tests run from another PC |
| `friction_id` | `j_p` 5, `j_s` 4, `j_t` 4, `j_tc` 4, `m_temp` 1, `tick`, `mode` | the robot's own friction measurement |
| `haptic_wall` | `TCP_p` 5, `TCP_s` 4, `j_p` 5, `j_s` 4, `j_t` 4, `j_tc` 4, `tick`, `mode` | the robot's own test of the virtual walls |
| `monitor_baseline` | `j_p` 5, `j_pc` 5, `j_s` 4, `j_s_f` 4, `j_sc` 4, `TCP_s` 4, `TCP_s_f` 4, `m_temp` 1, `tick`, `mode` | the robot's own measurement of normal values for the safety monitor |

The `record` recipe's gains and limits change only when they are set, so a recorder saves them once per recording.
The recorder (`python -m robotclient.recording`) sets `record` while it runs and sets the earlier recipe again when it
ends.

## Reading packets in Python

### decode_packet()

```python
from robotclient import decode_packet       # also robotclient.telemetry.decode_packet

state = decode_packet(packet)
```

`packet` is one packet as received: `bytes` (text or binary) or `str` (text). It returns a `dict`, tag to value:

- a tag with one value: a `float` (`state["tick"]` is `184211.0`);
- a tag with several values, such as the joints or a pose: a `list` of `float`;
- `mode`: the mode's name, such as `"IDLE"`; `""` for a binary packet whose mode is not known.

The dictionary is the same for both formats, except that text values are rounded to the recipe's decimals, binary
values are exact, and a binary packet has every tag of the recipe (NaN for a value the robot does not have).
`robotclient.rti_client.parse_state_packet()` does the same.

| Error | When |
|---|---|
| `ValueError` | A binary packet shorter than 16 bytes, of a format other than 2, shorter than its header says (cut), or whose map names another number of values than its header. A damaged map can also raise `ValueError`. |
| `IndexError` | A binary packet whose map has an entry without a colon. |

A text packet never raises: bytes that are not UTF-8 are replaced, and a value that is not a number stays text.

The same module has the parts it is built from:

| Name | What it is |
|---|---|
| `is_binary(packet)` | `True` when `packet` (bytes) starts with `RCBT` |
| `decode_binary(packet)` | `decode_packet()` for a binary packet; the same errors |
| `parse_text(text)` | `decode_packet()` for a text packet (`str`) |
| `MAGIC` | `b"RCBT"` |
| `FORMAT_TEXT`, `FORMAT_BINARY` | `1`, `2` |
| `TELEMETRY_TCP_PORT`, `TELEMETRY_UDP_PORT` | `30004`, `30003` |

Reading the UDP telemetry with a plain socket:

```python
import socket
from robotclient import decode_packet

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
sock.bind(("", 30003))                       # this PC's telemetry port
data, address = sock.recvfrom(65535)         # room for the biggest packet
state = decode_packet(data)
print(int(state["tick"]), state["j_p"])
```

### TelemetryClient

`TelemetryClient` receives the packets for you, over the recorder link or the UDP telemetry:

```python
from robotclient import TelemetryClient

with TelemetryClient("192.168.0.84") as tel:     # the recorder link: every tick
    for _ in range(250):                         # one second
        state = tel.read()
        print(int(state["tick"]), state["j_p"])
```

`TelemetryClient(robot_ip, transport="tcp", port=None, timeout=5.0)`:

| Argument | Default | Meaning |
|---|---|---|
| `robot_ip` | | The robot's address. Over UDP, packets from any other address are ignored. |
| `transport` | `"tcp"` | `"tcp"`: connect to the robot's recorder link, every tick, none lost. `"udp"`: ask the robot for its UDP telemetry and listen to it on this PC (see `subscribe`). Anything else raises `ValueError`. |
| `port` | `None` | The port: `None` is 30004 for TCP, 30003 for UDP. |
| `timeout` | `5.0` | Seconds `connect()` waits for the robot (TCP). |
| `subscribe` | `True` | UDP only. `True`: `connect()` asks the robot for the packets ([`subscribe_telemetry()`](../commands/diagnostics/subscribe_telemetry.md), over a command connection of the reader's own) and `close()` gives them back; while another program has them, `connect()` raises `CommandRejected`. `False`: only listen, for a robot whose telemetry destination is this PC already. |
| `command_port` | `29000` | The robot's command port, used to ask for the packets. |

| Method | What it does | Raises |
|---|---|---|
| `connect()` | Connects (TCP), or listens on the UDP port on every interface of this PC (UDP). Returns the client. `with TelemetryClient(...) as tel:` calls it, and `close()` at the end. | `OSError`: the robot refused or did not answer (TCP); the UDP port is in use on this PC |
| `read_raw(timeout=1.0)` | The next packet as the robot sent it, `bytes`: what a recorder stores. `timeout` in seconds; `None` waits for ever. | `TimeoutError` (`socket.timeout`): no packet within `timeout`. `ConnectionError`: the robot closed the connection, or a length over 1 MB says the stream is out of step. `RuntimeError`: not connected |
| `read(timeout=1.0)` | The next packet, decoded by `decode_packet()`. | as `read_raw()`, and `decode_packet()`'s errors |
| `close()` | Closes the connection or the socket. Safe to call twice. | |

Its attributes: `packets` (packets received), `bytes` (bytes received, the TCP lengths included), and `robot_ip`,
`transport`, `port`, `timeout` as given.

A second program on the recorder link is disconnected by the robot within 0.1 s: its `read()` raises
`ConnectionError`. While a recorder is connected, read the UDP telemetry instead (`transport="udp"`).

## Seeing the packets: tools/show_packets.py

`tools/show_packets.py` prints the robot's packets as they arrive, text or binary, as one line per tag. Run it from
the robot software's folder, on the robot or on a PC with a copy of it:

```bash
python3 tools/show_packets.py 192.168.0.84                                # one packet a second, every tag
python3 tools/show_packets.py 192.168.0.84 --tags j_p,g_p,tick --every 0.1
python3 tools/show_packets.py 192.168.0.84 --udp --count 5
python3 tools/show_packets.py 127.0.0.1 --raw                             # on the robot itself, with the bytes
```

| Option | Default | Meaning |
|---|---|---|
| `robot` | | The robot's IP address (required). |
| `--udp` | off | Listen to the UDP telemetry on this PC's port 30003 instead of connecting to the recorder link, TCP 30004. The tool asks the robot for the packets when it starts and gives them back when it ends. |
| `--tags TAGS` | every tag | The tags to show, separated by commas. |
| `--every EVERY` | `1` | Seconds between the packets shown; the packets in between are read and skipped. |
| `--count COUNT` | `0` | Stop after this many packets shown; `0` runs until Ctrl-C. |
| `--raw` | off | Also print the packet's first 256 bytes. |

```text
--- binary packet, 424 bytes, 9 tags
           j_p: 0, -1.8326, 2.8798, 0, -0.5236, 3.1416
           j_s: 0, 0, 0, 0, 0, 0
         j_err: 0, 0, 0, 0, 0, 0
          tick: 184211
         TCP_p: 0.265, 0, 0.305, 3.1416, 0, 0
       rti_seq: 0
     rti_state: 0
          mode: IDLE
     period_ms: 4.001
```

It ends with exit code 0 after `--count` packets or on Ctrl-C, and with 1, the reason printed, when it cannot connect
or listen, when no packet comes for 3 s, or when the robot closes the connection. Without `--udp` it uses the recorder
link: while a recorder is connected, use `--udp`.

## The status field `telemetry`

[`latest_status()`](../commands/status/latest_status.md)`["telemetry"]` says how the robot sends its packets. The
robot sends a new status when a value in it changes, such as a recorder connecting.

| Key | Meaning | Values |
|---|---|---|
| `format` | The packet format in use. | `"binary"`, `"text"` |
| `destination` | The UDP telemetry's destination. | an IPv4 address: `"127.0.0.1"` as shipped (the robot itself); `"255.255.255.255"` for broadcast |
| `port` | The UDP telemetry's port. | `30003` |
| `tcp_port` | The recorder link's TCP port. | `30004` |
| `tcp_peer` | The program on the recorder link. | `"ip:port"`, or `""` when none |
| `tcp_drops` | Recorder links the robot closed because the program stopped reading, since the control loop started. | whole number |

```python
print(robot.latest_status()["telemetry"])
```

```text
{'format': 'binary', 'destination': '127.0.0.1', 'port': 30003, 'tcp_port': 30004, 'tcp_peer': '', 'tcp_drops': 0}
```

It is `{}` until the control loop has started. Every other status field is in
[Status fields](../references/status-fields.md).

## Packet size

A binary packet is 16 bytes of header, the map (padded to a multiple of 8 bytes), and 8 bytes per value. On a
six-joint arm the `minimal` recipe's packet is 88 bytes, `standard`'s 424 and `record`'s about 4.4 KB. A text packet's
size depends on the values and their decimals.

- `RTIClient` and `TelemetryClient` receive datagrams of up to 64 KB, so no packet arrives cut. A program of your own
  that receives over UDP needs a buffer of the same size (`recvfrom(65535)`): with a smaller one, a bigger packet
  arrives cut.
- A datagram bigger than the network's packet size, 1500 bytes on most networks, travels in several pieces, and
  losing one piece loses the whole packet. For a big recipe over Wi-Fi, use the recorder link.

## See also

[`set_recipe()`](../commands/diagnostics/set_recipe.md), [`reload_recipes()`](../commands/diagnostics/reload_recipes.md),
[`set_telemetry_format()`](../commands/diagnostics/set_telemetry_format.md),
[`set_telemetry_destination()`](../commands/diagnostics/set_telemetry_destination.md),
[`capture_telemetry()`](../commands/diagnostics/capture_telemetry.md) (records the control loop's values into a file
on the robot), [`latest_status()`](../commands/status/latest_status.md),
[`RTIClient`](../commands/real-time-interface/RTIClient.md), [Telemetry tags](../references/telemetry-tags.md),
[Status fields](../references/status-fields.md), [Step 5: Network](../../rcb/05-software-setup/step-5-network.md)
