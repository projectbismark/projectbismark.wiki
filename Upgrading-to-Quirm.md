This page explains how you can upgrade your current BISmark router running the
'klatch' firmware to the new BISmark firmware release, codenamed 'quirm'.

### Is your BISmark router running the previous firmware release ('klatch')?

If you received a BISmark router from Georgia Tech or flashed your own router
with our firmware between September 2011 and March 2012, then you are running
the 'klatch' release. To confirm this, please go to your router's web page
(192.168.142.1 by default), click on the "Configure your Router" link, and log
in with your credentials. Navigate to the "Status" section. If you see that the
kernel version is 2.6.39.4 then you are confirmed to be running the 'klatch'
release.

## How to upgrade to the new BISmark firmare release ('quirm')

There are two approaches to upgrading your router with the latest BISmark
firmware:

1. The upgrade can be performed remotely by the BISmark team
2. You can perform the upgrade yourself

Both of these options are described in more detail below.

**Please note that upgrading the router takes time and may require some
reconfiguration afterward. Please do not begin the upgrade process unless you
have at least 30 minutes of spare time.**

### Remote upgrade by the BISmark team

The BISmark team is happy to upgrade your router remotely. If you'd like us to,
please contact us at bismark-core@projectbismark.net, and we can schedule a
time to perform the upgrade when you are not using your home network/Internet.

Remote upgrades are generally safe and fast, but there is a small chance that
the upgrade could unexpectedly fail. As such we ask that you schedule your
upgrade at a time when you do not have a pressing need for Internet
connectivity, and that you be reachable via telephone at the scheduled upgrade
time.

### Upgrading your BISmark router on your own

If you want to upgrade your BISmark router yourself, please follow these
instructions:

1. Download one of the following images, depending on the model of the Netgear
   router running BISmark:
    * [Netgear WNDR3700v2](http://downloads.projectbismark.net/quirm/ar71xx/openwrt-bismark-quirm-ar71xx-wndr3700v2-squashfs-sysupgrade.bin)
    * [Netgear WNDR3800](http://downloads.projectbismark.net/quirm/ar71xx/openwrt-bismark-quirm-ar71xx-wndr3800-squashfs-sysupgrade.bin)
2. Navigate to your BISmark router's web page (i.e. http://192.168.142.1),
   click on "Configure your Router", and log into the configuration
   application.
3. Click on the "System" tab and then click on "Flash Firmware".
4. Click on the "Choose File" or "Browse" button and select the file you
   downloaded in step 1.
5. If you want to retain your wireless/network configuration settings, ensure
   that the "Keep configuration files" box is checked. If you prefer a clean
   install, clear this checkbox.
	* **Warning:** clearing this checkbox will delete all the saved settings on
	  your router.
	* **Note:** Significant changes to network configuration may not be
	  properly retained if the "Keep configuration files" box is checked. If
	  you have reconfigured your network more significanlty than changing the
	  wireless network name and password, we recommend you make notes of your
	  custom router configurations before proceeding, and then uncheck the
	  "Keep configuration files" checkbox to perform a clean install. You will
	  need to reconfigure your router once the upgrade is complete.
6. Click on the "Upload Image" button. This will begin the upgrade process. Do
   not interrupt the upgrade process.
7. Wait least 10 minutes for the upgrade process to finish. The router LEDs
   will begin flashing after a few minutes. This means that the router has
   uploaded the image and is rebooting. Rebooting will take another few
   minutes.
8. Once the power LED is steady green, the upgrade is complete.
9. If the wireless radios do not power on (blue and green 5 GHz and 2.4 GHz
   LEDs are not lit on the front panel) on startup, press the wireless button
   on the router. If this does not help, reboot the router and the radios will
   power up.

The router upgrade process is generally reliable. However, if the router
upgrade fails for some reason and you can no longer access the router, you will
need to perform a [[low-level install|BISmark firmware installation]].