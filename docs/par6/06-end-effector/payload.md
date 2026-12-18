---
status: new
---

# Declaring a payload

The **payload** is the part the gripper holds. A PAR6 carries up to **0.5 kg** besides its gripper. The robot does not
weigh the part: a program tells it the part's mass and where its centre of mass is, each time the gripper picks a part
up or lets it go.

## Why the robot needs to know

The robot's model of the arm holds every link and the gripper. A declared part is added to the gripper, and the
model is rebuilt at once, in every mode. It is used for:

- **Gravity compensation.** The motors carry the part's weight. In freedrive, a declared part floats with the arm;
  an undeclared one lets the arm sink.
- **The feedforward of a move.** The torque a move needs to speed the part up and slow it down is sent to the
  motors with the motion, instead of being left to the position control to make up.
- **Contact and collision detection.** The robot compares the torque its joints give with what its model expects.
  The weight of an undeclared part reads as a contact.

## Declaring it

[`set_payload()`](../../programming/commands/safety-and-dynamics/set_payload.md) takes the mass in kilograms and the
centre of mass in metres, in the tool frame: its origin is the tool centre point, and +z points from the flange
toward the jaws.

```python
robot.close_gripper()
robot.set_payload(0.2, (0.0, 0.0, 0.03))    # a 200 g part, its centre 30 mm beyond the tool centre point
...
robot.open_gripper()
robot.set_payload(0)                        # the gripper alone again
```

| Value | Range | As shipped |
|---|---|---|
| Mass | 0 to 0.5 kg (`<max_payload_kg>` in the robot's XML file) | 0 kg |
| Centre of mass | at most 0.5 m from the tool centre point | the tool centre point |

A mass outside the range is refused (`PAYLOAD_LIMIT`). The payload is 0 kg again each time the robot software
starts. [`latest_status()`](../../programming/commands/status/latest_status.md)`["payload"]` shows the payload in
force.

!!! danger "Danger"
    Declare what the gripper really holds, and call `set_payload(0)` once it lets go. In freedrive, a declared mass
    that the arm does not carry pushes the arm up, and an undeclared one lets it sink.

## Holding the full payload

With a part of 0.5 kg, joint 5 can move back and forth slowly while the arm holds a position: about a quarter of a
degree to each side, one cycle every one to two seconds. The joint's drive works against the joint's static
friction: the joint sticks, the drive pushes harder, the joint breaks loose and sticks again on the other side. It
was measured in a pose where joint 5 needed 62 % of its current limit to carry the part.

This is a known issue of runtime 5.0.0 ([Known issues](../09-troubleshooting/known-issues.md), KI-9), and no fix is
confirmed yet. A lighter part, or a pose in which joint 5 carries less of the part's weight, should make the movement
smaller; neither has been measured.
