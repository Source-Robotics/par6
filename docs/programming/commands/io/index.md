---
status: new
---

# I/O commands

The commands that switch the control box's isolated digital outputs and read its isolated digital inputs.

- **Pins 1 to 3** on each side. The robot reads and writes them every control cycle, in every mode.
- **An output keeps its level** until a program changes it, or until the robot software stops (a service stop or restart, or its real-time loop ending on an error): then every output switches off. At start every output is off.

<!-- command-overview: io -->
