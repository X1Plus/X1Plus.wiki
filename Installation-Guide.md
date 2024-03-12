# X1Plus Install Guide for X1 and X1 Carbon printers

## Installation Process:
### Prerequisites
* An X1 or X1C printer (X1E is not currently supported) that's connected to the internet.
* An installed Custom Firmware Plan "Rootable" firmware [as provided by Bambu Lab](https://bambulab.com/third-party-firmware/plan)
* Micro SD Card (FAT32 formatted). 16GB or larger is recommended. High Endurance or Industrial cards are recommended.
* The X1Plus Installer (Windows, Mac, Linux)

### Find your LAN access code

* On your printer this can be found in Settings (<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/cce838a7-c4f7-4755-ae6c-ae82a952471d" width=18>) -> General . You will need to temporarily switch to LAN Only mode for this key to be revealed.


### Run the Host-Side X1Plus Installer

* Discover Printer and enter your LAN access code.

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/b9dffacd-4d43-4d1c-b721-9dafc9ae1974" width=70%>


* Check the "I know installing custom firmware is risky" checkbox.
* Click the Install button. The firmware install process will start up:

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/43738861/3c8d4ace-a337-4359-a8e3-94d8718b4a07" width=70%>

* When the installer gets to this point, you will need to continue the process from your printer's touchscreen.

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

