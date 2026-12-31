---
status: new
---

# Jogging commands

The commands that move one joint, or the tool along one axis, on request, as a teach pendant's jog buttons do, and
the settings for how a jog speeds up and brakes.

- **JOG mode first:** `enter_jog_mode()`. A joint moves while `jog()` asks for it and stops at `jog_stop()` or at a
  limit, where it brakes by itself.
- **Joints are counted from 1** in `jog()`, as everywhere in the API: `1` is J1, `6` is J6 (`0` is refused).
- **The tool in a straight line:** `jog_cartesian()` moves the tool's centre point along X, Y or Z, or turns the tool
  about one of them in place, in the base frame or the tool's own frame, until `jog_stop()`. The robot checks the
  line ahead and brakes by itself at a joint limit, before the arm comes too close to itself, and near a
  singularity. It needs a homed arm.

<!-- command-overview: jogging -->
