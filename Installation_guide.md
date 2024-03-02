# X1Plus Install Guide for X1 and X1 Carbon printers
## Why install X1Plus?

An excellent question! What indeed are the benefits, risks, and potential drawbacks of installing X1Plus on your printer?

Simply put, X1Plus is similar to jailbreaking your smartphone. It allows end users to modify the firmware to "sideload" new features and functionality that the original manufacturer has not implemented. You will have enhanced access and control over what your printer does and enhanced visibility into its internal operations.

Currently X1Plus offers new bed leveling and tramming functionality, visualization of the mechanical resonance of your printer from input shaping tuning, and statistical data on filament consumption. These are quality of life enhancements that give you better control over tuning the performance of your printer.

Eventually we are planning to add additional features such as wired ethernet support, views from the toolhead camera, and much more. With an open firmware, printer features can be more directly driven by the needs and desires of the community, and you yourself can also write the features you wish to see.

### Risks

The risks of jailbreaking your printer are similar to jailbreaking your smartphone. It is fundamentally possible to "brick" your printer, where it ends up in an unrecoverable state and can only be recovered by replacing the AP board. AP boards do not appear to be available for direct purchase from Bambu Lab.  No printers in testing have ended up in an unrecoverable or "bricked" state, but the risk still exists.

Jailbroken printers may also not be eligible for support from the manufacturer or retailer. If you encounter a problem with your printer and need support, the manufacturer or retailer may decline to provide it if they discover that you are running X1Plus.

### How X1Plus works

X1Plus modifies the manufacturer firmware through an overlay process. X1Plus firmware is installed on a Micro SD card, which the printer then boots from instead of booting from its internal flash memory. The only permanent modification made to your printer is a bootloader stub which checks for the presence of X1Plus on an installed SD card. If you remove the SD card, the printer will boot into the OEM firmware.

### Potential drawbacks

As new versions of the official firmware are released, it may take some time for developers to modify X1Plus to support the new official firmware. New features that are released by the manufacturer could take some time to get transferred to X1Plus.

As the X1Plus firmware is installed on a Micro SD card, you should not remove this card while the printer is switched on. You can still use the card for file storage, but these files either need to managed via the printer/FTP, or externally while the printer is switched off.
If you normally use your printer by removing the Micro SD card to transfer files, you will need to change your workflow while using X1Plus.

Hopefully this helps you decide if you want to install X1Plus, or not. If this still sounds good to you, then proceed to the prerequisites below!

## Prerequisites

* An X1 or X1C printer with firmware 1.7.0.0 or older. Our installer does not currently work with firmware 1.7.1.0 or newer.
* You can use Bambu Handy to downgrade to 1.7.0 if needed, using the instructions here:  
  <https://www.youtube.com/watch?v=YZYEJTTTgzg>
* Micro SD Card (FAT32 formatted). 16GB or larger is recommended.
* X1Plus Installer (Windows, Mac, Linux)

There are two ways to install X1Plus on your X1 or X1C printer. The first method is for printers which do not already have X1Plus installed, use the "New Install Steps" below. The second method is for printers which already have X1Plus installed, which use the "Upgrade Steps" below.

## New Install Steps

The following steps are for installing X1Plus on a printer that does not already have X1Plus installed.

#### Find your LAN access code.

* On your printer this can be found in the section of the printer UI that has the following icon:

  ![image (5).png](.attachments.90533/image%20%285%29.png)


#### Run the host side installer on your PC

* Discover Printer and enter your LAN access code.

  ![image (18).png](.attachments.90533/image%20%2818%29.png)

* Check the "I know installing custom firmware is risky" checkbox.
* Click the Install button. The firmware install process will start up and you will need to continue the process from your printer's control panel.

  ![image (2).png](.attachments.90533/image%20%282%29.png)


#### Run Printer Installer

* After a minute or two the installer should start up on your printer.
* You may see the following screens pop up as the installer starts up, this is completely normal:

![image (7).png](.attachments.90533/image%20%287%29.png)

![image (8).png](.attachments.90533/image%20%288%29.png)

Eventually the following screen should display. Press the green install button at the bottom.

![image (9).png](.attachments.90533/image%20%289%29.png)

The final confirmation screen should now display, asking you to verify if you want to install X1Plus.

![image (10).png](.attachments.90533/image%20%2810%29.png)

If you select "Yes! Install X1Plus!", the installation onto the SD card will begin:

![image (12).png](.attachments.90533/image%20%2812%29.png)

Eventually you will be prompted to download the base firmware:

![image (13).png](.attachments.90533/image%20%2813%29.png)

The firmware will download and then the rest of the installation process will continue. The next steps are quite slow and will take several minutes. Be patient 🙂

![image (14).png](.attachments.90533/image%20%2814%29.png)

![image (15).png](.attachments.90533/image%20%2815%29.png)

Eventually the installer should complete and you can power cycle your printer to boot into the X1Plus firmware.

![image (16).png](.attachments.90533/image%20%2816%29.png)

After power cycling you should see the following bootloader screen. At this point you can decide to Boot the X1Plus firmware from the SD card or you can choose to boot into the built-in OEM OS. "Run installer" is used for Upgrading X1Plus on a printer that already has X1Plus installed, see "Upgrade Steps" below for details on that process.

![image (6).png](.attachments.90533/image%20%286%29.png)

* NOTE: If you select "Boot into built-in OS" there is a risk that you can lose your X1Plus install. This may happen if a forced OS update is pushed to your printer, which could cause X1Plus to stop working.
* Always retain at least one SD card with a working X1Plus version on it. Installs of new versions should be done on a different SD card until you verify that the new version works.

If your installation is successful, the bootloader should eventually load X1Plus. Enjoy your enhanced printer firmware!

![image (17).png](.attachments.90533/image%20%2817%29.png)

## Upgrade Steps

The following steps are for printers ***which already have X1Plus installed***. You will use these steps to install the latest X1Plus firmware onto a newly formatted SD card.

Download x1p file and place it on a newly formatted (FAT32) SD card.

Powercycle your printer, and when the boot menu comes up, select "Run Installer".

## Known issues

If you launch the installer with a slicer running, you will get an error.