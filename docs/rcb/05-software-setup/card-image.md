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
4. Under **Device**, choose **Raspberry Pi 5**, then press **Next**.

    ![Raspberry Pi Imager's device list with Raspberry Pi 5 selected](../../assets/rcb/imager-device-raspberry-pi-5.png){ width="560" }

5. Under **OS**, scroll to the bottom of the list and choose **Use custom**.

    ![Raspberry Pi Imager's operating system list, with Use custom at the bottom](../../assets/rcb/imager-os-use-custom.png){ width="560" }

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
6. On your computer, open the dashboard in a browser: `http://<address>`, with the address from the front panel.

    The box also has a name on the network: `par6-` and the last four characters of the Raspberry Pi's serial number.
    `http://par6-xxxx.local` opens the dashboard too, without the address. The front panel's **Network** info page
    shows the name as **Host**. You can give the box a name of your own ([part 6](#6-the-boxs-name)).

7. Open the **System Info** tab.

!!! success "Check"
    The **Update** card names the runtime, "installed by the updater", and lists one update: **first install (the
    image build)**.

    ![The Update card on a newly written card: the runtime installed by the updater, and its first install](../../assets/rcb/dashboard-update-card-first-install.png){ width="760" }

    If the dashboard does not open, check that your computer is on the same network as the box. The address on the
    front panel is the one to use. On a cable straight to your computer, wait a minute and try
    `http://par6-xxxx.local`.

??? info "What the box has after the first start"
    - The user **robot**, with the factory password `boxsetup`. It is the user for SSH and for `sudo`.
    - SSH on, with password login.
    - The runtime in `/home/robot/Desktop/RCB-Runtime`, started as a service at boot.
    - The dashboard on the normal web port 80 and on port 8081: `http://<address>` and `http://<address>:8081` both
      open it.
    - Ethernet that takes its address from a router (DHCP), or gives itself one (`169.254.x.x`) when no router
      answers. A fixed address can be set in the dashboard ([part 7](#7-a-fixed-ethernet-address)).
    - Wi-Fi only as the box's own hotspot, off until it is switched on. The box does not join other Wi-Fi networks.
    - The name `par6-xxxx`, set once at the first start. It can be changed in the dashboard
      ([part 6](#6-the-boxs-name)).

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
6. Open `http://10.42.0.1` in its browser.

!!! success "Check"
    The dashboard opens. The phone may say that the network has no internet: that is right, the hotspot only reaches
    the box. Keep the phone on it. On the panel's **Wi-Fi** page, **Joined** counts the devices on the hotspot.

!!! tip "If the page does not open on a phone"
    - **Chrome on Android shows `ERR_LOCAL_NETWORK_PERMISSION_MISSING`.** Android 17 lets an app reach devices on
      the local network only with a permission. Open the phone's **Settings**, then **Apps**, **Chrome**,
      **Permissions**, **Nearby devices**, and choose **Allow**. Then restart the phone, also when it already said
      **Allow**: on our phone, only the restart made it work.
    - **The page still does not load.** Switch off the phone's mobile data while you use the hotspot. Some phones send
      everything over mobile data when a Wi-Fi network has no internet.
    - **A quick check:** open the same address in another browser, such as Firefox.

To switch the hotspot off, hold **B2** on **Wi-Fi hotspot** again. The dashboard can do it too: the **Network** card
on the **System Info** tab has a switch for the hotspot and shows its name and password. When the dashboard is open
through the hotspot, the card asks before it switches it off, because the page then stops.

??? info "About the hotspot"
    - Each box makes its own password, the first time the hotspot is switched on. The front panel and the
      dashboard's **Network** card show it. **New password…** on the card makes another one, for when someone who
      should no longer join knows it. Every device on the hotspot then has to join again.
    - The box gives the devices that join an address, but no way to the internet: a phone keeps using its mobile data
      for everything else. Nothing passes between the hotspot and the Ethernet port. The box can be on its Ethernet
      network and run the hotspot at the same time.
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

## 6. The box's name

Computers and phones find the box by its name, without its address: `http://par6-xxxx.local`. The box's Wi-Fi hotspot
has the same name. Windows 10 and 11, macOS, iPhones, Linux and most Android phones find `.local` names. On a phone
that does not, use the address.

Each box on a network needs its own name. With several boxes on one network, give each one a name that says which
robot it is, such as `par6-lab`:

1. Open the dashboard and its **System Info** tab.
2. On the **Network** card, press **Change…** next to **Box name**.
3. Type the new name: lowercase letters `a` to `z`, digits and hyphens, at most 32 characters. It may not start or
   end with a hyphen.
4. Press **Rename**.

    ![The dialog that renames the box](../../assets/rcb/dashboard-network-rename-dialog.png){ width="480" }

!!! success "Check"
    `http://<new name>.local` opens the dashboard. The front panel's **Network** info page shows the new name as
    **Host**.

The address does not change, and the name stays after a restart and after an update. A page opened by the old name
stops: open the new one. Phones and laptops on the hotspot have to join it again under the new name.

If two boxes on one network have the same name anyway, the second one adds `-2` to its name by itself and is found as
`<name>-2.local`.

## 7. A fixed Ethernet address

The box's address is automatic: a router gives it one, or the box gives itself a `169.254.x.x` address when no router
answers. A router can give a different address later. A fixed address is one you choose. The box keeps it, with a
router or without.

With the box's name ([part 6](#6-the-boxs-name)), you often need no fixed address: the name finds the box whatever its
address. Set a fixed address when:

- a program, a PLC or a ROS setup has the robot's address written in it;
- the robot and its PC are on their own switch, with no router, and you want addresses you know: for example the box
  `192.168.1.50` and the PC `192.168.1.10`;
- the network's administrator gives each device its address.

!!! tip "The same address every time, on a network with a router: a reservation"
    Keep the box automatic and, in the router's settings, reserve an address for the box's network card. The router
    then always gives the box that address and never gives it to another device. The address is fixed in the router,
    not in the box: when the box moves to another network, it simply gets that network's address there.

    The router asks for the network card's ID, its MAC. The **Network** card shows it as **Network card**, such as
    `88:a2:9e:51:1d:ab`. Look for "DHCP reservation", "static lease" or "address reservation" in the router's
    settings.

Choose the address before you start:

- **The range:** the same as the other devices'. With the usual mask `255.255.255.0`, that means the same first three
  numbers.
- **Free:** no other device may use it. The box checks this before it tries the address: it refuses one that another
  device answers on, and shows that device's network card ID.
- **Outside the router's pool:** if the network has a router, outside the range of addresses it hands out itself. The
  router does not know about a fixed address set in the box. If the address is inside its pool, the router can give
  it to a phone or a laptop, for example while the box is switched off. The router's settings show the pool: look for
  "DHCP range" or "address pool". It is often `.100` to `.199`, or `.2` to `.254`.
- **Gateway and DNS:** the router's address. The box needs them only to reach the internet, such as for updates
  **From the internet**. With no router, leave both empty.

??? info "The help on the Network card"
    The **(?)** next to **Setting** on the **Network** card explains the same: automatic and fixed addresses, the
    router's pool, another device on the address, and a reservation with this box's network card ID. The **(?)** next
    to **Box name** explains the name.

    ![The Network card's help on automatic and fixed addresses](../../assets/rcb/dashboard-network-help.png){ width="480" }

1. Open the dashboard and its **System Info** tab.
2. On the **Network** card, press **Set a fixed address…**.
3. Type the **Address** and the **Mask**. If the network has a router, type its address as **Gateway** and as
   **DNS servers**.

    ![The dialog that sets a fixed Ethernet address](../../assets/rcb/dashboard-network-fixed-dialog.png){ width="480" }

4. Press **Try it**. The box first checks that no other device answers on the address, then uses it at once. A
   dashboard opened at the old address stops answering.
5. Within 2 minutes, open `http://<new address>` and the **System Info** tab. If your computer is in another range,
   give it an address in the new range first.
6. On the **Network** card, press **Keep**.

    ![The Network card while a fixed address is tried, with Keep and Undo now](../../assets/rcb/dashboard-network-trying.png){ width="760" }

!!! success "Check"
    **Setting** on the **Network** card shows **Fixed:** and the address. The front panel's **Network** info page
    shows **Eth fixed**.

    ![The Network card with a fixed address kept](../../assets/rcb/dashboard-network-card-fixed.png){ width="760" }

    ![The front panel's Network page with a fixed address](../../assets/rcb/panel-info-network-fixed.png){ width="384" }

If nobody presses **Keep** within 2 minutes, the box goes back to the address it had. A restart within those 2 minutes
does the same. A wrong address therefore cannot lock you out for longer than that.

### If another device gets the address

Two devices on one address both lose their connection on and off: the network sends that address's traffic sometimes
to one, sometimes to the other. A router can give the box's fixed address to another device while the box is switched
off.

The box therefore checks again at each start. If another device answers on its fixed address, the box does not fight
over it: for that start it takes an automatic address, and says so.

- The **Network** card shows a red box with the other device's network card ID. **Setting** says that the fixed
  address is not in use now.
- The front panel's **Network** info page shows **Eth conflict**, and the automatic address as **IP**.

![The Network card when another device has the box's fixed address, with Check again](../../assets/rcb/dashboard-network-conflict.png){ width="700" }

![The front panel's Network page with Eth conflict](../../assets/rcb/panel-info-network-conflict.png){ width="384" }

Open the dashboard at the automatic address from the front panel, or at `http://par6-xxxx.local`. Then:

1. Give the other device another address, give the box another fixed address, or use a reservation in the router
   instead (the tip above).
2. Press **Check again** on the **Network** card. The box takes its fixed address back as soon as no other device
   answers on it. The next start does the same.

### Back to an automatic address

From the dashboard:

1. On the **Network** card, press **Back to automatic…**, then **Try automatic**.
2. Find the box's new address on the front panel's home screen (**IP**), or open `http://par6-xxxx.local`.
3. Open the **System Info** tab there, and press **Keep** on the **Network** card within 2 minutes.

At the box, when the dashboard cannot be reached on the fixed address:

1. Open the front panel's **Settings** tab.
2. Press **B2** until **Ethernet to auto**, then hold **B2**.

    ![The front panel's Settings list with Ethernet to auto selected](../../assets/rcb/panel-settings-ethernet-to-auto.png){ width="384" }

3. Hold **B2** again to answer **YES**. The box is automatic again at once, with no 2-minute try.

## 8. Next

- Let your control PC send commands: [Step 5: Allowing your PC](step-5-network.md#allowing-your-pc). Log in with
  `ssh robot@<address>` and run the commands in `/home/robot/Desktop/RCB-Runtime`.
- With the arm connected, check the first start: [Step 6: System check](step-6-system-check.md).
- Keep a copy of the box's calibration and settings: [Saving and restoring the box](save-restore.md). Make the first
  save once the arm is set up and homed.
- Install a newer runtime from the dashboard: [Updating the runtime](updating.md).
