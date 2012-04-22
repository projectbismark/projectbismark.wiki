# Do you have klatch?
If you have a BISmark router that we shipped you in Fall or Winter of 2011, then you have the klatch release. To confirm this, please go to your router's portal (192.168.142.1 by default), and click on the "Configure your Router" link. Log in with your credentials. If you see that the kernel version is 2.6.39.4 in the "status" section, then you have klatch.

#Upgrading from klatch to quirm
The latest release of BISmark is quirm. To upgrade from klatch, please follow these insctructions. 
* Fetch the latest image [here](http://mirrors.projectbismark.net/quirm/ar71xx/). Download the "sysupgrade.bin" file for the router model you have, and save it on your computer. 
* Log into your router portal (like you did when you checked whether you had klatch).
* Click on the "System" tab and then click on "Flash Firmware". 
* Choose the file you downloaded. 
* If you want to keep the wireless/network settings, keep the "Keep configuration files" box checked. If you want a clean install, uncheck this. (Warning: unchecking this box will delete all the saved settings on your router). Unless you have made major changes to your network, keeping the box checked works perfectly.
* Click "Upload Image"
* Wait for at least 10 minutes. You will see the router lights flashing after a few minutes. This means that the router has uploaded the image and is rebooting. This will take another few minutes.
* Once the power lights are steady and green, the router is up!
* If the wireless lights don't come up, press the wireless button on the router. Or else, simply reboot.

#Things to be careful about
* Flashing the router takes time. So please do not do it unless you have at least 30 minutes of spare time, in case something bad happens.
* In cases where networking settings have been changed drastically, saving the settings don't work as expected. In such cases, we recommend you do a clean upgrade. 
* If the router upgrade fails for some reason and the router fails to come up, you may have to do a [[ low-level install |WNDR3700 Flashing]]

 