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
- The tool you work with fitted and selected in the configuration: J5 (and J6) are saved per tool, see [Which joints](#which-joints).
- The calibration screws at hand.

## Which joints

| Joint | Screw angle | Saved for |
|---|---|---|
| J1 | 90° | the arm |
| J2 | -90° | the arm |
| J3 | 180° | the arm |
| J4 | 0° | the arm |
| J5 | 0° | the arm and the tool fitted: J5 homes against the tool |
| J6 | 180° | the arm and the tool fitted: J6's homing magnet sits in the tool |

J6's screw fits only with the bare flange. With a gripper fitted, J6 cannot be pinned, and mastering J6 for a gripper is not supported yet: it homes with the configuration's value. Mounting a tool again can move J6's homing spot by a few degrees.

## Procedure

1. **Home the arm** with every screw out.
2. Enable the arm and switch on gravity compensation (see [Freedrive](../05-operating/freedrive.md)). Open the **Mastering** tab. Its first line names the arm, *Arm: <name> [<ID>] (by its drive boards) · tool: <tool>*; its second line should say *HOMED · IDLE · gravity compensation on*.
3. Move each joint you calibrate by hand until its screw goes in, at the angle in the table above. The **Live: reading − screw** column shows how far each joint is from its screw angle; close to the screw angle it reads a fraction of a degree.
4. Nudge each pinned joint gently both ways and watch its **Live** value. A joint that moves (the screw has play in its hole) is read twice: pushed to one side, then to the other. The mean of the two is the middle of the hole.
5. Tick the pinned joints and press **Read the ticked joints**. Hold still for the 1 s it takes. The result line says, for each joint, *J1: reads 90.126°, screw 90° → error +0.126°; so far 1 reading(s) over 1 homing(s), spread 0.000°*. Press it once per pose: every press stores a reading. For a joint with play, tick only that joint and press it once pushed each way.
6. Check the table: **Readings since the last save**, **Mean error**, **Spread**. A spread of about 0.3° or less is good. A joint whose readings jump within one homing is not seated well: tick it, press **Discard readings**, seat the screw firmly and read it again.
7. Tick the joints and press **Save…**. The dialog lists what each joint will store, for example *J1: 169.516° (-0.240° vs the file's 169.756°) — 5 reading(s) over 3 homing(s), spread 0.158°*. Press **Save**. The saved values are used from the next homing of this arm.
8. **Check:** take every screw out, home, put the screws in and read again. Each joint should now read its screw angle within its spread, about ±0.2°. The tab's third line says *The last homing used this arm's saved values for J1, J2, J3, J4, J5*.

One round of readings, from one homing, is enough. A second homing with more readings only narrows the mean; the check homing is what shows the saved values are right.

## What the tab does

**A reading.** 20 samples of each ticked joint's position, 0.05 s apart (1 s). A joint whose position spans more than **0.02°** during that second is not recorded. The reading is the mean; its **error** is the reading minus the screw angle, wrapped into ±180°. With each reading the tab stores the home offset that joint homed with and the offset that would make it read its screw angle (the one it homed with minus the error), and the homing the reading came from.

**Save** stores, for each ticked joint, the mean of those offsets over the joint's readings since its last save, from any number of homings; the spread is the largest minus the smallest. The saved value is a complete home offset, not a correction, so a later change of the configuration's value does not change what the arm saved. A value more than **3°** from the configuration's value is refused: a pinned joint that far off points at the wrong screw hole, a skipped belt tooth or a slipped coupling.

**At homing** each joint's reference is set with the arm's saved value, and the homing's log line says so: *J1 [CANID 0] reference set: … — mastered for Grey Carbon Arm [PAR6-C28A10] (-0.240 deg vs the file, saved 2026-11-28 12:39:22)*. A saved value that is now more than 3° from the configuration's value (the configuration was changed since) is not used: the homing uses the configuration's value and logs a warning to master that joint again. An arm with nothing saved, or whose drives report no board id, homes with the configuration's values.

**Per arm.** The values belong to the arm the drives' board ids name, the same arm the homing check recognises (System Info, **Arms (homing)**). An arm with one drive replaced (five of its six boards) is still that arm and keeps its values; a joint whose mechanics were taken apart (a motor, a belt, a gearbox) should be calibrated again.

**The other buttons.**

- **Discard readings** drops the ticked joints' readings since their last save.
- **Back to the file's value…** removes the ticked joints' saved values for this arm, after a confirmation. From the next homing they use the configuration's values. The history keeps what was removed.
- The **History** expansion lists every save and removal: **When**, **Joint**, **Home offset**, **Before**, **From** (the readings, homings and spread it came from).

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
| *J3: not saved — +3.12° from the file's value — more than 3°: the wrong screw hole, a skipped belt tooth or a slipped coupling? Discard the readings and check the joint* | The joint's mean is too far from the configuration's value to be a calibration. | Check the screw hole and the joint's belt and coupling, discard its readings, read again. |
| *J4: not saved — no readings since its last save* | Nothing to save for that joint. | Read it first. |
| *This RTI does not apply mastering yet (an RTI update is pending): …* | The robot service runs an older runtime. Readings are judged against the configuration's values and saved values are kept. | Restart the runtime (System Info, **Runtime**). |
| A joint's readings jump by a degree or more within one homing. | The screw is not fully in, or the joint rests against one side of its hole. | Seat the screw; read the joint pushed each way. |
| The check homing reads a joint about a degree off, the others close to 0. | That joint homed at another spot than the homing the readings came from. A new arm's first homing from its park pose can stop a joint early. | Home again and read again. On an arm still being learned the homing log says *homed differently than before … learning starts over*. |
| The check reads J5 off after the tool was changed. | J5 is saved per tool. | Calibrate J5 with this tool fitted. |
