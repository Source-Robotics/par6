---
status: new
---

# Updating the runtime

This page brings a robot to runtime <!-- version: runtime -->. How you update depends on the version the robot runs
now. To find it, open the dashboard's **System Info** tab and look at **Runtime** in the **Versions** card.

| The robot runs | Update this way |
|---|---|
| 5.1 or newer | [From the dashboard](#from-the-dashboard): the robot downloads and installs the release itself |
| 5.0 | [On a git checkout](#on-a-git-checkout), in a terminal. From then on, updates work from the dashboard. |
| 4.2 | [From 4.2.0](#from-420): new drive firmware and drive settings first, then the software |

Whichever way you use, the arm goes limp while the runtime restarts, and homing is cleared. Park the arm, or support
it, and disable it before you start the update.

!!! note "5.1 to 5.2: the robot's models"
    Runtime 5.2 gets the robot's models from the Python package `source-robotics-descriptions`, installed with its
    other packages (see [The description package](../../simulation/description-package.md)). It no longer reads the
    folder `PAR6 Description` next to the runtime's folder. An update leaves that folder where it is, so going back to
    5.1 still works. Its report says `PAR6 description package: not in this release`. You can delete the folder once
    you no longer need to go back.

## From the dashboard

The **Update** card on the **System Info** tab installs a release in one go. A release is a single file, a bundle
(`.rcb`, about 360 MB), with the runtime and every Python package it needs. GitHub builds and signs a bundle for
every release.

You need:

- runtime 5.1 or newer on the robot
- 3 GB free on the control box's memory card. The card refuses to prepare an update with less.
- either an internet connection on the control box, or the bundle downloaded on your computer from the
  [runtime's releases](https://github.com/Source-Robotics/RCB-Runtime/releases)

The robot keeps running while the update is prepared. It is installed only when you restart the runtime.

### 1. Get the release

- **With internet on the box:** press **Check online**. The card lists up to six releases that have a bundle, newest
  first, each with its file size and date. `(newer)` marks a release newer than the one installed. Press **Download
  and prepare** next to the release you want. The box asks GitHub's public page, with no account, and downloads the
  file there.
- **Without:** press **…or upload a bundle (.rcb)** and choose the `.rcb` file on your computer.

The card goes straight on to prepare the release.

### 2. Wait while it prepares

The line under the buttons shows each stage: the check of the file, unpacking it, and the release's own Python
environment, which takes a few minutes. The buttons stay greyed out until it ends.

A bundle from the GitHub releases is signed, and the box installs it without asking. A file not signed by a key the
box knows, such as a test build or a file from someone else, is refused with
`the bundle is not signed by a key this box knows`. Install such a file only if you trust where it came from: tick
**I trust this file: install it even if no key of this box signed it**, or press **I trust this file: install it**
in the row that appears. A damaged or changed file is refused in every case.

When it ends, a green message says `<version> is ready: it is installed at the next start of the runtime`. The
**Ready** section shows the release and a preview: what will happen to each of your files (see
[What happens to your files](#what-happens-to-your-files)). **Cancel the prepared update** throws it away.

### 3. Install it

1. Park the arm (or support it) and disable it.
2. Press **Restart to apply…**, then **Restart now**.

Every runtime process stops, the update is installed and the runtime starts again. The dashboard reconnects after
about a minute.

**Restart to apply…** is refused while the arm is enabled. The **Restart the runtime…** button of the **Runtime**
card does not install an update: it restarts only the real-time process. A reboot, or
`sudo systemctl restart autorun.service` in a terminal, installs a prepared update too, but checks nothing about the
arm.

### 4. The first start is checked

After the update, the box watches its first start for 4 minutes. The start passes when the dashboard answers and
the real-time process has accepted its configuration. Then the update's report says `CHECKED`.

If either is missing after 4 minutes, the box goes back to the version from before by itself: it restarts the
runtime and puts the old folder back. It cannot restart while the arm is enabled; it tries for about 10 minutes, and
otherwise goes back at the next start. The card then says `The last update was rolled back (<reason>)`, and the
version that failed is kept in the folder `RCB-Runtime_FAILED` next to the runtime's folder.

### 5. After the update

1. Check **Runtime** in the **Versions** card.
2. Home the arm.
3. Update the Python client on your PC to the same version when you can. A client of 5.0 or 5.1 still connects to
   5.2: the protocols are the same.

### What happens to your files

Everything on the box that is not part of the release is carried over into the new version: the arm's calibration,
recordings, programs, logs, measurements and notes.

For a file that comes with the release, the updater compares three copies: the release that was installed, your
copy and the new release.

| Your copy | What the update does |
|---|---|
| unchanged | takes the new release's copy |
| changed, and the new release did not change it | keeps your copy |
| a settings file (`.xml`) that both you and the new release changed | merges them: the new release's file with your own values written onto it. Where both changed the same value, yours wins. A value of yours in a part the new release no longer has is dropped and reported. |
| a code file (such as `.py` or `.sh`) that both you and the new release changed | takes the new release's copy; yours is kept in the report's `before/` folder |
| another data file both changed | keeps your copy; the release's is in the report's `release/` folder |
| deleted by you | stays deleted, unless the new release changed it |

A merged settings file keeps the new release's comments and layout. Comments you typed into your own file are not
carried over; they are in the copy kept from before. If a merge is in any doubt, the updater keeps your whole file
instead and reports it.

### Going back

**Go back to the version from before…** on the **Update** card puts the runtime folder from before the last update
back. It is refused while the arm is enabled. Going back works one level only, and what the newer version wrote
(calibration, programs, logs made after the update) stays in `RCB-Runtime_FAILED`: it is not carried back.

### The report and the folders

Each update writes a report. Under **Updates on this box**, press **Report** next to an update. The report lists every
file the update merged, kept or replaced. The files are in `~/.local/share/rcb-runtime/updates/`, one folder per
update, with `before/` (your files as they were) and `after/` (the merged settings files).

Next to the runtime's folder you may find:

| Folder | What it is |
|---|---|
| `RCB-Runtime_BACKUP` | the runtime folder from before the last update; replaced at the next update |
| `RCB-Runtime_FAILED` | a version that was rolled back, with what it wrote while it ran |
| `RCB-Runtime_git-<commit>` | a git checkout the first update replaced; no update removes it |
| `RCB-Runtime_PENDING` | a prepared update |

The updater keeps the installed release and the one before it, and cleans up older releases and their Python
environments after a start that passes its check.

### A robot on a git checkout

The **Update** card also works on a robot that runs a git checkout of 5.1 or newer. The card says so in its notice. The
first update moves the checkout aside to `RCB-Runtime_git-<commit>` and installs the release in its place, without
`.git`. Your uncommitted changes and untracked files are treated as your own files, by the rules above. **Go back**
returns to the checkout.

### On the command line

Everything the card does, the updater also does in a terminal on the box. Run it with the system's Python, from the
runtime's folder:

```bash
cd ~/Desktop/RCB-Runtime
/usr/bin/python3 updater/rcb_update.py check-online
/usr/bin/python3 updater/rcb_update.py prepare ~/rcb-runtime-<version>-<commit>.rcb
```

| Command | What it does |
|---|---|
| `status` | what is installed and prepared, the last 20 updates and the saves |
| `check-online` | the releases with a bundle on GitHub |
| `download URL` | downloads a bundle; `--sha256-url URL` checks it against its published checksum |
| `verify BUNDLE` | says what a bundle is and who signed it; changes nothing |
| `prepare BUNDLE` | prepares an update, as the card does; `--allow-unsigned` is "I trust this file", `--replace` replaces an update prepared already |
| `cancel` | forgets a prepared update or restore |
| `rollback` | goes back to the version from before, at the next start |
| `save`, `restore SAVE` | save and restore this box (see [System Info](../../dashboard/05-diagnostics/system-info.md#save-restore-this-box)) |

No command restarts the runtime. A prepared change happens at the next start: **Restart to apply…** on the card, a
reboot, or `sudo systemctl restart autorun.service` (with the arm parked and disabled). Each command ends with a line
`OK: …` or `FAILED: …`.

## On a git checkout

This way updates a robot whose runtime is a git checkout, such as a robot on 5.0. Do it in a terminal on the box.

1. Park the arm (or support it), disable it, and stop the robot:

    ```bash
    cd ~/Desktop/RCB-Runtime
    sudo systemctl stop autorun.service
    git status --short
    ```

    Lines that start with ` M` are files you changed, for example `config/system.xml` with your gripper.

2. **If there are no such lines:**

    ```bash
    git fetch --tags
    git checkout v<!-- version: runtime -->
    ```

    **If there are**, keep your changes and put them back on top of the new version:

    ```bash
    git diff > ~/my_changes.txt
    git stash
    git fetch --tags
    git checkout v<!-- version: runtime -->
    git stash pop
    ```

    If the last command prints `CONFLICT`, you and the update changed the same line. Take the new version of each file
    it names, for example:

    ```bash
    git checkout v<!-- version: runtime --> -- config/system.xml
    ```

    Then open the file and enter your own settings again. `~/my_changes.txt` lists them. Do not copy your old file
    over the new one: it would bring old settings back.

3. Bring the Python packages to the release's versions. The installer keeps the environment `.venv` and installs
   every package at the version the release was tested with, the robot's models included:

    ```bash
    ./scripts/install.sh
    ```

    It asks before it installs system packages with apt; they are usually there already. It ends with
    `Install finished` and the system check.

4. Start the robot and home the arm:

    ```bash
    sudo systemctl start autorun.service
    ```

From 5.1 on, the robot can take its next updates [from the dashboard](#from-the-dashboard).

## From 4.2.0

These steps take a PAR6 from runtime 4.2.0 to <!-- version: runtime -->. The update brings higher and measured joint
speeds, gentler stops, PD control, and new drive firmware that makes the motors run stronger and smoother. Because
the robot moves differently afterwards, read [Check your own programs](#check-your-own-programs) before you run a
program.

!!! warning "Not yet repeated on a second robot"
    These steps were written from the code. They have not been followed from start to end on a robot that was still
    on 4.2.0. Watch what each step does, and [report](../../support/report-a-problem.md) what does not match.

**Set aside about an hour.** You need:

- the arm connected, homed and working on 4.2.0
- an internet connection on the control box's Raspberry Pi
- a terminal on the Pi (SSH, or a screen and keyboard)
- nothing in the gripper, and free space around the arm: it moves in steps 5 and 6

Do the steps in this order. Your arm's mastering values are kept.

### 1. Update the drives to firmware 112

You do this with 4.2.0 still running, in the dashboard's **Firmware** tab.

1. Press **Move to park pose** and wait until the arm has stopped.
2. Tick **I confirm the arm is parked and can go limp safely**, then press **Hand over bus (enter FLASHING)**. The
   motors let go and the arm settles a little.
3. In **4 · Update whole robot**, press **Fetch versions**, choose **V112**, then press **Check**.
4. When the list shows every drive with its new version, press **UPDATE ALL NODES**. It takes about 5 minutes. Do not
   switch the robot off.
5. Press **Take bus back (exit to IDLE)**.

Leave the arm parked and do not enable it until step 5.

If a drive fails part-way, it is not damaged. It waits for a new attempt: set **Resume from node** to that drive and
press **UPDATE ALL NODES** again.

### 2. Update the software

Do steps 1 to 3 of [On a git checkout](#on-a-git-checkout), and do not start the robot yet.

In `robots/PAR6.xml`, keep the new values for gains, speeds and limits, even if you had tuned your own. They were
measured with firmware 112 and belong together.

### 3. Run the system setup once

```bash
sudo bash scripts/setup_system.sh
```

It changes one setting of the Pi: logging out no longer deletes memory that the running robot uses. It leaves
settings that are already right alone.

Then start the robot:

```bash
sudo systemctl start autorun.service
```

Wait 30 seconds before you open the **Drive parameters** tab: the robot checks its drives first. Every joint now shows
the warning `DRIVE_SETTING_WARNING`. That is expected, and the next steps clear it.

### 4. Set each drive

Keep the arm disabled. In the **Drive parameters** tab, under **Change a value**:

| Drive | Parameter 105 | Parameter 104 | Parameter 101 |
|---|---|---|---|
| J1 | 1 | leave at 0 | 57700 |
| J2 | 1 | leave at 0 | 112600 |
| J3 | 1 | leave at 0 | 90600 |
| J4 | 1 | leave at 0 | 88300 |
| J5 | 1 | 200 | 88300 |
| J6 | 1 | leave at 0 | 112600 |

For each joint:

1. Choose the drive and the parameter, type the new value and press **Write to drive**. Do this for each value in the
   joint's row.
2. Press **Save this drive to its flash…** and confirm. Without this, the drive forgets the values when the power
   goes off.

Parameter 105 stops a joint from swinging past its position after a push. Parameter 104 keeps J5's motor from losing
its grip under load. Parameter 101 is the drive's own speed limit for PD control and freedrive: the drive holds a
joint back before the robot would have to stop with an error.

The gripper needs nothing here.

### 5. Home the arm

!!! danger "Danger"
    Keep people and objects out of the arm's reach, all the way around. Homing now ends in a new pose, and **J1 turns
    about 168° at the end**.

Press **Clear Errors**, enable the arm and press **Home**.

### 6. Calibrate the motors

In the **Mastering** tab, in the **Motor angle** card, do this for J1 to J6, one joint at a time:

1. Press **Calibrate…**, read which way the joint will move, and press **Start**. It takes 1 to 3 minutes. If it
   offers **Save to the drive**, press it.
2. Enable the arm again and press **Table…**. It takes about 2 minutes. If it offers **Save to the drive**, press it.

When a joint is already good, there is nothing to save. The robot checks that the arm stays above the table, but it
does not know about other objects near it.

Then park the arm, disable it and restart the robot once more:

```bash
sudo systemctl restart autorun.service
```

Home it again.

!!! success "Check"
    `DRIVE_SETTING_WARNING` is gone. If a joint still shows it, `logs/RTI.log` names the value that is missing.

### 7. Update your PC

If you control the robot from a PC, update the copy of the runtime there to <!-- version: runtime --> too. This is
not optional: the Python client of 4.2.0 refuses to connect to the updated robot with `VersionMismatch`, because a
normal stop now means something else (see [Stops](#stops)).

## Check your own programs

These are the changes from 4.2.0 that a program notices. Run each program slowly the first time, with your hand on
the E-stop.

### Speeds

A `speed` in percent now means a share of these new top speeds, so the same program takes a different time:

| | J1 | J2 | J3 | J4 | J5 | J6 |
|---|---|---|---|---|---|---|
| Top speed, deg/s | 180 | 90 | 100 | 441 | 441 | 225 |
| in 4.2.0 | 275 | 69 | 97 | 441 | 441 | 178 |
| Acceleration, rad/s² | 8 | 6 | 8 | 20 | 15 | 45 |
| in 4.2.0 | 9.6 | 3.0 | 3.4 | 15.4 | 15.4 | 6.2 |

J2, J3, J4 and J6 speed up harder than before. If the gripper holds something that can slip, start with a lower
`accel`.

### Stops

`stop()` and `pause()` now brake gently, so the arm goes further before it stands still. From full speed, J1 turns
113° in 1.25 s; in 4.2.0 it was 28° in 0.31 s. Where the distance matters, use `stop(kind="quick")`, which needs 31°.
The E-stop button stops the arm at once, as before.

### Positions

The joint limits were measured again and are a little narrower. A move to a position outside them is refused with
`JOINT_LIMIT`.

| | J1 | J2 | J3 | J4 | J5 | J6 |
|---|---|---|---|---|---|---|
| Limits, deg | −163 to 164 | −136 to −8 | 114 to 376 | −150 to 145 | −96 to 91 | **−10 to 370** |
| in 4.2.0 | ±164.14 | −139.84 to −6.43 | 114.09 to 376.02 | −149.81 to 146.38 | −99.12 to 91.67 | −48.70 to 409.09 |

J6 changes the most: a program that turns it below −10° or above 370° needs another position.

### The pose after homing

Homing ends at [0, −105, 165, 0, −40, 180]°; in 4.2.0 it ended at [90, −126, 141, 0, −29, 180]°. Check that your
program's first move is still clear of obstacles from there. The park pose is new too: [0, −134, 116, 0, −30, 180]°.

### Programs that read the robot's UDP data

The robot no longer sends its data to every device on the network, because that could overload a Wi-Fi network. A
program on a PC now asks for it with
[`subscribe_telemetry()`](../../programming/commands/diagnostics/subscribe_telemetry.md) after it connects.
`TelemetryClient(robot_ip, transport="udp")` does this by itself. One program can read it at a time. More in
[Telemetry stream](../../programming/03-tcp-ip/monitoring.md#the-udp-telemetry).

### New stops

- The robot now stops when a joint it drives goes faster than 1.2 times its top speed (`OVERSPEED`). In 4.2.0 it only
  warned.
- It also stops when a joint that should stand still keeps swinging (`JOINT_SWING`).

Every other change is in the [runtime release notes](../../programming/references/runtime-release-notes.md).
