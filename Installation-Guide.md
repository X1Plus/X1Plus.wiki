# X1Plus Install Guide

Welcome to X1Plus!  Glad to have you aboard.  This document will guide you through installing the X1Plus custom firmware on your Bambu Lab X1 or X1 Carbon printer.

## Getting started

To start off with, **make sure you have read and understand the [risks associated with installing X1Plus](wiki#risks)**.  On the balance, we think X1Plus is a good thing, but you should make sure you understand that **X1Plus comes with NO WARRANTY, EXPRESS OR IMPLIED**.  You'll also need the following things:

* A Bambu Lab X1 or X1 Carbon printer that's connected to the Internet.  Bambu Lab X1E is not currently supported by X1Plus.
* A MicroSD card, 16GB or larger, FAT32 formatted.  High Endurance or Industrial cards are recommended.
* The latest [X1Plus Installer software](../releases) for your computer (Windows, Mac, and Linux are supported).

## Unlock your printer and get your access codes

Make sure that your printer has the latest version of Bambu Lab's Official Rootable Firmware.  To install it:

* Go to the [Third Party Firmware Plan page on the Bambu Lab web site](https://bambulab.com/third-party-firmware/plan).  Log in, accept the terms, and attach your printer to the Third Party Firmware Plan.
* Open the Bambu Handy app on your phone, and choose "downgrade".  Select the latest Official Rootable Firmware to be installed on your printer (it will have a version number between `01.06.06.55` and `01.06.99.99`).  Wait for it to install on your printer.
* On your printer, follow the Bambu Lab directions to enable root SSH access ... screenshot ...  Write down the SSH password and LAN access code ... Settings (<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/cce838a7-c4f7-4755-ae6c-ae82a952471d" width=18>) -> General.

## Start the X1Plus Installer on your computer

* Before you start the installer, **make sure that you have closed all slicer software, including Bambu Studio and Orca Slicer**.  The installation may fail otherwise.
* Unpack the installer bundle as appropriate for your computer, and launch the installer binary.
* Select your printer, enter your LAN access code, and then enter the root password.

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/b9dffacd-4d43-4d1c-b721-9dafc9ae1974" width=70%>

* If you understand the risks, check the "I know installing custom firmware is risky" checkbox.
* Click the "Install X1Plus" button.  The firmware install process will begin; it will take a few minutes to copy files to your printer, so be patient.
* When the installer is ready, it will instruct you to continue the process from your printer's touchscreen.

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/afa62c35-4b5d-48ee-bbf2-41401b79b1a9" width=70%>

### Run the On-printer Installer

* After a minute or two the installer should start up on your printer.

Eventually the following screen should display. Press the green install button at the bottom.

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/037c7ee5-cab9-4e37-842e-e21788762c81" width=70%>

The final confirmation screen should now display, asking you to verify if you want to install X1Plus.

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/6c280528-9653-42bb-8a5d-d3d8d900f9ca" width=70%>

If you select "Yes! Install X1Plus!", the installation onto the SD card will begin:

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/c573451a-6bb9-4421-83d0-29250b367478" width=70%>

Eventually you will be prompted to download the base firmware:

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/465034bc-6e37-4bfd-b3fd-6938b5ea5753" width=70%>

The firmware will download and then the rest of the installation process will continue.

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/27642971-d1eb-4530-a69d-d046ce8e7da9" width=70%>

The next steps are quite slow and will take several minutes. Be patient 🙂

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/9b228b9b-d5a4-4d3a-8a90-4e3cafa0387a" width=70%>

Eventually the installer should complete and you can power cycle your printer to boot into the X1Plus firmware.

<!-- <img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/355f765b-e1b3-4e8f-88b8-04d584efed87" width=70%> -->

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/078644dd-2917-4733-9dc8-7e3db9955118" width=70%>

After power cycling you should see the following bootloader screen. At this point you can decide to Boot the X1Plus firmware from the SD card or check out the [advanced bootloader menu](/Bambu-Research-Group/X1Plus/wiki/User-Manual#bootloader-menu).

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/58ee8825-be10-4d89-ae4e-d16539552b85" width=70%>

If your installation is successful, the bootloader should eventually load X1Plus. Enjoy your enhanced printer firmware!

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/a9165ae5-4e8b-4ee2-8bcc-b02ee74d3ed9" width=70%>

## Upgrade Steps

See the [User Manual](/Bambu-Research-Group/X1Plus/wiki/User-Manual)

## Known issues / Troubleshooting

* If you launch the installer with a slicer running, you will get an error.

- Incorrect firmware version. The X1Plus installer only supports Firmware R (Third Party Firmware Plan / Rootable) firmware. [Please enroll your printer and install a compatible firmware version](https://bambulab.com/third-party-firmware/plan).<br />
  <img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/0b2d20ca-2bb3-4774-9060-03b0efc2f7ee" width=60%>



* X1Plus is already installed. If you are looking to update X1Plus, please follow [this information](/Bambu-Research-Group/X1Plus/wiki/User-Manual#upgrading-x1plus).<br />
  <img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/e6d6984d-7b21-42fe-a8fe-12269d003fa0" width=60%>

