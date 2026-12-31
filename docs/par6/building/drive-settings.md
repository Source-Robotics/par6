---
status: new
---

# The drives' own settings

Most of what a joint's drive needs, the robot sends at every start: gains, limits, the watchdog time. Three settings
are different: **each drive keeps them itself**, saved in its own memory, and the robot only checks that they are
there. A new drive starts without them. Set them once on an arm you have built, and again on any joint whose drive you
replace.

They need drive firmware 112 or newer.

| Setting | Drive parameter | What it does | PAR6 |
|---|---|---|---|
| Anti-windup of the speed loop | 105 | A joint pushed off its held position no longer swings past that position when it is let go. | 1 (on) on every joint |
| A d current that follows the load | 104 | Keeps a motor from losing its grip at high torque. In mA per A of torque current, 0 = off. | 200 on J5, 0 on the others |
| The motor angle and the encoder table | 61 and 102 | A drive's angle sensor is a little wrong; the stored motor angle and a table of 128 corrections, both measured on the assembled arm, make the motor run at full strength and smoothly. | calibrated per joint |

!!! note "The drive's own speed limit is no longer one of them"
    Each drive has a speed limit of its own for torque and PD modes (parameter 101): above it the drive itself holds
    the joint back, before the robot's overspeed check has to stop the arm. Since runtime 5.4 the robot sends it, so
    there is nothing to set and nothing to save in the drive: 1.1 times each joint's top speed at every start
    (`<drive_pd_speed_limit>` in the robot's XML file), and 2 times while the arm is in freedrive
    (`<drive_freedrive_speed_limit>`), so a joint can be moved faster by hand. The robot reads each change back; a
    drive that still holds another value after three tries shows `GAINS_MISMATCH_WARNING`.

## How the robot checks them

About 12 seconds after the robot software starts, the robot reads every drive and compares these settings with what
the robot's XML file expects (`<drive_anti_windup>`, `<drive_load_d_current>` and `<drive_encoder_table>`, per
joint). It never writes them. A joint whose drive holds another value shows the warning
`J<n>:DRIVE_SETTING_WARNING`, and `logs/RTI.log` names each value. The dashboard's **PID Config** tab marks the same
values in red, in the card "What else shapes a joint's loops".

The warning stops nothing: the arm runs, but that joint may swing after a push, run rougher, or lose its grip under
load. The motor angle has a check of its own: a drive that later holds another value than its calibration saved
shows `MOTOR_ANGLE_CHANGED_WARNING` at start.

## Setting them

**Prerequisites**

- [The first-run check](first-run-check.md) passed, and the arm is homed.
- Nothing in the gripper, and free space around the arm: the motor calibration turns each joint.
- The robot software has run for at least 30 seconds, so its own check of the drives is over.

### 1. The two values

Keep the arm **disabled**. In the dashboard's **Drive parameters** tab, under **Change a value**:

| Drive | Parameter 105 | Parameter 104 |
|---|---|---|
| J1 | 1 | leave at 0 |
| J2 | 1 | leave at 0 |
| J3 | 1 | leave at 0 |
| J4 | 1 | leave at 0 |
| J5 | 1 | 200 |
| J6 | 1 | leave at 0 |

For each joint:

1. Choose the drive and the parameter, type the value and press **Write to drive**. Do this for each value in the
   joint's row.
2. Press **Save this drive to its flash…** and confirm. Without this, the drive forgets the values when the power
   goes off.

The gripper's drive needs none of them.

### 2. The motor angle and the encoder table

!!! danger "Danger"
    Each joint turns by itself during its calibration. The robot checks that the arm stays above the surface it
    stands on, but it does not know about other objects or people near it. Keep the arm's reach clear and a hand on
    the E-stop.

Enable the arm. In the **Mastering** tab, in the **Motor angle** card, do this for J1 to J6, one joint at a time:

1. Press **Calibrate…**, read which way the joint will move, and press **Start**. It takes 1 to 3 minutes. If it
   offers **Save to the drive**, press it.
2. Enable the arm again and press **Table…**. It takes about 2 minutes. If it offers **Save to the drive**, press
   it. While the table is being written to the drive, **Enable** is refused: enable the arm once the write has ended.

When a joint is already good, there is nothing to save.

### 3. Restart and check

Park the arm, disable it and restart the robot software:

```bash
sudo systemctl restart autorun.service
```

Home the arm.

!!! success "Check"
    No joint shows `DRIVE_SETTING_WARNING`. If one still does, `logs/RTI.log` names the value that is missing.

## After replacing a drive

Do the same for that one joint: its row of the two values, saved to the drive, then its motor angle and its
table, then the restart.

## What's next

[Joint calibration at the screws](../08-maintenance/calibration.md) measures this arm's own home offsets.
