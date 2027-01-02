---
status: new
---

# Joint calibration at the screws

The encoders of a PAR6 sit on its motors, so after every power-up the arm finds its joints by homing: each joint moves to its endstop (J6 to its Hall sensor) and takes that spot as the angle the robot's configuration gives it. Arms are not all built alike: the endstops and the parts around them differ by a fraction of a degree from arm to arm. On the arms measured so far a joint read up to about 1.5° away from its true angle after homing.

Each joint has a **calibration screw** that pins it at a known angle. **Mastering** measures, on one arm, how far each pinned joint reads from that angle and saves the arm's own home offsets. From then on every homing of that arm sets each joint's reference with them. You do it in the dashboard's **Mastering** tab, once per arm: one round of readings and one check homing.

!!! danger "Danger"
    You move the joints by hand with gravity compensation on, and you work inside the arm's reach while it is enabled.

    A joint whose gravity compensation is off, or a fault that disables the arm, lets the arm sink. A screw left in a joint stops that joint early at the next homing.

    - Keep a hand on the arm while you move it, and keep the E-stop within reach.
    - **Take every calibration screw out before every homing.**
    - Never press **Accept as new reference** after a homing failed with screws in: it would store the wrong spot as the arm's reference.

**Prerequisites**

- Drive firmware 109 or newer on every joint. The robot recognises the arm by its drives' board ids, which older firmware does not report; without them the tab says *No known arm* and refuses. See [Changing arms](../../rcb/07-operating/changing-arms.md) for the firmware update.
- The arm homed, with every calibration screw out.
- The tool you work with fitted and selected in the configuration: J5 and J6 are saved per tool, see [Which joints](#which-joints).
- The calibration screws at hand.

## Which joints

| Joint | Pinned at | Saved for |
|---|---|---|
| J1 | 90°, by its screw | the arm |
| J2 | -90°, by its screw | the arm |
| J3 | 180°, by its screw | the arm |
| J4 | 0°, by its screw | the arm |
| J5 | 0°, by its screw | the arm and the tool fitted: J5 homes against the tool |
| J6 | 180°, by its screw or by the gripper's face (see below) | the arm and the tool fitted: J6's homing magnet sits in the tool |

How J6 is pinned depends on the tool. Each tool's configuration file says it, and the **Mastering** tab follows it:

| Tool | J6 is pinned by | J6 then reads |
|---|---|---|
| The bare flange | its screw | 180° |
| The vacuum gripper, the pneumatic gripper | its screw, through the hole in the tool | 180° |
| Every MSG gripper | the gripper's flat face, pressed onto the arm surface J5 homes against | 180° |
| The SSG-48 | not supported yet: J6 homes with the configuration's value | — |

J6's homing magnet sits in the tool and moves with it, so J6 is calibrated against the tool itself. Calibrate it again when you fit another tool. The magnet is glued into the flange or the gripper with its south pole on the glue, so its north pole faces the sensor.

## The tab

The **Mastering** tab has two parts:

- **Home offsets in use** lists every joint's home offset on this arm, the angle its reference is set to when it homes. **Whose** says *yours* (saved on this arm), *yours, typed* (typed with **Edit…**), or *default (robot XML)* / *default (gripper XML)* (the configuration's value). For your values it shows the difference to the default and when it was saved, for example *-0.193° vs default 169.756° · saved 2026-11-28 16:35*. A value saved since the last homing says *from the next homing (the last one used …)*.
    - **Edit…** types a home offset by hand, in degrees, at most 3° from the default.
    - **Default…** puts the joint back to the configuration's value, after a confirmation.
    - **Apply now** applies the values that say *from the next homing* at once, for example a value saved outside IDLE.
    - A new value is applied at once when the robot is in IDLE, else from the next homing. Applied at once, each changed joint must be homed and held still (slower than 2°/s): its angle changes by the difference, at most 3°.
- **Master a joint** measures home offsets: tick the pinned joints, **Read the ticked joints**, **Save…**. Its table shows, per joint, where it is pinned (**Pinned at**), **Live** (its angle minus that, shown only within 5° of it), its **Reading (this homing)** and what **Save would set**.

## Procedure

1. **Home the arm** with every screw out.
2. Enable the arm and switch on gravity compensation (see [Freedrive](../05-operating/freedrive.md)). Open the **Mastering** tab. Its first line names the arm, *Arm: <name> [<ID>] (by its drive boards) · tool: <tool>*; its second line should say *HOMED · IDLE · gravity compensation on*.
3. Move each joint you calibrate by hand until its screw goes in, at the angle in the table above. The **Live** column shows how far each joint is from that angle once it is within 5°; pinned, it reads a fraction of a degree. For J6 with an MSG gripper, see [J6 by the gripper's face](#j6-by-the-grippers-face).
4. Nudge each pinned joint gently both ways and watch its **Live** value. A joint that moves (the screw has play in its hole): hold it in the middle of the play while it is read.
5. Tick the pinned joints and press **Read the ticked joints**. Hold still for the 1 s it takes. The result line says, for each joint, *J1: reads 90.126°, screw 90° → error +0.126°*. Reading a joint again replaces its earlier reading: a reading that looks wrong (the screw not fully in, the joint not held still) is simply read again.
6. Check the table: **Reading (this homing)** shows each joint's reading and when it was taken, **Save would set** the home offset it gives. Only readings from the arm's current homing are shown and saved.
7. Tick the joints and press **Save…**. The dialog lists what each joint will store, for example *J1: 169.516° (-0.240° vs the file's 169.756°) — from the reading at 12:22:59*. Press **Save**. With the robot in IDLE the saved values are applied at once: each joint keeps the spot where it homed and its angle shifts by the difference, so a pinned joint now reads its pinned angle. The result line under it says *Applied now: J1 169.563° (-0.193°)*. Outside IDLE they are used from the next homing.
8. **Check:** take every screw out, home, put the screws in and read again. A value applied at once makes a pinned joint read its pinned angle by construction; only a homing shows that the arm homes to the same spot and that the saved value is right. Each joint should now read its screw angle within about ±0.2°. In **Home offsets in use** every calibrated joint says *yours*. You do not need to save these check readings.

One round of readings, from one homing, is enough; the check homing is what shows the saved values are right.

## J6 by the gripper's face

With an MSG gripper fitted, J6 is pinned by the gripper itself: its flat face, pressed onto the arm surface J5 homes against, puts J6 at 180°. That surface is about 19.5° past J5's soft limit, where J5's freedrive wall would push back. While J6 is ticked in the **Mastering** tab (the tab on screen, the robot in IDLE), the tab keeps J5's freedrive wall switched off, so J5 goes onto the surface freely; gravity compensation still carries it. The line under the joints says *J5's freedrive wall: OFF while J6 is ticked (face reading)*. J5 shows a soft-limit warning while it is there: that is expected.

1. Home the arm with every screw out, enable it and switch on gravity compensation.
2. In the **Mastering** tab tick **J6 (face)**.
3. Turn J5 by hand until the gripper's face touches the arm surface J5 homes against, then press it on until the face lies flat on the surface. J6 turns with it.
4. Keep it pressed and press **Read the ticked joints**. The result line says, for example, *J6: reads 182.760°, face 180° → error +2.760°*.
5. **Save…** as for the screws. To check how well it repeats first, lift the face off, press it on again and read again: each reading replaces the one before, and the **Reading (this homing)** column shows how much they differ.
6. Saving unticks J6, and J5's wall comes back on at once. The tab also unticks J6 after 5 minutes without a reading. The wall comes back as well when you untick J6 yourself, when you leave the tab, when the robot leaves IDLE, and 5 s after the page last asked for it (a closed page).
7. Home again, then calibrate J5 on its screw: see **J6 before J5** below.

A face reading is recorded only with J5 on its homing surface, within 2° of where J5 homes. On one arm, J6 read about +2.8° from 180° with an MSG before it was calibrated.

**J6 before J5.** During homing the robot turns J6 to 180° and then homes J5 against the gripper. A new J6 value changes how the gripper meets the arm, and with it the spot where J5 stops: on one arm, a 2.75° correction of J6 moved J5 by 0.6°. So with a gripper fitted, calibrate J6 first, home, and then calibrate J5. If J5 was calibrated before J6, calibrate J5 again after the next homing. The tab reminds you whenever J6's value changes.

## What the tab does

**A reading.** 20 samples of each ticked joint's position, 0.05 s apart (1 s). A joint whose position spans more than **0.02°** during that second is not recorded. The reading is the mean; its **error** is the reading minus the angle the joint is pinned at (its screw's, or the gripper face's for J6), wrapped into ±180°. With each reading the tab stores the home offset that joint homed with and the offset that would make it read its screw angle (the one it homed with minus the error), and the homing the reading came from.

**Save** stores, for each ticked joint, the offset from its latest reading in the arm's current homing; reading a joint again replaces its earlier reading, and readings from an earlier homing are neither shown nor saved. The saved value is a complete home offset, not a correction, so a later change of the configuration's value does not change what the arm saved. A value more than **3°** from the configuration's value is refused: a pinned joint that far off points at the wrong screw hole, a skipped belt tooth or a slipped coupling.

**At homing** each joint's reference is set with the arm's saved value, and the homing's log line says so: *J1 [CANID 0] reference set: … — mastered for Grey Carbon Arm [PAR6-C28A10] (-0.240 deg vs the file, saved 2026-11-28 12:39:22)*. A saved value that is now more than 3° from the configuration's value (the configuration was changed since) is not used: the homing uses the configuration's value and logs a warning to master that joint again. In **Home offsets in use** that joint then shows the configuration's value, and **Whose** says *default (… XML) — yours not used*: master it again, edit it, or go back to the default. An arm with nothing saved, or whose drives report no board id, homes with the configuration's values.

**Per arm.** The values belong to the arm the drives' board ids name, the same arm the homing check recognises (System Info, **Arms (homing)**). An arm with one drive replaced (five of its six boards) is still that arm and keeps its values; a joint whose mechanics were taken apart (a motor, a belt, a gearbox) should be calibrated again.

**The other buttons.**

- **Discard reading** drops the ticked joints' unsaved readings.
- **Edit…** (Home offsets in use) stores a value you type, in degrees. A value more than **3°** from the configuration's value is refused, as a reading is: a typing error of 10° would move the joint's limits by 10°. The history marks it *typed by hand*.
- **Default…** (Home offsets in use) removes the joint's value for this arm, after a confirmation. From the next homing it uses the configuration's value. The history keeps what was removed.
- The **Saves and resets of this arm** expansion lists every save and removal: **When**, **Joint**, **Home offset**, **Before**, **From** (the reading it came from, or *typed by hand*).

The values are kept on the robot's Raspberry Pi in `temp_data/mastering.json`. Include it in your backups.

## Expected results

After the check homing every pinned joint reads within about ±0.2° of its screw angle. For example, on one arm before and after:

| Joint | Before mastering | After, the check homing |
|---|---|---|
| J1 | +0.24° | +0.04° |
| J2 | +0.33° | -0.05° |
| J3 | +0.33° | +0.00° |
| J4 | +0.61° | -0.07° |
| J5 | +0.82° | +0.02° |

## Troubleshooting

| Message or symptom | What it means | What to do |
|---|---|---|
| *Tick the joints that are pinned on their screws first.* | No joint ticked. | Tick the joints whose screws are in. |
| *No known arm: <reason>. Home it (System Info > Arms (homing) learns it) — mastering is kept per arm.* | The robot cannot name this arm: its drives report no board ids (firmware older than 109), or this arm has not homed on this control box yet. | Update the drive firmware, or home the arm once. See [Changing arms](../../rcb/07-operating/changing-arms.md). |
| *Home the arm first: a reading means something only on a homed arm.* | The arm is not homed, or is homing. | Take the screws out and home it. |
| *Not recorded: J2 moved 0.031° during the 1 s reading (at most 0.02°) — is the screw in?* | The joint moved while it was read. | Seat the screw, hold the arm still, read again. |
| *J3: not saved — +3.12° from the file's value — more than 3°: the wrong screw hole, a skipped belt tooth or a slipped coupling? Discard the reading and check the joint* | The joint's reading is too far from the configuration's value to be a calibration. | Check the screw hole and the joint's belt and coupling, discard its reading, read again. |
| *J6@…: not saved — +3.21° from the file's value — more than 3°: is the gripper's face lying flat on the arm surface? Press it flat and read it again* | A face reading is too far from the configuration's value. | Press the face flat onto the surface and read again. |
| *Not applied now — … J6 is moving (+3.0 deg/s): hold it still … — used from the next homing.* | A joint whose offset changes moved while the value was applied. | Hold the joint still and press **Apply now** (Home offsets in use), or home: the next homing uses it. |
| *J4: not saved — no reading since its last save in this homing* | Nothing to save for that joint in this homing: a reading taken before the arm homed again is not used. | Read it again. |
| *Not saved — J4: +3.500° from the file's value -155.673° — at most 3°* (Edit) | The typed value is more than 3° from the default. | Type a value closer to the default; check the joint if it really is that far off. |
| *This RTI does not apply mastering yet (an RTI update is pending): …* | The robot service runs an older runtime. Readings are judged against the configuration's values and saved values are kept. | Restart the runtime (System Info, **Runtime**). |
| A joint's reading changes by a degree or more when you read it again. | The screw is not fully in, or the joint rests against one side of its hole. | Seat the screw, hold the joint in the middle of its play and read it again: the new reading replaces the old one. |
| The check homing reads a joint about a degree off, the others close to 0. | That joint homed at another spot than the homing the readings came from. A new arm's first homing from its park pose can stop a joint early. | Home again and read again. On an arm still being learned the homing log says *homed differently than before … learning starts over*. |
| The check reads J5 off after the tool was changed. | J5 is saved per tool. | Calibrate J5 with this tool fitted. |
| *Not recorded: J6 is read by the gripper's face, but J5 reads -110.2°, +8.4° from its homing surface (-118.6°; at most 2°) — press the face onto that surface.* | The face was not on the surface while J6 was read. | Press the gripper's face onto the surface until it lies flat, keep it pressed, read again. |
| *J5's freedrive wall could not be switched off: <reason>* | The robot refused to switch J5's wall off, for example because another client holds control. The tab asks again every 5 s. | Release control on the other client, or keep the robot in IDLE. |
| *J6: not mastered with SSG48 yet — its XML does not say how J6 is pinned (<arm_joint_mastering>): …* | This tool has no way to pin J6 yet. | J6 homes with the configuration's value. |
