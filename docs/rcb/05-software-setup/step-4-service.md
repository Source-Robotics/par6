# Step 4: The service

`scripts/setup_system.sh` does the part of the setup the repository cannot carry, and checks all of it. With `sudo`
it sets up:

- **Groups:** your user in `dialout`, `i2c`, `gpio` and `video`, for the UART to the mainboard, the display's I2C, the
  GPIO header and the wrist camera.
- **Password-free sudo** for the commands the runtime runs with `sudo` (bringing up `can0`, placing the CAN chip's
  interrupt threads, the display menu's reboot and power off), in `/etc/sudoers.d/10-rcb-runtime`, only where your
  user still needs a password for them.
- **The service:** `autorun.service`, and `autorun.sh` next to the repository folder, enabled but not started, with
  `LimitMEMLOCK=infinity` so the real-time loop can lock its memory and `LimitRTPRIO=99`, the real-time loop's
  priority. No capability on the `python3` program is needed; the check notes one left from an older setup, with the
  command that removes it.
- **Log limits:** the journal at 200 MB, syslog at 50 MB.
- **Shared memory that survives a logout:** `RemoveIPC=no` for the login manager. By default Ubuntu deletes a user's
  shared memory when that user's last login session ends (SSH, VS Code), and the runtime runs as that user: its
  programs then no longer see each other's data until the service is restarted.

Run it from the runtime's folder, with the addresses of the PCs that may send commands (more in
[Step 5](step-5-network.md)):

```bash
sudo bash scripts/setup_system.sh --allowed-ips "192.168.0.42"
```

Several addresses are separated by commas. Then log out and in again, or reboot, so the new groups apply. A second run
changes nothing that is already right.

!!! success "Check"
    ```bash
    bash scripts/setup_system.sh --check
    ```

    It ends with exit code 0 (`echo $?` prints `0`) when nothing is missing. Each missing item is a `MISSING` line,
    followed by the command that fixes it. Run the check with the arm disabled: it starts a Python that imports the
    runtime's packages, and that slows the real-time loop for a few seconds.

`autorun.service` is the runtime's only service. A second copy of the runtime started next to it (by hand, or from
another service) refuses to start and names the one that runs.

## Starting and stopping

```bash
sudo systemctl restart autorun.service      # every process; the arm is no longer homed: home it again
sudo systemctl stop autorun.service         # the drives let go of the arm about 0.1 s later: support or park it first
journalctl -u autorun.service -f            # the service's output
```
