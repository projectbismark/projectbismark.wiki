This page provides instructions for installing the BISmark firmware on the Netgear N600, model number [WNDR3700v2] (http://support.netgear.com/app/products/model/a_id/17703), [WNDR3800] (http://support.netgear.com/app/products/model/a_id/18163) and [WDR3600] (http://www.tp-link.us/products/details/?categoryid=2268&model=TL-WDR3600) TP-Link N600 home routers.

**Already running BISmark?** If you already have BISmark installed on your router, please follow the instructions at this link to upgrade your router instead: [[Upgrading to lancre]].

## Supported hardware

BISmark currently supports the Netgear WNDR3700v2, WNDR3800  and TP-Link WDR3600v1 only. We hope to support
other Openwrt-capable routers eventually. We unfortunately don't support the Netgear WNDR3700(v1) as it may not have
sufficient flash memory capacity.

## Downloading the firmware image

Download the appropriate image file for your model of router:
* [Netgear WNDR3700v2](http://downloads.projectbismark.net/lancre/ar71xx/openwrt-bismark-lancre-ar71xx-generic-wndr3700v2-squashfs-factory.img)
* [Netgear WNDR3800](http://downloads.projectbismark.net/lancre/ar71xx/openwrt-bismark-lancre-ar71xx-generic-wndr3800-squashfs-factory.img)
* [TP-Link WDR3600v1](http://downloads.projectbismark.net/lancre/ar71xx/openwrt-bismark-lancre-ar71xx-generic-tl-wdr3600-v1-squashfs-factory.bin)

## Installing the firmware image

**Before proceeding, please let us know that you're installing the BISmark firmware by signing up at http://goo.gl/bxBB0. This will allow us to contact you regarding updates, etc.** Please include the MAC address on the bottom of your router in the "Notes or special instructions" section.

## Netgear

### Replacing the Netgear factory firmware

If your WNDR3700v2 still has the Netgear firmware on it, you can easily replace
it using the Netgear web-based interface:

0. Connect to one of the router LAN ports with an ethernet cable.
1. Access the router's management interface by navigating to
   http://www.routerlogin.net using a web browser.
2. Click on "Maintenance", and then select "Router Upgrade".
3. Click on the "Browse" or "Choose File" button and select the firmware image
   you downloaded above (i.e. openwrt-bismark-lancre-ar71xx-generic-wndr3700v2-squashfs-factory.img)
4. Click "Update".

The router will begin updating its firmware. Be patient -- do not power off or
restart the router. Wait until the router reboots and the power LED turns from
flashing green to solid green. 

1. Configure the ethernet port on your machine to obtain an IP address via
   DHCP.
2. Point your Web browser at http://myrouter.projectbismark.net (or, if that fails, to http://192.168.142.1). You should see a "Welcome to
   your BISmark home router" start page. This indicates that the firmware
   upgrade was successful.
3. Proceed to "Setting up your BISmark router" below.

<a name="lowlevel" />

### Low-level firmware installation using tftp (tftp-hpa package)

*Video instructions available here: http://www.youtube.com/watch?v=vIFZL5j4aok*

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

## TP-Link

### Replacing the TP-Link factory firmware

From the original TP-LInk factory firmware it's possible to install via web interface following these steps:

0. Connect to one of the router LAN ports with an ethernet cable.
1. Access the router's management interface (e.g. http://192.168.0.1).
2. Click on "System Tools", and then select "Firmware Upgrade".
3. Download bismark firmware (i.e. openwrt-bismark-lancre-ar71xx-generic-tl-wdr3600-v1-squashfs-factory.bin)
3. Rename the firmware file to a short name (e.g. firmware.bin)
4. Click on the "Browse" or "Choose File" button and select the firmware image
   you renamed above (i.e. firmware.bin)
5. Click "Upgrade".

The router will begin updating its firmware. Be patient -- do not power off or
restart the router. Wait until the router reboots and start blinking the blue LAN LED.

1. Configure the ethernet port on your machine to obtain an IP address via
   DHCP.
2. Point your Web browser at http://myrouter.projectbismark.net (or, if that fails, to http://192.168.142.1). You should see a "Welcome to
   your BISmark home router" start page. This indicates that the firmware
   upgrade was successful.
3. Proceed to "Setting up your BISmark router" below.

## Setting up your BISmark router

You can proceed to log into and configure your router by following the
instructions at http://projectbismark.net/participant/quickstart/

Please be aware that the current version of the BISmark firmware has some
known issues that we are working on fixing. Read about these issues at
http://projectbismark.net/participant/known_issues/

Finally, we want to keep in touch with people who install the BISmark firmware. [Please sign up here](https://docs.google.com/spreadsheet/viewform?formkey=dGRxbFNzYy1pSGxkT2xUeEtqMndHekE6MA#gid=0), and enter the MAC address of your router in the "Notes and Special Instructions" section down at the bottom of the page.
