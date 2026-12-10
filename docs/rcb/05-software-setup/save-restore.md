# Saving and restoring the box

A save is one file with what belongs to this robot and not to the runtime: the arm's calibration (mastering, the
homing references), the settings changed on the box, programs, cell files and the tools' measurements. You keep it on
your computer. After a card is written again, restoring the save brings the robot's own files back.

A new system for the box comes as a new [card image](card-image.md), and writing a card erases it. Save the box before
you write a new card, and keep a recent save in case a card fails. Save again after mastering or homing the arm, and
after you change its settings.

## 1. Saving the box

1. Open the dashboard's **System Info** tab.
2. On the **Save / restore this box** card, press **Save this box**.
3. The browser downloads the save, a file named `rcb-box_<box name>_<date and time>.tar.gz`.
4. Keep the file on your computer, or anywhere off the box.

!!! success "Check"
    The card shows the save's summary: the box, the runtime, the arms, and the files in the save.

    ![The Save / restore card after a save: its summary and the saves kept on the box](../../assets/rcb/dashboard-save-card-saved.png){ width="760" }

The box also keeps its last three saves, in `~/.local/share/rcb-runtime/saves`. The card lists them with a
**Download** button. They live on the card: a card that fails takes them along, so download each one.

??? info "What is in a save, and what is not"
    A save has the files the box made itself, and the release's files the box changed. For each changed release file
    it also keeps the release's untouched copy, so that a restore onto a newer release can merge it. A `README.txt`
    in the file says the same as the card's summary.

    Left out are logs, caches, the simulator's scratch files, drive firmware (downloaded again when needed), the
    running runtime's markers and Python pickles. A file larger than 50 MB is left out too; the summary lists it, so
    that you can copy it by hand.

## 2. Restoring a save

A save is put back only onto a box whose runtime the updater installed: from the card image, or by an update. A box
with a git checkout can be saved, but not restored onto.

1. Open the dashboard's **System Info** tab.
2. On the **Save / restore this box** card, press **…or restore a save (.tar.gz)** and pick the save file.
3. The box checks the file. The card then shows **Ready to put back**, with a **PREVIEW** of what the restore does.
   Nothing the robot uses changes yet.

    ![The Save / restore card with a restore prepared: Ready to put back, the preview, and Restart to restore](../../assets/rcb/dashboard-save-card-restore-ready.png){ width="760" }

4. Read the preview. It names the arms this box knows now and the arms in the save, and each file it puts back.
5. Park the arm, or support it, and disable it.
6. Press **Restart to restore…**.
7. The dialog **Put the save back now?** says what happens. Press **Restart now**.
8. The runtime stops, the save's files are put back and the runtime starts again. The page reconnects in about a
   minute.
9. Home the arm. More: [Homing](../../par6/05-operating/homing.md).

!!! warning "The arm goes limp"
    A restore stops every runtime process, as an update does: the arm goes LIMP and its homing is cleared. Park the
    arm or support it, and disable it, first. The dashboard refuses the restart while the arm is ENABLED.

!!! success "Check"
    On the **Update** card, under **Updates on this box**, the restore is listed as **CHECKED**. The runtime's first
    start after a restore is checked the same way as after an update: [Updating the
    runtime](updating.md#3-installing-it).

**Cancel the restore** drops a prepared restore. While a restore is prepared, the box takes no update.

??? info "How a restore treats the files"
    - It puts back files under `config/`, `data_recipe/`, `grippers/`, `programs/`, `robots/` and `temp_data/`. A file
      elsewhere in the save is listed as not put back: copy it by hand if you want it.
    - It never puts back code, keys or Python pickles.
    - A settings file the save changed is merged onto the installed release's copy when the save was made on another
      release, as an update merges: the save's own values stay, the new release's new settings are taken.
    - A file the box has and the save does not have stays as it is.
    - Every file the restore replaces is copied first, into the restore's folder under
      `~/.local/share/rcb-runtime/updates`.

## 3. Undoing a restore

1. Park the arm, or support it, and disable it.
2. On the **Update** card, press **Undo the restore…**.
3. The dialog **Undo the restore?** says what happens. Press **Restart now**.
4. The runtime folder as it was before the restore is put back, and the runtime starts again.
5. Home the arm.

The folder with the save put back stays on the box, in `RCB-Runtime_FAILED`.

A restore takes the place of the last update for going back. After a restore, **Go back to the version from
before…** is no longer possible: the folder kept for it is replaced by the one from before the restore.

## 4. A save from another arm

The calibration is kept per arm, by the arm's ID. A save put onto a box with another arm does not move that arm's
home: the calibration table simply has the other arm in it as well.

The settings files have no arm in them: a restore puts the other box's settings onto this one. The preview names the
arms on both sides, so read it before you restore a save from another box.
