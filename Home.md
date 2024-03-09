# Welcome to X1Plus!

<img src="https://github.com/Bambu-Research-Group/X1Plus/assets/63362209/d536c553-18dc-4e8c-828a-513ca0bfcd12" width=80%>

## What is X1Plus?

X1Plus is an open source custom firmware distribution for the Bambu Lab X1 series of printers, offering enhancements like:
* Custom splash screen graphics
* Visualizers for bed mesh calibration and input shaper calibration
* A screen lock, including an optional passcode
* Custom actions for the hardware buttons
* An on-screen G-code and shell console
* Extensive statistics for printer and filament usage
* SSH access to the underlying Linux system
* Improvements to system performance


## Why Install X1Plus?

An excellent question! What indeed are the benefits, risks, and potential drawbacks of installing X1Plus on your printer?

Simply put, X1Plus for your printer is a similar idea to jailbreaking a smartphone. It allows end users to modify the firmware as they desire, to add or improve features and functionality over what the original manufacturer has implemented.
It provides enhanced access and control over what your printer does, and enhanced visibility into its internal operations.

Currently, X1Plus offers new bed leveling, tramming functionality and visualization of the mechanical resonance of your printer from input shaping tuning, and statistical data on filament consumption. These are quality of life enhancements that give you better control over tuning the performance of your printer.

We are planning to add additional features such as wired ethernet support, views from the toolhead camera, and much more. With an open firmware, printer features can be more directly driven by the needs and desires of the community, and you yourself can also write the features you wish to see.

If you're still unsure, Michael from Teaching Tech has a good overview on the benefits of custom firmware https://www.youtube.com/watch?v=Oio2ibz7rMw

## Risks

The risks of the installation of X1Plus are similar to jailbreaking your smartphone. It is fundamentally possible to "brick" your printer, where it ends up in a difficult to recover state. Almost all failure states are technically possible to recover from, but some are considerably more difficult than others. In the event of your AP board ending up in a state that you are not capable of recovering from, it may not be possible to purchase a replacement AP board from Bambu Lab. The X1Plus team will endeavour to assist with recovery in such a situation, but success cannot be guaranteed.
No printers in testing have ended up in an unrecoverable or "bricked" state, but the risk still exists.

Printers running custom firmware may also not be eligible for support from the manufacturer or retailer. If you encounter a problem with your printer and need support, the manufacturer or retailer may decline to provide it if you are running X1Plus.

## How X1Plus works

X1Plus is based on Bambu Lab's stock firmware and runs on the AP board. Due to the hardware architecture of Bambu Lab printers, none of the work done on X1Plus so far relates to aspects of controlling the motion system, as this is handled by a separate microcontroller on the MC (motion controller) board.
Think of X1Plus more like Octoprint, than Klipper or Marlin. In the future X1Plus may also make modifications to the printer's motion control programming, but at present this is out-of-scope of the project.

X1Plus modifies the manufacturer firmware primarily through an overlay process. To limit potential issues, and ensure as much of a light-touch approach as possible, the X1Plus firmware is installed on a micro SD card.
The printer then boots from this card instead of booting from its internal eMMC flash memory.
The only permanent modification made to your printer during the installation of X1Plus is a bootloader stub which checks for the presence of custom firmare on an installed micro SD card. If you remove this card, the printer will boot into the OEM firmware.


## Potential drawbacks

As new versions of official firmware are released, it may take some time for developers to modify X1Plus to support the new official firmware. New features that are released by the manufacturer could take some time to get transferred to X1Plus, or may not get added to X1Plus at all.

As the X1Plus firmware is installed on the micro SD card, you should not remove this card while the printer is switched on. You can still use the card for file storage, but these files either need to managed via the printer/FTP, or externally while the printer is switched off.
If you normally use your printer by removing the Micro SD card to transfer files, you will need to change your workflow while using X1Plus.

Hopefully this helps you decide if you want to install X1Plus, or not. If this still sounds good to you, then proceed to the prerequisites below!


## Sounds good! Now what?

Ready to get started?  Check out the [installation guide](/Bambu-Research-Group/X1Plus/wiki/Installation-Guide) or [user manual](/Bambu-Research-Group/X1Plus/wiki/User-Manual)
<br /><br /><hr>

**X1Plus is not affiliated with Bambu Lab, and none of the X1Plus team works for or represents Bambu Lab**