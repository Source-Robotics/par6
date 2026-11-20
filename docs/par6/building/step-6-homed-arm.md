---
status: new
---

# Step 6: The homed arm

Stage 5 of [the first-run check](first-run-check.md) moves the homed arm with normal joint moves, the kind a program makes, at 10 % speed and with the joints' normal force: nothing is limited for this test, and every move passes the robot's own checks first (the joint limits, the safety zones, the self-collision check). It has two checks. First the gripper closes and opens. Then J1 starts a slow 30 degree move that is stopped part-way: the arm must stop short and hold.

!!! danger "Danger"
    The homed arm moves at 10 % speed with its normal motor force, nothing limited for the test: J1 turning the whole arm, the gripper's jaws closing.

    Anyone in the arm's reach can be struck, and fingers between the jaws can be pinched.

    - Clear the space around the arm and keep a hand on the E-stop, as the check asks before the stop test.
    - Keep your fingers away from the jaws, as the check asks before the gripper moves.
    - **Skip** while J1 turns stops it where it is. During the gripper's moves and J1's return the check offers no Skip, and **Stop the run** takes effect at the next wait or question. None of them, Ctrl-C included, is an emergency stop: to stop the arm at once, press the E-stop or **Disable** in the dashboard.

**Prerequisites**

- Step 5 passed: the arm homed. On an arm that is not homed every step of this stage is skipped.
- The arm ENABLED. When it is DISABLED, each step asks *The arm is DISABLED. Clear the space around it, then press Enable in the dashboard (it holds where it is; nothing moves yet) — waiting for the arm to be enabled* and waits up to 180 s; after that the step is skipped. The check never enables the arm itself.
- The robot in IDLE or EXEC, no error latched. Each step puts the robot in EXEC for its moves and back in IDLE when it ends.
- For the gripper step: a gripper on CAN (stage 0 reads it from the configuration), powered, with nothing between its jaws.
- Control of the robot free. Each step takes control; the dashboard keeps it for 5 s after your last click there (the Enable click too), and the check waits up to 15 s for it.
- The check runs on the robot's Raspberry Pi: the stop test reads J1's commanded position from the Pi's shared memory. From another computer (`--host`) it reads nothing and that part is not judged.

## Procedure

**In the dashboard:** open the **First run** tab, tick **5 The homed arm** (untick the stages you do not want to run) and press **Start**.

**In a terminal** on the robot's Raspberry Pi:

```bash
cd ~/Desktop/RCB-Runtime && .venv/bin/python3 tools/first_run.py --stages 5
```

Without stage 0 in the list, stage 0's configuration and robot-service checks still run first: this stage needs them.

The stage begins with *Stage 5: The homed arm* and the line *The arm homed: the gripper closes and opens, and a slow move is stopped part-way.* Its two checks run in this order, and each one starts the same way:

1. If the arm is DISABLED, the check waits up to 180 s for you to press **Enable** (see Prerequisites).
2. If the arm is not homed, the step ends with a SKIP. If the robot is in neither IDLE nor EXEC, the step ends with a SKIP. (The gripper step first checks that there is a gripper on CAN.)
3. The step's own question, answered with **start** or **skip** (skip: the step ends with a SKIP, nothing moves).
4. The check takes control of the robot. If the dashboard still holds it, the check shows *Another client holds control — the dashboard lets go 5 s after its last click; waiting for it* and waits up to 15 s.
5. The robot is put in EXEC, unless it is there already.
6. The step's moves (below). When the step ends, whatever the result, the robot is put back in IDLE.

**The gripper** (`S5.gripper`). Without a gripper on CAN the step is a SKIP at once (after the wait for **Enable**). The question: *The gripper now closes, then opens. Keep fingers away from the jaws.* Then:

1. The gripper closes; the check waits up to 30 s for the robot to report the move finished. No Skip is offered during this wait. If the move has not finished after 30 s, the check sends a Stop, which holds the jaws where they are.
2. *Did the jaws close fully?* — **yes** or **no**.
3. The gripper opens, again up to 30 s.
4. *Did the jaws open fully?* — **yes** or **no**.

If the robot reports that the close failed, or the close did not finish within 30 s, the step ends with a FAIL and the gripper is not opened. The same for the opening.

**A stop mid-move** (`S5.stop`). The question: *J1 now starts a slow 30 deg move and is stopped part-way (as a program's stop() does), then returns. Clear the space around the arm and keep a hand on the E-stop.* Then:

1. *EXEC settles before the move*: the check waits 0.5 s in EXEC, then reads where J1 is and where it is commanded to be.
2. J1 starts a 30 degree turn the + way at 10 % speed (the - way when the robot refuses the + way before moving: a joint limit, a safety zone, the arm against itself, or the zone check unavailable; the refused plan is cleared first, as a program's refused move would otherwise stop every later move).
3. *J1 turns — the stop comes once it has turned 10 deg*: the check watches J1, and once it has turned 10 degrees (a third of the move) it reads J1's commanded position and sends a Stop. If J1 has not turned 10 degrees after 20 s, the Stop comes anyway and the result says how far J1 got. A Skip here stops J1 where it is and ends the step with a SKIP: nothing is judged, and J1 is not moved back.
4. *J1 holds after the stop*: the check waits 1 s and measures how far J1 drifts. A Skip here ends the step with a SKIP that says how far J1 had turned: the hold is not judged, and J1 stays where it stopped (it is not moved back).
5. J1 moves back to where it started; the check waits up to 60 s, with no Skip offered.
6. The results appear.

Stage 5 is the last stage: after it the run ends and the report is written, also when the stage has a FAIL.

!!! note "Note"
    During the gripper's moves, J1's return, and the switches between IDLE and EXEC, the check waits for the robot itself, so the dashboard shows no Skip. In the terminal, Ctrl-C there ends the step with the SKIP *skipped by the user (Ctrl-C)*; the step's results so far are not kept, and the run and its report go on. The check then puts the robot back in IDLE: from EXEC the arm first brakes along its path to rest. A command that was still running is cancelled, and the robot then refuses new moves until errors are cleared: press **Clear Errors** before you run stage 5 again.

## What each check looks at

### The gripper `S5.gripper`

Only with a gripper on CAN. The gripper closes (`close_gripper`) and the check waits up to **30 s** for the robot to report the move settled; you then say whether the jaws closed fully. The same for opening (`open_gripper`). The robot's report says only that the move finished, not where the jaws are: your answer is the check. A move the robot reports as failed (with its code) is a FAIL, and so is one that has not finished after **30 s**: the check then sends a Stop, which holds the jaws where they are. After a FAIL of the close the gripper is not opened. After a passing step the jaws are left open.

### A stop mid-move `S5.stop`

J1 starts a normal joint move of **30 deg** at 10 % speed (the robot plans it with gentle acceleration: on PAR6 about 8.4 s). Once J1 has turned **10 deg**, a third of the way, the check stops it (`stop`); after **20 s** without J1 getting there it stops it anyway. It reads the robot's mode and J1's angle at once, waits **1 s** and reads J1's angle again. Then J1 moves back to its start (up to **60 s**). When you skip the 1 s hold, the step ends there with a SKIP: nothing after the stop is judged, and J1 is not moved back.

| Check | Rule |
|---|---|
| The stop came in time | the move finished before J1 had turned 10 deg → WARN: the stop was not tested. |
| No room | refused the + way before moving (`JOINT_LIMIT`, `SELF_COLLISION`, `ZONE_LIMIT`, `ZONE_CHECK_UNAVAILABLE`) → the - way; any other refusal, or a refusal of the - way → SKIP. |
| Holding in EXEC | the robot is not in EXEC right after the stop → FAIL. |
| Holding still | J1 moved more than **0.5 deg** in the 1 s after the stop → FAIL. |
| Stopped short | J1 had already turned **29.5 deg** or more (within 0.5 deg of its target) → WARN: the stop came too late to show. |
| Following | J1's command had moved more than **2 deg** further than J1 itself when the stop came → FAIL: it did not follow its command. |
| Moving at all | J1 had turned less than **0.5 deg** when the stop came → WARN: the stop was not tested (and how far its command had moved: about 0 means the move had not started playing). |
| Nothing above | PASS. |
| The way back | the return move failed or did not finish in 60 s → an extra WARN. |

## Expected results

A correctly built PAR6 with its gripper on CAN gives:

- **PASS** `the jaws close`
- **PASS** `the jaws open`
- **PASS** `J1 stopped after <moved> of 30 deg and held (drift <drift> deg)` — `<moved>` at least 0.5 and under 29.5, `<drift>` at most 0.5.

## Troubleshooting

In the tables, `<code>` and `<message>` the robot's failure code and text, `<mode>` the robot's mode and `<reason>` the robot's own words.

### The gripper `S5.gripper`

| Result | What it means | What to check |
|---|---|---|
| **PASS** `the jaws close` | The robot reported the close finished and you saw the jaws close fully. | — |
| **PASS** `the jaws open` | The robot reported the opening finished and you saw the jaws open fully. | — |
| **FAIL** `the jaws did not close fully (the robot says the move finished)` | You answered **no** after the close. The check still opens the gripper. | something between the jaws, or the jaws binding on their rail<br>the gripper XML's open / closed positions for this gripper |
| **FAIL** `the jaws did not open fully (the robot says the move finished)` | You answered **no** after the opening. | something between the jaws, or the jaws binding on their rail<br>the gripper XML's open / closed positions for this gripper |
| **FAIL** `the gripper did not close (<code>): <message>` | The robot reported the close as failed, for example with `GRIPPER_SETTLE_TIMEOUT`. The gripper is not opened. | the jaws move freely, nothing between them<br>the gripper's power and CAN cable; its calibration (homing does it) |
| **FAIL** `the gripper did not open (<code>): <message>` | The robot reported the opening as failed. | the jaws move freely, nothing between them<br>the gripper's power and CAN cable; its calibration (homing does it) |
| **FAIL** `the gripper did not finish its close within 30 s (stopped)` | The close had not finished after 30 s. The check sent a Stop, which holds the jaws where they are; the gripper is not opened. | the jaws move freely, nothing between them<br>the gripper's power and CAN cable; its calibration (homing does it) |
| **FAIL** `the gripper did not finish its open within 30 s (stopped)` | The opening had not finished after 30 s. The check sent a Stop, which holds the jaws where they are. | the jaws move freely, nothing between them<br>the gripper's power and CAN cable; its calibration (homing does it) |
| **SKIP** `no gripper on CAN (stage 0's configuration)` | The configuration has no gripper on CAN, so there is nothing to test. | — |

### A stop mid-move `S5.stop`

| Result | What it means | What to check |
|---|---|---|
| **PASS** `J1 stopped after <moved> of 30 deg and held (drift <drift> deg)` | After the stop the robot was in EXEC, J1 had turned at least 0.5 and less than 29.5 deg, and it drifted at most 0.5 deg in 1 s. | — |
| **FAIL** `after the stop the robot is in <mode>, not holding in EXEC` | Right after the stop the robot was not in EXEC. | the dashboard's Errors tab: an error latched with the stop |
| **FAIL** `J1 drifted <drift> deg after the stop` | J1 moved more than 0.5 deg in the 1 s after the stop. | a load the joint cannot hold, or a slipping coupling / belt |
| **WARN** `J1 reached its target (<moved> deg) — the stop came too late to show` | J1 had turned 29.5 deg or more when it stopped, so the test cannot show that it stopped short. | No hint from the check: the stop came once J1 had turned 10 deg. |
| **FAIL** `J1 was commanded <commanded> deg but moved only <moved> deg when the stop came — it did not follow its command` | J1's commanded position had moved more than 2 deg further than J1 itself. Expected: *within 2 deg of its command*. | the dashboard's Errors tab: a drive fault or a tracking error<br>J1's coupling / belt slipping, or the joint blocked |
| **WARN** `J1 had moved only <moved> deg when the stop came — the stop was not tested (its command had moved <commanded> deg: the move had not started playing)` | J1 had turned less than 0.5 deg in the 20 s before the stop, so the test cannot show that it stops. | J1 did not turn within 20 s of its move: the move did not start (refused, an error) or J1 is blocked — the dashboard's Errors / Activity Log tab |
| **SKIP** `skipped by the user while J1 turned (stopped where it was; not judged)` | You skipped while J1 turned toward its stop point. J1 stopped where it was and is not moved back. | — |
| **SKIP** `J1 stopped after <moved> of 30 deg; the hold after it was skipped by the user (J1 stays where it stopped)` | You skipped (Skip, Ctrl-C, or **Stop the run**) during the 1 s hold after the stop. The mode and the drift are not judged, and J1 is not moved back. | — |
| **WARN** `J1's move finished before the stop could come — the stop was not tested` | J1's move finished before J1 had turned 10 deg. | J1 finished its 30 deg before it had turned 10 deg: it moved the other way or stopped short — the dashboard's Activity Log tab |
| **WARN** `J1 did not return to where it started: <error>` | Comes after the stop's own result: the move back failed (`<error>` is the robot's failure) or did not finish within 60 s. J1 stays where it stopped. | — |
| **SKIP** `J1's move was not possible (<code>): <message>` | The robot refused J1's move, or it failed before the stop: with a code other than the four that make the check try the other way, or on the - way after the + way was refused. | The arm's pose: J1 needs 30 deg of room one way. |

### Any step of this stage

| Result | What it means | What to check |
|---|---|---|
| **SKIP** `needs a homed arm (stage 4)` | The arm is not homed. | Run stage 4 (Step 5) until it passes. |
| **SKIP** `needs IDLE (the robot is in <mode>: clear its errors first)` | The robot was in neither IDLE nor EXEC when the step began, for example in ACTIVE_ERROR. | Clear the errors in the dashboard, then run stage 5 again. |
| **SKIP** `not started (the user's choice)` | You answered **skip** at the step's question. | — |
| **SKIP** `another client holds control (<reason>) — the dashboard keeps it ~5 s after its last command: wait, or release it there, then run this step again` | Another client still held control of the robot after 15 s. | Wait 5 s after your last click in the dashboard, or release control there, then run stage 5 again. |
| **SKIP** `the robot refused EXEC mode: <reason>` | The robot refused to enter EXEC, so nothing moved. | Read `<reason>`. |
| **SKIP** `the arm stayed disabled (this step needs it enabled)` | The arm was not enabled within 180 s. | Press **Enable** in the dashboard while the check waits. |
| **SKIP** `no connection to the robot (S0's 'Robot service' step)` | The check has no connection to the robot. | The robot service step of stage 0 (Step 1). |
| **SKIP** `skipped by the user` | You skipped the wait for **Enable** or the wait for control. Nothing moved. | — |
| **SKIP** `skipped by the user (Ctrl-C)` | In the terminal: Ctrl-C while the check waited for the robot itself (the gripper's moves, J1's move and return, the switches between IDLE and EXEC). The step's results so far are not kept, and the robot is put back in IDLE. If a command was still running, it is cancelled and new moves are refused until errors are cleared. | Press **Clear Errors** in the dashboard before you run stage 5 again. |
| **SKIP** `the run was stopped here` | The run was stopped (**Stop the run**, or Ctrl-C at a question). In the gripper step the results so far are kept before this line. | — |
| **FAIL** `the check itself failed: <error>` | The check's own code failed. The report holds its traceback. | this is a fault of the check, not necessarily of the robot — send the report |

## What's next

The run is complete. Read [the report and the support bundle](first-run-check.md#the-report-and-the-support-bundle) for what the check wrote and how to ask for help with it.
