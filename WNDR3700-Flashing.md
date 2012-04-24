# WNDR3700/WNDR3800 firmware installation

This page provides instructions for installing the BISmark firmware on the Netgear N600 home router, model number [WNDR3700v2] (http://support.netgear.com/app/products/model/a_id/17703) and [WNDR3800] (http://support.netgear.com/app/products/model/a_id/18163).

## Supported hardware

BISmark currently supports the Netgear WNDR3700v2 and the WNDR 3800 only. We hope to support
other Openwrt-capable routers eventually. We unfortunately don't support the WNDR3700(v1) as it may not have
sufficient flash memory capacity.

## Selecting the appropriate firmware image

Download the appropriate image file for your router, considering the following
notes:

* Use the image for the appropriate **hardware version** of your router.
  Consult the label on the back of the router (i.e. WNDR3700 **v2**) to
  determine the hardware version of your device. The WNDR3700 (with no 'v') is
  considered **v1**.
* Select a **-squashfs** image.
* If you are flashing from the Netgear web interface or using the instructions
  below, use a **-factory** image.
* If you are upgrading an existing Openwrt/BISmark installation using the
  `sysupgrade` utility, use a **-sysupgrade** image.

All images for the current release can be found [here](http://mirrors.projectbismark.net/quirm/).

If you are flashing a Netgear router with the Netgear factory firmware, you
almost certainly want to use this [image]
(http://mirrors.projectbismark.net/quirm/ar71xx/openwrt-bismark-quirm-ar71xx-wndr3700v2-squashfs-factory.img).

## Installing the firmware image

### Replacing the Netgear factory firmware

If your WNDR3700v2 still has the Netgear firmware on it, you can easily replace
it using the Netgear web-based interface:

0. Connect to one of the router LAN ports with an ethernet cable.
1. Access the router's management interface by navigating to
   http://www.routerlogin.net using a web browser.
2. Click on "Maintenance", and then select "Router Upgrade".
3. Click on the "Browse" or "Choose File" button and select the firmware image
   you downloaded above (i.e.
   bismark-openwrt-quirm-ar71xx-wndr3700v2-squashfs-factory.img)
4. Click "Upload".

The router will begin updating its firmware. Be patient -- do not power off or
restart the router. Wait until the router reboots and the power LED turns from
flashing green to solid green.

1. Configure the ethernet port on your machine to obtain an IP address via
   DHCP.
2. Point your Web browser at http://myrouter.projectbismark.net (or, if that fails, to http://192.168.142.1). You should see a "Welcome to
   your BISmark home router" start page. This indicates that the firmware
   upgrade was successful.
3. Proceed to "Setting up your BISmark router" below.

### Low-level firmware installation using tftp (tftp-hpa package)

This approach will allow you to recover a router that seems to be
"[bricked](http://en.wikipedia.org/wiki/Brick_(electronics\))". For a router that
already has Openwrt or BISmark on it, the
[sysupgrade](http://wiki.openwrt.org/doc/howto/generic.sysupgrade) approach is
preferable.

0. Turn off the router using the power switch on the rear of the device.
1. Configure an ethernet port on your machine with the address 192.168.1.2 and
   subnet mask 255.255.255.0.
    * Mac OS X users: use the Network pane in System Preferences.
    * Linux/Unix users: use Network Manager, ip, ifconfig, etc.
2. Connect port 1 on the router to your computer's ethernet port (make sure
   you connect to the router's ethernet port 1, not its WAN port)
3. Hold down the recessed "restore factory settings" button on the bottom of
   the router with a paperclip or similar instrument.
4. Turn on the router. The power LED will turn solid amber, flash amber, turn
   solid green, and then flash green. This takes over a minute.
5. Release the "restore factory settings" button.
6. Open a terminal and type the following commands to flash the router:

   ```
   $ tftp 192.168.1.1
   binary
   put <image_file_path>
   ```

A successful tftp will simply return no message; a failed one will eventually
time out and indicate so with an error message. **Waiting at least 5 minutes is
essential**. After the tftp succeeds you can disconnect the network cable with
no issues, and you can proceed to flash another router if desired. The router
should restart upon a successful upgrade. Be patient -- do not power off or
restart the router. Wait until the router reboots and the power LED turns from
flashing green to solid green.

7. Configure the ethernet port on your machine to obtain an IP address via
   DHCP.
8. Point your Web browser at http://192.168.142.1. You should see a "Welcome to
   your BISmark home router" start page. This indicates that the firmware
   upgrade was successful.
9. Proceed to "Setting up your BISmark router" below.

## Setting up your BISmark router

You can proceed to log into and configure your router by following the
instructions at http://projectbismark.net/participant/quickstart/

Please be aware that the current version of the BISmark firmware has some
known issues that we are working on fixing. Read about these issues at
http://projectbismark.net/participant/known_issues/

Finally, we want to keep in touch with people who install the BISmark firmware. [Please sign up here](https://docs.google.com/spreadsheet/viewform?formkey=dGRxbFNzYy1pSGxkT2xUeEtqMndHekE6MA#gid=0), and enter the MAC address of your router in the "Notes and Special Instructions" section down at the bottom of the page.