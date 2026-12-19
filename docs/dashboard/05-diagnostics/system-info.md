---
status: new
---

# System Info

The **System Info** tab shows the health of the control box and its software, and holds the box's own settings:
updates, saves, the login password, the network and the sounds. The cards, from top to bottom:

1. [Health](#health)
2. [Platform, CPU, Memory, Time and Disk](#platform-cpu-memory-time-and-disk), side by side
3. [Control Board Strings](#control-board-strings)
4. [Processes & cores](#processes-cores)
5. [Runtime](#runtime)
6. [Arms (homing)](#arms-homing)
7. [Versions](#versions)
8. [Update](#update)
9. [Save / restore this box](#save-restore-this-box)
10. [Login password](#login-password)
11. [Network](#network)
12. [Sound](#sound)

The titles show in capitals on the screen. A value that is not there yet shows `---` or `—`. If one card cannot be
built, the others still work, and the dashboard's log `logs/gui.log` says why.

## Banners above the tabs

Two banners can appear above the tab bar, on every tab.

**A different arm or drive.** An orange banner shows when the drives connected now are not the ones the real-time
process (RTI) started with. RTI reads each drive's values only when it starts, so it has to restart to use the new
ones. The banner names the case:

- `A different arm is connected than the one RTI started with: restart the runtime to load it (its torque constants, its start-up checks)`.
  While some joints have not answered yet, it names them in brackets.
- `J3, J5: a different drive than when RTI started: restart the runtime to load it`, for single drives.
- `The drives report board ids now and did not when RTI started (firmware updated since?): restart the runtime to load them`.

Its **Restart the runtime…** button is the one of the [Runtime](#runtime) card.

**The factory password.** A red banner shows while the box still has the login password every card image starts
with: `This robot still has the factory password: anyone on this network can log in to it over SSH.` Its button
**Change the password…** opens the dialog of the [Login password](#login-password) card.

## Health

One line per part of the system, each with a level, and an overall badge next to the title: the worst level of all.
The levels, from best to worst, are **OK** (green), **WARN** (orange), **ERROR** (red) and **STALE** (grey: the part
does not answer, so its state is unknown). `checked HH:MM:SS` says when the check ran. Hover over a status to see the
numbers it was judged on. The card checks every 2 s while the tab is shown; nothing on it commands the robot.

| Component | OK | WARN | ERROR or STALE |
|---|---|---|---|
| control loop | `250 Hz, p99 period … ms, … overruns since start` | the slowest 1 % of loop periods is over 1.05 times the 4 ms tick | ERROR over 1.5 times the tick; STALE when RTI's tick does not advance (RTI is not running) |
| memory lock | RTI's memory is locked in RAM | RTI's memory is not locked: a memory shortage can stall the loop | STALE with RTI |
| CAN | every node answering | old data from a node | ERROR: no replies from a node |
| drives | no drive fault, and the hottest drive's temperature | a drive at 60 °C or more | ERROR: a drive fault |
| gripper (with a CAN gripper only) | answering, homed | not homed | ERROR: not answering, or a drive fault |
| errors | none latched | warnings active | ERROR: errors latched, the first four named |
| homing | homed, or homing in progress | not homed | |
| executor | the command executor is alive | | STALE: its heartbeat does not advance |
| self-collision worker | alive, with its slowest cycle | a cycle over 10 ms | STALE: its heartbeat does not advance |
| recorder | recording (incidents, captures) | | STALE: not running, so no incident dumps or captures |
| processes | all 7 running | | ERROR: a process not running, or not responding |
| disk | MB free | less than 500 MB free | ERROR: less than 200 MB free |
| memory | % used, MB available | over 85 % used | ERROR: over 95 % used |
| CPU temperature | °C | over 70 °C, or not readable | ERROR: over 80 °C |
| clock | synchronised (NTP), or a real-time clock | not synchronised and no real-time clock: times may be wrong | |

## Platform, CPU, Memory, Time and Disk

Five small cards in a row. They wrap onto more lines in a narrow window.

| Card | Shows |
|---|---|
| **Platform** | **Model** (the Raspberry Pi model), **Release** (the Linux kernel's release), **Kernel** (the kernel's build string), **Distro** and **Version** (the operating system) |
| **CPU** | **Processor** (for example Cortex-A76 on a Pi 5), **Architecture**, **Core Count** |
| **Memory** | **Total**, **Used** (without caches) and **Usage** (in %, counted from the memory still available) |
| **Disk** | **Device** (the memory card or drive the system runs from, for example `SD card, mmcblk0`), **Total**, **Used**, **Usage** |

Memory and Disk are updated every 5 s.

**Time** shows `Robot time:` with the date, the time and the time zone the dashboard shows times in. Choose another
zone in **Show times in** and press **Apply**: every time on the dashboard and in the tools follows it at once, for
everyone who opens the dashboard. The logs keep UTC inside. The first choice, `system`, uses the Pi's own zone. The
zone is saved in `config/system.xml`.

The line under it says whether the clock is right:

| Line | Means |
|---|---|
| `Clock: synchronised from the internet (NTP).` | the time is right |
| `Clock: NOT synchronised — no internet time. It runs on the Pi's real-time clock, which keeps time through a power cut only with its coin battery fitted; check it is right.` | no internet: the Pi's clock keeps the time |
| `Clock: NOT synchronised — no internet time. It runs on the Pi's real-time clock — none found: after a power cut the time may be wrong.` | no internet and no clock: check the time after a power cut |

## Control Board Strings

**CB Command**, **CB Status** and **CB Current Error** are text fields for the control box's mainboard. Runtime
<!-- version: runtime --> does not fill them, so they show `---`.

## Processes & cores

Which program runs on which processor core, and how. The Raspberry Pi has four cores, shared by a plan: core 3 for
RTI's real-time loop alone, core 2 for the CAN bus's interrupt threads alone, and cores 0 and 1 for everything else,
your own SSH sessions included. The help icon next to the title explains the plan. The card checks it once a second
while the tab is shown, and changes nothing.

The line under the title shows the plan and the load of each core. The table has one row per program: RTI,
self-collision worker, executor, GUI (the dashboard), supervisor, recorder, camera server, block program and firmware
flasher, then the CAN interrupt threads.

| Column | Shows |
|---|---|
| **Name**, **PID** | the program and its process number |
| **Cores** | the cores it may run on |
| **Scheduling** | `FIFO 99 (real-time)` for RTI; `OTHER` (normal) for the rest. `NOT RUNNING` for a program that should run; `not running` for the block program and the firmware flasher, which start only when needed |
| **CPU%** | the share of one core over the last second |
| **Mem**, **Threads** | its memory in MB and its number of threads |
| **Core plan** | `✓` when every thread follows the plan; otherwise `✗` and the first thread that does not, with its reason |

Open **Threads** to see every thread of these programs: its scheduling, the cores it may run on, the core it last ran
on, and its CPU share.

## Runtime

**Restart the runtime…** restarts RTI, the real-time process, after you plug in another arm or flash the drives. RTI
then loads the drives connected now: their torque constants, the robot's settings and its start-up checks.

!!! warning "Notice"
    The arm goes limp about 0.1 s after RTI stops, and homing is cleared. Park the arm, or support it, before you
    restart, and home it afterwards.

The button is refused while the arm is enabled (`Not restarted: the arm is ENABLED: park it (or support it) and Disable it first.`)
and in a simulated run. Confirm with **The arm is parked: restart**. RTI stops within about 2 s and is back a few
seconds later.

This restarts RTI only. It does not install an update: [Restart to apply…](#update) on the Update card does.

## Arms (homing)

The robot recognises which arm is connected, and a homing fails when a joint homes more than 1° away from where that
arm's joint always homes: a false stall, a skipped belt or a slipping coupling. This card shows the arms the robot
knows.

- The first line says how the last homing went: recognised, learning (an arm is learned over its first 3 homings),
  or `Last homing FAILED`, with the joints that were off.
- **Connected now** names the arm from its drive boards, before any homing, and says when a drive was replaced.
- The table lists each arm: its name, its ID (made once from its first homing), its status (`known` or
  `learning n/3`), the number of homings, how closely its joints repeat, and when it last homed.

| Control | Does |
|---|---|
| **Arm**, **New name**, **Rename** | gives the chosen arm a name |
| **Forget…** | deletes the arm's homing spots. It is learned again over its next 3 homings, and until then a false stall or a skipped belt is not caught. |
| **Learn a new arm on the next homing…** | lets the next homing learn a different arm instead of failing. Only for a different arm: with an arm the robot knows, a homing that matches none is a joint that could not move. Press it again to cancel. |
| **Accept as new reference…** | shows only after a failed homing. Accept it only after a deliberate mechanical change to that joint, and after one more homing that fails at the same spot. |

The editing is locked while the arm homes. Below, **Joints of the selected arm** shows how each joint repeats, and
**Homing history** each homing, newest first, with each joint's distance from its usual spot.

## Versions

The versions of everything the robot runs, the same as `robot.get_versions()` returns:

| Line | Shows |
|---|---|
| **Runtime** | the runtime's version, for example `<!-- version: runtime -->` |
| **Code** | the branch or release and the commit: `main @ 1a2b3c4d5e6f` on a git checkout, `v<!-- version: runtime --> @ …` on a runtime installed from a release |
| **Python**, **OS** | the Python and operating system versions |
| **Kernel** | the kernel's release, with `(real-time)` on the real-time kernel |
| **Hardware** | the arm and the gripper the configuration names, with their hardware revisions |
| **Description package** | the version of the robot's models (the package `source-robotics-descriptions`); `—` when it is not installed. See [The description package](../../simulation/description-package.md). |
| **Control box PCB** | the mainboard version set in `config/system.xml`, for example `v1 (configured)`: the board does not report it |
| **Board reports** | what the mainboard reports about itself. Runtime <!-- version: runtime --> receives none of it: `hw — · sw — · serial —`. |
| **Config files** | whether every configuration file read is in the current format |
| **Protocols** | the protocol numbers a client compares with its own |

The table below lists each drive (J1 to J6, and the gripper with a CAN gripper): its CAN id and the firmware, hardware
and serial number it reports. A firmware older than the runtime supports gets a note, for example
`110 (supported: 112 or newer)`. The drives appear after they have answered the start-up scan.

Most lines are read once when the dashboard starts. After a newly installed package they change when the dashboard
restarts: with the service, after a reboot, or from the front panel (**Settings**, **Restart GUI**). An update from the
Update card restarts it by itself.

## Update

Installs a new release of the runtime: **Check online** lists the releases on GitHub, or upload a release file
(`.rcb`). The card prepares the release while the robot runs, and **Restart to apply…** installs it. Under
**Updates on this box**, each update has a report, and **Go back to the version from before…** undoes the last one.
How to update, step by step: [Updating the runtime](../../rcb/05-software-setup/updating.md#from-the-dashboard).

## Save / restore this box { #save-restore-this-box }

A save is one file with what belongs to this robot and not to the runtime: the arm's calibration (mastering, the
homing references), the settings changed on this box, programs, cell files and the tools' measurements. Logs are not
in it. Keep it on your computer. After you flash a new memory card, or on another box, you put it back here.

### Save

Press **Save this box**. The browser downloads the file, `rcb-box_<box name>_<date and time>.tar.gz`. The box also
keeps its last 3 saves; the list under the card downloads them again. Download them: a memory card that fails takes
them along.

A save leaves out:

- the logs, caches and the simulator's files
- drive firmware (downloaded again when needed)
- files of more than 50 MB

A save measures itself first. When it would leave less than 500 MB free on the box, it is refused and writes nothing,
and the message names the largest folders. A save is refused while an update or a restore is prepared.

### Restore

1. Press **…or restore a save (.tar.gz)** and choose the file. The box checks it and shows **Ready to put back**, with
   a preview: which arms the save has and which the box knows now, and what happens to each file.
2. Park the arm (or support it) and disable it.
3. Press **Restart to restore…**, then **Restart now**. The runtime restarts with the save put back, and its first
   start is checked as after an update. **Cancel the restore** drops a prepared restore instead.

A restore writes only into the data and settings folders: `temp_data`, `programs`, `config`, `robots`, `grippers` and
`data_recipe`. It never writes code or keys. A settings file the save had changed gets the save's own values written onto the
installed release's file, as in an update. Files the box has and the save does not stay as they are.

Calibration belongs to an arm: a save put onto another arm does not move that arm's home. The preview names the arms
on both sides.

- **Undo the restore…** on the Update card puts the box back as it was before the restore.
- After a restore, you can no longer go back to the version from before the last update.
- A save made on a newer runtime than the box's can be restored, but update the box first if you can.

!!! note
    Restore works only on a box whose runtime came from a release file: the card image or an update. On a git
    checkout, Save works and Restore is refused.

A save does not hold the box's system settings: its network setting, its name, the hotspot and the login password.
After a new card, set them again.

## Login password

The password of the box's login account, for SSH and for `sudo`. Every card image starts with the same password, and
SSH login with a password is on, so anyone on the network can log in until you change it.

The card says whether the factory password is still set. **Change the password…** asks for the current password and
the new one twice:

- at least 8 characters and at most 128
- no line breaks, tabs or other control characters, and no space at the start or end
- not the factory password, and not the current one

A wrong current password is refused after a pause of 2 s. Keep the new password somewhere safe: a forgotten password
can only be reset with a screen and a keyboard on the box, or by flashing the card again. The dashboard uses plain
HTTP, so change the password only on a network you trust.

!!! note
    The dashboard checks the password when it starts and after a change made here. If you change it over SSH with
    `passwd`, the banner stays until the dashboard restarts (front panel: **Settings**, **Restart GUI**).

## Network

The box's name, its Ethernet address and its own Wi-Fi hotspot. The card updates every 2 s while the tab is shown.

Changing the name, the address or the hotspot needs the system tools of a card image from 2026-12-10 or newer. On a
box set up by hand, or with an older card image, the card shows the addresses only and says so, and the hotspot reads
`Not on this box`.

### Box name

Computers and phones find the box by its name: `http://par6-xxxx.local`, where `xxxx` comes from the Raspberry Pi's
serial number. Windows 10 and 11, macOS, iPhones, Linux and most Android phones find `.local` names; on a phone that
does not, use the address. The name is also the Wi-Fi name of the box's hotspot.

**Change…** renames the box: letters a-z, digits and hyphens, at most 32 characters, not starting or ending with a
hyphen. Capitals become small letters. The new name works at once, with no restart. Devices on the hotspot drop and
have to join again under the new name. Each box on a network needs its own name; a second box with the same name adds
`-2` to it.

### Ethernet

| Line | Shows |
|---|---|
| **Cable** | `connected`, `not connected` or `no Ethernet port` |
| **Address** | each address of the port: `(from the router)`, `(the box's own: no router answered)` for a 169.254.x.x address, or `(fixed)` |
| **Gateway**, **DNS** | the router and the name servers the box uses |
| **By name** | the dashboard's address by name |
| **Network card** | the port's MAC address, for a reservation in the router |
| **Setting** | `Automatic` or `Fixed`, with the address |

**Automatic**, as the box comes: the box takes the address a router gives it, or gives itself a 169.254.x.x address
when no router answers, as Windows and macOS do.

**Set a fixed address…** sets one address the box always uses, with a router or without. Give:

- **Address**, in the same range as your other devices, used by no other device and outside the range the router
  hands out
- **Mask**, as `255.255.255.0` or `24`, from 8 to 30
- **Gateway** and **DNS servers** (up to three), needed only to reach the internet, for example to check for updates
  online. Both are usually the router's address.

The address must be a device address of its network. A 10.x.x.x address is refused: it overlaps the hotspot's
10.42.0.x.

**A new setting is tried first.** Before it tries a fixed address, the box checks that no other device answers on it.
Then it uses the new setting at once, and goes back by itself after 2 minutes unless you press **Keep**. Open the
dashboard at the new address and press **Keep** there: that proves you can reach the box on it. **Undo now** goes back
at once. A restart of the box during the 2 minutes goes back too. A page opened at the old address stops answering.

**Back to automatic…** is tried the same way. Find the new address on the front panel (Info, Network, IP) or open
`http://par6-xxxx.local`, and press **Keep** there.

If another device answers on the box's fixed address when the box starts, the box does not fight over it: it uses an
automatic address until its next start, and the card says so in red. Give the other device another address, give the
box another fixed address, or make a reservation in the router. **Check again** takes the fixed address back as soon
as no other device has it.

!!! tip "A reservation in the router"
    On a network with a router, a reservation is often the best way to a fixed address: keep the box on automatic, and
    tell the router to always give the box's MAC address (the **Network card** line) the same address. Routers call
    it DHCP reservation, static lease or address reservation.

When a fixed address cuts the box off its network, put it back on automatic at the box, with the front panel's
buttons B1 and B2 (a tap moves, a hold of B2 selects):

1. On the home screen, tap to **Settings** and hold B2.
2. Tap to **Ethernet to auto** and hold B2.
3. The screen asks `Ethernet to auto?`: hold B2 to confirm, or tap to cancel.

The box takes an automatic address at once and keeps it, without the 2-minute try. **Info**, **Network** shows the new
address (**IP**) and `auto` in the **Eth** line.

### Wi-Fi hotspot

The box can make its own Wi-Fi network. A phone or a laptop joins it and opens the dashboard at `http://10.42.0.1`.
It reaches only the box: the box gives no internet, and nothing passes to the Ethernet side. A phone may have to have
its mobile data off to open the page.

| Line | Shows |
|---|---|
| **Hotspot** | the switch, and `On`, `Off`, `Switching on…`, `Switching off…` or `Error` |
| **Name** | the hotspot's Wi-Fi name: the box's name |
| **Password** | hidden until you press the eye button; `made when it is first switched on` before then |
| **Open** | the dashboard's address on the hotspot |
| **Joined** | how many devices are on it now |

The hotspot is off on a new card. It stays on or off through a restart. It uses 2.4 GHz, channel 6, with WPA2. Its
password is 12 random characters, one per box. **New password…** makes a new one, for when someone who should no
longer join knows it: every device on the hotspot drops and has to join again with the new one.

Switching the hotspot off from a page opened through the hotspot asks first, because the page stops there. Switch it
on again at the box: front panel, **Settings**, **Wi-Fi hotspot**. The front panel's **Info**, **Wi-Fi** page shows
the name, the password and the address while the hotspot is on.

If the box froze or lost power within its first minute with the hotspot on, it starts the next time with the hotspot
off.

## Sound

The robot plays tones through one drive's motor. Nothing moves. A tone plays with the arm enabled or disabled, but
not with the motors off.

Each of the robot's own sounds has a switch, a **Tune** and a ▶ button that plays it:

| Sound | As shipped |
|---|---|
| **Ready after start** (about 13 s after a start) | off, arpeggio |
| **Homing done** | on, rise |
| **Error latched** | on, low double |
| **Identify this arm** | on, fanfare |

**Programs' tones (beep, play_tune, play_sound)** lets programs play tones; ▶ needs it on too. The switches and tunes
are saved as soon as you change them.

| Setting | As shipped | Range |
|---|---|---|
| **Playing drive** | J2 | J1 to J6: the gripper's drive plays no sound |
| **Robot's own sounds on** | q (louder) | q (louder) or d (no torque) |
| **Loudness (mA)** | 290 | 10 to 1000; never more than the drive's own current limit |
| **Voltage cap (mV)** | 3600 | 500 to 6000 |

These four are saved only when you press **Save**. Everything is saved in `config/system.xml` and used at once.

**Identify this arm** plays the identify tune, so you can tell which arm this dashboard controls. **Program tone (A4)**
plays 440 Hz for 0.4 s. At rest, the robot's own sounds and ▶ play on the axis chosen above. In EXEC, JOG and the
streaming modes they play on d, and programs' tones always do: d gives no torque, so a tone during a move never
disturbs it or the contact checks.
