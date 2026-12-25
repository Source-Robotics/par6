---
status: new
---

# Motion settings commands

The settings every queued move uses unless the move passes its own: the speed, the motion profile, blending, the
inverse kinematics engine, and when a move counts as complete.

All of them:

- **Set a default for this robot, not for one move.** A move's own setting, passed as a keyword argument, wins for
  that move. Every setting is on the [Per-move settings](../per-move-settings.md) page.
- **Last until changed,** for every client, and go back to their start values when control passes to another client or is released (and when the robot software restarts). `get_motion_settings()` reads them.

These settings act on moves queued after them. To slow down a program that is already running, the move in
progress included, use `set_speed_override()`, one of the [robot control commands](../robot-control/index.md).

<!-- command-overview: motion_settings -->
