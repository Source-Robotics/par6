# Step 5: Network

!!! danger "The runtime has no authentication"
    No password, no key, no encryption. The command port lets in a PC by its IP address only, which is easy to fake,
    and the dashboard has no login at all: anyone who can open it can enable the arm, jog it, run programs and change
    settings, install an update, put a save back, change the box's network setting, switch its Wi-Fi hotspot and,
    knowing the current one, change its login password. Run the robot on an isolated network: the robot, its control
    PC and nothing else, on a switch of their own or a direct cable. Never open ports 80, 8081, 29000, 30001, 30003,
    30004 or 30050 to a shared network, and never to the internet. The camera server and the recorder link check no
    address and have no login: anyone on the network can see the wrist camera's pictures and the arm's state.

!!! warning "Change the factory password"
    A box made from the card image starts with the same login password as every other card image, and SSH login with
    a password is on. Until you change it, anyone on the network can log in to the box. Every dashboard page shows a
    red banner while it is set: change it there, or on the
    [Login password](../../dashboard/05-diagnostics/system-info.md#login-password) card.

## The ports

| Service | Port | Who can use it |
|---|---|---|
| Command hub: the Python client and every other client (TCP) | 29000 | a PC whose address is in the allowed list |
| Real-time command stream (UDP) | 30001 | the paired PC, checked by its address |
| Real-time state stream (UDP) | sent to port 30002 of the paired PC | |
| Soft real-time stream over TCP: commands in, state out (SOFT_RTI) | 30003 | the paired PC, checked by its address |
| Telemetry (UDP) | sent from port 30030 to port 30003 of the telemetry destination: the robot itself as shipped, or the PC that asks for it | anyone it reaches can read it |
| Recorder link: every tick's telemetry packet (TCP) | 30004 | anyone who can reach it, one program at a time |
| Camera server: the wrist camera's pictures (HTTP, see [Camera stream](../../programming/03-tcp-ip/camera.md)) | 30050 | anyone who can reach it, up to 8 at a time |
| Dashboard (HTTP) | 8081; on a box made from the card image also 80 | anyone who can reach it |
| Motor tuner and firmware flasher (HTTP), while the tool runs | 8082, 8083 | anyone who can reach it |
| SSH: logging in to the box | 22 | anyone who knows the login password |

Port 30003 is two ports: TCP 30003 on the robot carries a SOFT_RTI stream over TCP, and UDP 30003 on the receiving
PC gets the telemetry. A firewall rule needs the protocol as well as the number.

On the card image, port 80 is passed on to 8081, so the dashboard opens without the port number:
`http://<robot address>`. Both work.

## Finding the robot

- **The front panel** shows the box's address: the **IP** line of the home screen, and **Info**, **Network**.
- **By name**, on a box made from the card image: `http://par6-xxxx.local`, where `xxxx` comes from the Raspberry
  Pi's serial number. Windows 10 and 11, macOS, iPhones, Linux and most Android phones find `.local` names.
- **Its own Wi-Fi**: on a box made from the card image, the box can make a Wi-Fi hotspot of its own. A phone or a
  laptop joins it and opens the dashboard at `http://10.42.0.1`. It is off on a new card: switch it on with the front
  panel's **Settings**, **Wi-Fi hotspot**, or on the dashboard.

The box takes its address from the router, or gives itself a 169.254.x.x address when no router answers, as on a
direct cable to a PC. To give it a fixed address, give it a new name, or switch the hotspot, use the dashboard's
[Network](../../dashboard/05-diagnostics/system-info.md#network) card. If a fixed address cuts the box off its network,
the front panel's **Settings**, **Ethernet to auto** puts it back on automatic. These settings belong to the box, not
to the runtime: an update or a save does not change them.

## Allowing your PC

The command hub accepts the addresses built into the runtime (the development PCs) and those in `RCB_ALLOWED_IPS`.
[Step 4](step-4-service.md)'s `--allowed-ips` writes that list into the service; run it again to change the list:

```bash
sudo bash scripts/setup_system.sh --allowed-ips "192.168.0.42,192.168.0.43"
sudo systemctl restart autorun.service
```

`--allowed-ips "*"` switches the address check off, so that any machine that reaches port 29000 can command the arm:
on an isolated network only. The real-time stream needs no entry: it follows the address of the PC's command
connection. The list holds single addresses: a PC that takes its address from a router or from the box's hotspot
(10.42.0.10 to 10.42.0.59) needs a fixed one, or a reservation in the router, to stay in it.

The telemetry stays on the robot as shipped. A program on a PC asks for it when it connects
([`subscribe_telemetry()`](../../programming/commands/diagnostics/subscribe_telemetry.md)) and gets it for as long
as it is connected, so nothing has to be set here. To send it to one PC always, set that PC's address in the
runtime's `config/system.xml` and restart the service (home the arm again afterwards):

```xml
<telemetry format="binary" destination="192.168.0.42"/>
```

`destination="broadcast"` sends to every device on the network, 250 packets a second: only on a wired network with
no Wi-Fi on it, because a Wi-Fi router can lose its 2.4 GHz network under that load. While the runtime runs,
[`set_telemetry_destination()`](../../programming/commands/diagnostics/set_telemetry_destination.md) changes it until
the next restart. The recorder link and the real-time state stream do not depend on it. More in
[Telemetry stream](../../programming/03-tcp-ip/monitoring.md).

!!! success "Check"
    On the control PC, the dashboard opens at `http://<robot address>:8081`, and a client connects
    ([`connect()`](../../programming/commands/connection/connect.md)). A PC whose address is not in the allowed list
    gets the answer `FORBIDDEN`, and the runtime logs `rejected connection from <address>`.
