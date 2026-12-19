---
status: new
---

# The description package

The description package holds the models of the PAR6 arm and its tools: the URDF packages for ROS and most planners,
and the MuJoCo models, each with its meshes. Since version 3.1.0 it is also a Python package on PyPI,
`source-robotics-descriptions`, which installs every model with one command. Its source is the repository
[Source-Robotics/robot_descriptions](https://github.com/Source-Robotics/robot_descriptions).

The robot itself uses the same files, so a model you load on a computer matches the arm the runtime controls.

## What is in it

| Product | What it is | Variants |
|---|---|---|
| `par6` | the PAR6 arm | `flange`, `msg`, `msg-tpu-glue`, `ssg48`, `ssg48-stock`, `pneumatic` (the tool on the arm) |
| `parol6` | the PAROL6 arm | the same six as `par6` |
| `msg` | the MSG gripper on its own | `solid`, `soft-tpu` (the jaws) |
| `ssg48` | the SSG48 gripper on its own | `solid`, `fin-ray` (the jaws) |
| `raft` | the leader arm for teleoperation | `leader` |

Every product comes in two formats: `urdf` (a ROS package with `package.xml`, the `.urdf` files and `meshes/`) and
`mujoco` (scene and model `.xml` files with `assets/`). A product has the same variants in both formats.

The models and meshes are licensed CC BY 4.0. The Python module and the ROS support code in the URDF packages are
licensed Apache-2.0.

## On the robot

The runtime installs the package with its other Python packages. Its `requirements.txt` pins the version the
release is made for, so you don't install it separately. The dashboard reads the models to draw the gripper's jaws,
and so does the tool that builds the self-collision geometry. The arm moves without them.

| Where | What you see |
|---|---|
| Dashboard, System Info, Versions | the line **Description package** with the installed version, `—` when it is not installed, and a note when it is older than the minimum |
| `scripts/check_system.py` | `PAR6 description package: 3.1.0 (needs 3.0 or newer)`, or a warning when it is missing or older |
| `robot.get_versions()` | `description_package`: `version`, `path`, `min` and `ok`; `path` is `None` when the package is not installed |

When the package is missing, install it in the robot's environment:

```bash
cd ~/Desktop/RCB-Runtime
.venv/bin/python -m pip install -r requirements.txt
```

Up to runtime 5.1, the runtime read the models from a folder `PAR6 Description` next to its own folder, filled by
the installer or by an update. Runtime 5.2 no longer reads that folder. An update leaves it in place, so going back to
an older runtime still works, and you can delete it once you no longer need to go back.

## On a computer

Install it with pip (Python 3.8 or newer). The download is about 52 MB.

```bash
pip install source-robotics-descriptions
```

To get the same models as a robot, install the version its runtime pins. Runtime 5.2 pins 3.1.0:

```bash
pip install source-robotics-descriptions==3.1.0
```

The module gives you paths. It loads no robotics library, so you open the file with the one you use:

```python
import source_robotics_descriptions as srd

srd.__version__                            # '3.1.0'
srd.package_dir("par6")                    # the folder of the PAR6 URDF package (par6_description)
srd.package_dir("par6", "mujoco")          # the folder of the PAR6 MuJoCo models
srd.variants("par6")                       # ['flange', 'msg', 'msg-tpu-glue', 'ssg48', 'ssg48-stock', 'pneumatic']
srd.model_file("par6", "msg")              # .../par6_description/par6_msg.urdf
srd.model_file("par6", "msg", "mujoco")    # the MuJoCo scene of the PAR6 with the MSG gripper
srd.model_file("msg", "solid", "mujoco")   # the MSG gripper alone, solid jaws
```

| Function | Gives |
|---|---|
| `package_dir(product, model_format="urdf")` | the folder of one model package |
| `model_file(product, variant=None, model_format="urdf")` | the file to open for one variant; `None` gives the package's default model |
| `variants(product, model_format="urdf")` | the variant ids, to pass to `model_file` |
| `package_info(product, model_format="urdf")` | the package's own description as a dict: `name`, `category` (`arm` or `gripper`), `packageVersion`, `license`, `entry` (the default model file) and `variants` |
| `PRODUCTS`, `FORMATS` | the valid products and formats |

An unknown product, format or variant raises `ValueError`, and its message lists the valid ones.

!!! note
    A model package keeps its meshes next to its model files and refers to them by relative paths, so a model file
    works where it is installed. Copy a whole package folder if you need the files elsewhere, never single files.

## Without pip

Each release of the description repository also attaches the models as ZIP files, one per product and format, and the
Python package file (`.whl`) for computers without access to PyPI:
[releases](https://github.com/Source-Robotics/robot_descriptions/releases). A ZIP unpacks to the same folder that
`package_dir` gives.
