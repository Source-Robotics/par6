# Setting up from the card image

The card image is the control box's whole system on one file: Ubuntu with the real-time kernel, the runtime, its
Python environment and the PAR6 description package. On this page you write it to a microSD card, start the box and
change its login password. You end with the dashboard open on your computer.

## 1. What you need

- **A microSD card of 32 GB or more** is recommended. Writing the image erases everything on it.
- **A computer with a card reader**, with Windows, macOS or Linux.
- **A way from your computer to the box**, one of these:
    - an Ethernet cable from the box to the robot's network;
    - an Ethernet cable straight from the box to your computer;
    - no cable: the box's own Wi-Fi hotspot, switched on at the front panel ([part 4](#4-using-the-boxs-wi-fi-hotspot)).

    None of them needs the internet. Which network the robot belongs on: [Step 5: Network](step-5-network.md).

??? info "Why 32 GB"
    The system uses about 4 GB of the card. An update needs 3 GB free while it installs: the new release and its
    Python environment sit next to the old ones. The updater refuses an update with less than 3 GB free.

    The card also fills over time. The box keeps the runtime from before the last update, each update's report, its
    last three saves and its logs. A 32 GB card leaves room for all of them.

## 2. Writing the card

We write cards with Raspberry Pi Imager. It reads the packed image directly, writes it and checks the copy.

1. Download the card image from the [RCB-rpi5-image releases](https://github.com/Source-Robotics/RCB-rpi5-image/releases):
   the file that ends in `.img.zst`. Do not unpack it.
2. Install Raspberry Pi Imager from [raspberrypi.com/software](https://www.raspberrypi.com/software/) and open it.
3. Put the microSD card into the card reader.
4. Under **Device**, choose **Raspberry Pi 5**.
5. Under **Operating system**, scroll to the bottom of the list and choose **Use custom**.

    ![Picture needed: Raspberry Pi Imager's operating system list, with Use custom at the bottom](../../assets/placeholder.svg){ width="560" }

6. Pick the `.img.zst` file you downloaded.
7. Under **Storage**, choose the microSD card. Check its size: the wrong drive would be erased.

    ![Picture needed: Raspberry Pi Imager's storage list, with the microSD card selected](../../assets/placeholder.svg){ width="560" }

8. If Imager offers customisation, choose **Skip customisation**. The image makes its own user and names itself;
   customisation can change both.
9. Press **Write**, then **I understand, erase and write**.

    ![Picture needed: Raspberry Pi Imager's warning before it erases the card](../../assets/placeholder.svg){ width="560" }

10. Wait. Imager writes the card, then reads it back to check it. This takes a few minutes.
11. Press **Finish** and take the card out. If your computer still shows the card's drives, eject them first.

!!! success "Check"
    Imager ends with the message that the card was written. If it reports an error while writing or checking, write
    the card again; if the error comes back, use another card.

??? info "Other ways to write the card"
    Any tool that writes a raw image to a card works, such as balenaEtcher, or `dd` on Linux. A tool that cannot
    read `.zst` needs the file unpacked first, with zstd or 7-Zip. Do not copy the file onto the card as a file: the
    card would not start.

## 3. The first start

1. Switch the box off.
2. Put the card into the Raspberry Pi's card slot.
3. Connect the box's Ethernet port to the robot's network, or straight to your computer.
4. Switch the box on.
5. Wait for the front panel's home screen. Its third row shows the box's address, such as `IP 192.168.0.218`. The
   first start takes a few minutes longer than later ones.

    On a cable straight to your computer, the address starts with `169.254`. The box and the computer each give
    themselves one when no router answers, which takes about a minute.
6. On your computer, open the dashboard in a browser: `http://<address>:8081`, with the address from the front panel.

    The box also has a name on the network: `par6-` and the last four characters of the Raspberry Pi's serial number.
    When your computer finds names on the local network, `http://par6-xxxx.local:8081` opens the dashboard too. The
    front panel's **Network** info page shows the name as **Host**.

7. Open the **System Info** tab.

!!! success "Check"
    The **Update** card names the runtime, "installed by the updater", and lists one update: **first install (the
    image build)**.

    ![The Update card on a newly written card: the runtime installed by the updater, and its first install](../../assets/rcb/dashboard-update-card-first-install.png){ width="760" }

    If the dashboard does not open, check that your computer is on the same network as the box. The address on the
    front panel is the one to use. On a cable straight to your computer, wait a minute and try
    `http://par6-xxxx.local:8081`.

??? info "What the box has after the first start"
    - The user **robot**, with the factory password `boxsetup`. It is the user for SSH and for `sudo`.
    - SSH on, with password login.
    - The runtime in `/home/robot/Desktop/RCB-Runtime`, started as a service at boot.
    - Ethernet that takes its address from a router (DHCP), or gives itself one (`169.254.x.x`) when no router
      answers.
    - Wi-Fi only as the box's own hotspot, off until it is switched on. The box does not join other Wi-Fi networks.
    - The name `par6-xxxx`, set once at the first start.

    The box needs no boot configuration or installation by hand: the image has done
    [Step 2](step-2-boot-configuration.md) to [Step 4](step-4-service.md), without a list of computers that may send
    commands. [Step 5](step-5-network.md) and [Step 6](step-6-system-check.md) still apply.

## 4. Using the box's Wi-Fi hotspot

The box can make its own Wi-Fi network. A phone, a tablet or a laptop joins it and opens the dashboard, with no router
and no cable. The hotspot is off until you switch it on, and it stays as you set it after a restart.

The front panel has two buttons: **B1** on the left, **B2** on the right. A press moves; holding a button for about a
second selects.

1. Press **B1** or **B2** until the **Settings** tab is selected, then hold **B2** to open it.
2. **Wi-Fi hotspot** is the first item. Hold **B2** to switch it on. Its value goes from **OFF** to **...**, then
   **ON**.

    ![The front panel's Settings list with the Wi-Fi hotspot switched on](../../assets/rcb/panel-settings-wifi-hotspot-on.png){ width="384" }

3. Hold **B1** to go back to the tabs. Select the **Info** tab and hold **B2** to open it.
4. Press **B2** until the **Wi-Fi** page. It shows the network's **Name**, its password (**Pass**) and the address
   to open (**Open**).

    ![The front panel's Wi-Fi page: the network's name, its password and the dashboard's address](../../assets/rcb/panel-info-wifi.png){ width="384" }

5. On the phone or the laptop, join the Wi-Fi network with that name and password.
6. Open `http://10.42.0.1:8081` in its browser.

!!! success "Check"
    The dashboard opens. The phone may say that the network has no internet: that is right, the hotspot only reaches
    the box. Keep the phone on it. On the panel's **Wi-Fi** page, **Joined** counts the devices on the hotspot.

To switch the hotspot off, hold **B2** on **Wi-Fi hotspot** again.

??? info "About the hotspot"
    - Each box makes its own password, the first time the hotspot is switched on. Only the front panel shows it, so
      only someone at the box can read it.
    - The box gives the devices that join an address, but no way to the internet: a phone keeps using its mobile data
      for everything else. Nothing passes between the hotspot and the Ethernet port.
    - It is a 2.4 GHz network on channel 6, with WPA2.
    - The panel shows **ERR** when the hotspot could not start. Switch it off and on again; if **ERR** stays, the
      box's Wi-Fi does not work.

## 5. Changing the login password

Every box from the image starts with the same password, `boxsetup`. Until you change it, anyone on the network can log
in to the box over SSH. The dashboard shows a red banner at the top for as long as the factory password is set.

![The dashboard's banner while the factory password is set](../../assets/rcb/dashboard-password-banner.png){ width="760" }

1. Press **Change the password…** in the banner. The same button is on the **Login password** card in **System
   Info**.
2. Type `boxsetup` in **Current password**.
3. Type the new password in **New password** and again in **New password again**. It needs at least 8 characters.
4. Press **Change the password**.

    ![The dialog that changes the login password of robot](../../assets/rcb/dashboard-password-dialog.png){ width="480" }

The new password is the one for SSH and for `sudo`. Keep it somewhere safe: a forgotten password can only be reset with
a screen and a keyboard on the box, or by writing the card again.

!!! warning "Change it on a network you trust"
    The dashboard is plain HTTP: the password crosses the network unencrypted. Change it only on a network you trust,
    such as the robot's own.

!!! success "Check"
    The red banner is gone. Log in with the new password from your computer: `ssh robot@<address>`.

## 6. Next

- Let your control PC send commands: [Step 5: Allowing your PC](step-5-network.md#allowing-your-pc). Log in with
  `ssh robot@<address>` and run the commands in `/home/robot/Desktop/RCB-Runtime`.
- With the arm connected, check the first start: [Step 6: System check](step-6-system-check.md).
- Keep a copy of the box's calibration and settings: [Saving and restoring the box](save-restore.md). Make the first
  save once the arm is set up and homed.
- Install a newer runtime from the dashboard: [Updating the runtime](updating.md).
