# Updating the runtime

The dashboard installs a newer runtime on the box: from the internet, or from a file you upload. The box's own
settings, calibration and programs stay. The files from before stay on the box with a report, and one press puts them
back. You end with the new runtime running and checked.

## 1. Before you start

- **The arm stops.** An update restarts the whole runtime.
- **Internet, or a file.** **Check online** needs the box to reach GitHub. On a network without the internet, download
  the release's file on another computer and upload it.
- **3 GB free on the card.** The updater refuses an update with less.

!!! warning "The arm goes limp"
    Installing an update stops every runtime process: the arm goes LIMP and its homing is cleared. Park the arm or
    support it, and disable it, before you install. The dashboard refuses the restart while the arm is ENABLED.

## 2. Preparing the update

=== "From the internet"

    1. Open the **System Info** tab.
    2. On the **Update** card, press **Check online**. The card lists the newest releases with their size and date;
       **(newer)** marks one newer than the box's runtime.
    3. Press **Download and prepare** next to the release you want.

=== "From a file"

    1. On a computer with the internet, download the release's bundle from the
       [RCB-Runtime releases](https://github.com/Source-Robotics/RCB-Runtime/releases): the file that ends in `.rcb`.
    2. On the box's dashboard, open the **System Info** tab.
    3. On the **Update** card, press **…or upload a bundle (.rcb)** and pick the file. The card prepares it as soon as
       it is uploaded.

The card then shows each stage: the signature check, the unpacking and the Python environment. A release with new
Python packages takes a few minutes. Nothing the robot uses changes yet.

!!! success "Check"
    The card shows **Ready:** with the version, and a **PREVIEW** of what happens to the box's files. Its first line
    ends with **update &lt;version&gt; prepared: Restart to apply**.

    ![The Update card with an update prepared: Ready, the preview, and Restart to apply](../../assets/rcb/dashboard-update-card-prepared.png){ width="760" }

    **Cancel the prepared update** drops it again.

??? info "The signature, and I trust this file"
    Our releases are signed, and the box knows the keys that sign them (`release/keys` in the runtime's folder). The
    updater refuses a bundle that no key of the box signed: "the bundle is not signed by a key this box knows
    (release/keys): refused".

    A file of your own, such as a bundle you built yourself, has no signature the box knows. To install it, tick
    **I trust this file: install it even if no key of this box signed it** before you upload it. Tick it only when you
    know where the file came from.

## 3. Installing it

1. Park the arm, or support it, and disable it.
2. Press **Restart to apply…**.
3. The dialog **Install the update now?** says what happens. Press **Restart now**.
4. The runtime stops, the update is installed and the runtime starts again. The page reconnects in about a minute.
5. Home the arm. More: [Homing](../../par6/05-operating/homing.md).

!!! success "Check"
    Under **Updates on this box**, the update is **CHECKED**: "the dashboard answers and RTI accepted its
    configuration". **Report** shows what the update changed.

    ![The Update card after an update: the update checked, its report, and Go back](../../assets/rcb/dashboard-update-card-checked.png){ width="760" }

??? info "How the first start is checked"
    After an update, the updater watches the runtime's first start for 4 minutes. The dashboard must answer on port
    8081, and RTI must accept its configuration ("XML validation: OK" in `logs/RTI.log`). If either fails, the updater
    puts the runtime from before back by itself and starts it again. The card then says "The last update was rolled
    back", with the reason.

## 4. What happens to the box's files

The new release's files replace the old release's. The files the box made itself carry over: logs, data, programs
and notes. The preview counts them before you install.

A release file the box changed keeps the box's copy, unless the new release changed it too. Then the kind of file
decides:

- **A settings file** (`.xml`) is merged value by value. The box's own values stay, and the settings the new release
  adds are taken.
- **A code file** the box edited is replaced by the release's copy. The box's copy is kept in the update's `before/`
  folder.
- **Any other file**, such as a tool's calibration output, keeps the box's copy. The release's copy is kept in the
  update's `release/` folder.

The runtime folder from before stays next to the new one, as `RCB-Runtime_BACKUP`. Each update has a folder in
`~/.local/share/rcb-runtime/updates` on the box, with its report: the report lists every file of these kinds.

??? info "A box set up by hand from a git checkout"
    A runtime cloned with git ([Step 3](step-3-install.md)) updates the same way. Installing a release replaces the
    folder; the checkout is kept next to it as `RCB-Runtime_git-<commit>`, and **Go back** returns to it. The card
    says so above its buttons.

## 5. Going back

1. Park the arm, or support it, and disable it.
2. Under **Updates on this box**, press **Go back to the version from before…**.
3. The dialog **Go back to the version from before the last update?** says what happens. Press **Restart now**.
4. The runtime folder from before the last update is put back, and the runtime starts again.
5. Home the arm.

What the newer version wrote stays on the box, in `RCB-Runtime_FAILED`. Going back undoes one update: the last one.

!!! success "Check"
    The card's first line names the version from before.
