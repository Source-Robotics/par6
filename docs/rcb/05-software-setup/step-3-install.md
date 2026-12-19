# Step 3: Installing the runtime

!!! warning "Not yet repeated on a clean machine"
    The installation follows how the reference robot was set up. A package the robot needs may still be missing from
    `requirements.txt`; [Step 4](step-4-service.md)'s check imports the runtime's main packages and names any that
    fail. The faults known so far: [Known issues](../../par6/09-troubleshooting/known-issues.md).

## 1. Python 3.11 as python3 { #python-311 }

Ubuntu 24.04 ships Python 3.12 as `python3`. The reference robot runs 3.11, and every version pinned in
`requirements.txt` was tested on it. The installer takes whatever `python3` is and accepts 3.12 without a word, so make
3.11 the `python3` first. It comes from the deadsnakes package archive:

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get install -y python3.11 python3.11-venv python3.11-dev
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 1
sudo update-alternatives --set python3 /usr/bin/python3.11
```

## 2. The runtime

The reference robot keeps the runtime in `~/Desktop/RCB-Runtime`. Any folder works: Step 4 sets the service up for
the folder you choose.

```bash
cd ~/Desktop
git clone https://github.com/Source-Robotics/RCB-Runtime.git
cd RCB-Runtime
git checkout v<!-- version: runtime -->
./scripts/install.sh
```

`git checkout` picks the release these pages describe. The installer asks before it installs packages with apt, makes
the environment `.venv` from `requirements.txt`, creates the folders `logs/` and `temp_data/`, and runs the system
check `scripts/check_system.py`. It does not set up the service; [Step 4](step-4-service.md) does.

On the control box (Linux on a 64-bit ARM processor, with Python 3.11) the installer holds every package to the
version in `requirements-lock.txt`, which is the set the release was tested with. On any other machine it installs the
versions `requirements.txt` names and, for the packages that file does not name, the newest that fit, and says so.

The robot's models come with the other packages: `requirements.txt` names the
[description package](../../simulation/description-package.md) `source-robotics-descriptions` in the version this
runtime is made for. The installer downloads about 52 MB for it. The dashboard uses the models to show the gripper's
jaws; the arm works without them. When the package is missing, the system check says so; install it with
`.venv/bin/python -m pip install -r requirements.txt`. Up to runtime 5.1, the installer put the models in a folder
`PAR6 Description` next to the runtime's folder instead. Runtime 5.2 no longer reads that folder.

The robot runs on `.venv`, and so do the tests and the tools. To see its packages, use
`.venv/bin/python -m pip list`; a plain `python3 -m pip list` shows the system's packages, which the robot does not
use.

!!! success "Check"
    `python3 --version` prints Python 3.11, and the installer ends with `Install finished`. In its system check, the
    Python line and every `Import` line read `OK`, and the `PAR6 description package` line shows its version. Two
    kinds of line may still be wrong, and are put right later: the UART, I2C device, GPIO chip and real-time priority
    lines read `WARN` until [Step 4](step-4-service.md) gives your user those rights, and `CAN can0 up` can fail until
    the runtime starts and brings the bus up ([Step 6](step-6-system-check.md)).
