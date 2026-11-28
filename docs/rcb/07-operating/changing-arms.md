---
status: new
---

# Changing arms

One control box can run several PAR6 arms, one at a time. It recognises each arm by the board ids of its six joint drives and keeps, per arm, where each joint always homes (the homing check) and the arm's own home offsets ([joint calibration](../../par6/08-maintenance/calibration.md)). System Info, **Arms (homing)**, lists the arms it knows, with their names and IDs.

When you plug in another arm, the runtime must be restarted: it reads each drive's torque constant and runs its start-up checks (the firmware, the drive type, the settings it sent) only when it starts. Arms differ: on three PAR6 arms the J4 torque constant was 0.160, 0.203 and 0.208. With the previous arm's values, gravity compensation, freedrive and the contact and collision estimates would be off by that much. The dashboard sees the new drives and shows a banner with **Restart the runtime…**.

!!! danger "Danger"
    The arm goes limp when it is unplugged, and about 0.1 s after the runtime stops for its restart.

    - Park the arm, or support it, before you unplug it and before you restart the runtime.
    - A new arm's first homing starts from wherever the arm is: clear the space around it, and keep its cables and its rest out of the joints' way.

**Prerequisites**

- Drive firmware 109 or newer on every joint of the arm you plug in. Older firmware reports no board id: the box cannot recognise that arm, its first homing fails as *no known arm*, and it cannot be calibrated. Update the firmware first: see [Drive firmware updates](firmware-update.md).
- The tool on the new arm selected in the configuration ([Selecting the robot, tool and cell](../06-configuring/robot-tool-cell.md)).

## Procedure

1. **Disable** the arm and park it.
2. Unplug the arm, then plug in the other one. Within a few seconds a banner appears above the dashboard's tabs: *A different arm is connected than the one RTI started with: restart the runtime to load it (its torque constants, its start-up checks)*. Drives that have not answered yet are named: *… (J1, J2, J3 not answered yet) …*.
3. Press **Restart the runtime…** on the banner. The dialog *Restart the runtime?* explains what happens; with the arm parked, press **The arm is parked: restart**. The runtime is back within a few seconds and the banner disappears.
4. Press **Clear Errors**, then **Enable**, then home the arm.
5. A new arm is learned over its first three homings. The homing log says *no known arm matches — learning a new one, arm-2 [PAR6-2BF884], 1/3*, then *learning its homing spots, 2/3*, then the arm is known. If a homing lands a joint at another spot than the one before (a joint stopped early on its first homing, for example), the log says *homed differently than before (…) while still learning: learning starts over, 1/3*: this is not an error, the next homings learn it again.
6. Name the arm: System Info, **Arms (homing)**. The name appears in the homing log and in the **Mastering** tab.
7. Calibrate the arm at its screws: [Joint calibration](../../par6/08-maintenance/calibration.md).

An arm the box already knows is recognised by its boards at the restart: its homing check and its calibration apply from its first homing.

## The banner

The dashboard compares, once a second, the board ids the runtime started with with the ids the connected drives report.

| The banner says | What it means |
|---|---|
| *A different arm is connected than the one RTI started with: restart the runtime to load it (its torque constants, its start-up checks)* | Every drive that has answered is another one than at the runtime's start. |
| *J5, J6: a different drive than when RTI started: restart the runtime to load it* | Those drives were replaced; the others are the same. |
| *The drives report board ids now and did not when RTI started (firmware updated since?): restart the runtime to load them* | The drives were updated to firmware 109 or newer while the runtime ran. |

A drive that reconnects is asked for its board id once; if the answer is lost, the runtime asks it again every 2 s while it answers. The banner names the arm once those answers are in.

## Restarting the runtime from the dashboard

**Restart the runtime…** is on the banner and in System Info (card **Runtime**); the Firmware tab has **Restart the runtime after flashing…**, because the runtime re-sends the configuration's settings to a drive only at its start. The restart:

- stops the real-time process and starts it again, through the control box's supervisor (as the front panel menu's *Restart RTI* does); the dashboard and the other services keep running;
- clears homing: home the arm afterwards;
- is refused while the arm is enabled: *Not restarted: the arm is ENABLED: park it (or support it) and Disable it first.*;
- is refused in a simulated run, which has no supervisor: *Not restarted: a simulated run: no supervisor here — stop the simulated run and start it again.*

After **The arm is parked: restart** the dashboard says *Restart requested: RTI stops within ~2 s and is back a few seconds later. Home the arm afterwards.*

## Troubleshooting

| Symptom | What it means | What to do |
|---|---|---|
| No banner after plugging in another arm. | Its drives report no board id (firmware older than 109), or none has answered yet. | Wait a few seconds; check the drives' firmware in the Motor tab and update it. |
| The first homing fails: *it homed where no known arm's J3 homes (closest: …)* | The drives report no board id, so the box compares the arm's homing spots with the arms it knows. | Update the drive firmware. To learn the arm without it: System Info, **Arms (homing)**, **Learn a new arm on the next homing**. |
| The Mastering tab says *No known arm*. | The arm has not homed on this box yet, or its drives report no board id. | Home the arm; update the firmware. |
| *Not restarted: the arm is ENABLED …* | The restart is refused while the arm is enabled. | Park the arm and press **Disable**, then restart. |
