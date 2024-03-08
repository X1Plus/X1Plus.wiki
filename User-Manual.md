X1Plus User Manual

Your new community enhanced experience for X1 and X1C printers

# Important Information
## Upgrading X1Plus
Following initial install of X1Plus, if you wish to continue to use custom firmware, never use the OEM firmware or Bambu Handy to upgrade or downgrade your firmware.
If you ever use the OEM firmware or Bambu Handy to perform future upgrades or downgrades on your printer then it may be possible for the manufacturer to stop installation of custom firmware. Only perform upgrades in the ways recommended below:
### .x1p upgrade method
X1Plus upgrade files are provided in .x1p format (eg. *1.0.x1p* ) and can simply be copied to the root of your micro SD card (ideally via FTP/SFTP) and then on reboot, select "Startup Options", then "Start X1Plus installer", and select the appropriate file version from the drop-down menu.

### Desktop installer
Similar to the initial install of X1Plus, it will soon be possible to use a desktop installer to update to the latest version.

## SD Card Handling
X1Plus runs directly off your micro SD card. When booted into X1Plus, never remove your micro SD card. The SD “Format” button in the UI has been removed from X1Plus so you do not inadvertently wipe your running X1Plus install!

If your normal printing workflow involves removing the micro SD card to transfer files to your printer, we'd recommend using FTP/SFTP instead, or only transferring files while your printer is powered off.

### Consider keeping several SD card installs of X1Plus around
As anyone used to using Raspberry Pis knows, micro SD cards are not always particularly reliable and can sometimes fail with no little notice, or in weird ways. You can mitigate against these issues by using high endurance or industrial cards, but it may be prudent to have more than one card with X1Plus installed on it.


# OEM Features and User Guide
Due to minor changes to OEM features, our documentation here may overlap or vary slightly from Bambu's OEM documentation, but for reference that's available [here](https://wiki.bambulab.com/en/x1/manual).
We would recommend still reading the guides and documentation from Bambu Lab even if you plan to run CFW full time.

# X1Plus Features
## Settings - General


### Firmware Version
### Bed Leveling
The Bed Leveling feature can be used to calibrate your bed mesh data and allow you to see your mesh data history. Using this data can help determine if your bed needs tramming or not as well as seeing how warped your bed is. 
### Bed Tramming
The Bed Tramming feature has been developed to assist with tramming your bed if you’ve had to remove and replace it in the event of a fault. This may be needed after the replacement of a heatbed sensor, or a complete bed. Following the instructions on the Bambu Lab wiki and the on screen instructions will help you tram your bed correctly. 
### Vibration Compensation
The Vibration Compensation (also known as input shaper) is used to identify resonant frequencies in the printer’s motion system and apply a shaped output of the printers movements in order to reduce ‘ghosting’ on prints. Calibration is done automatically and the data is exported and viewed as a graph. Major shifts in resonant frequencies without relocation can indicate that your printer requires maintenance. The compensation routine within the custom firmware uses a slightly altered frequency range vs stock firmware because this altered range appears to result in a greater calibration success rate.
### Printer Statistics
The Printer Statistics Page displays additional statistics about the printer and the AMS, such as AMS print time and filament length, the print time and length of each AMS slot, filament swap counters, and the total length and time of each filament category. This data can be helpful when determining when to replace the consumables within your AMS.
## Tool -> General Menu
	Network: Bambu Cloud
	Printer has full access to the internet + bambu cloud. No outbound connections are blocked.
	Network: LAN
	Printer connections are restricted to LAN by software-based permission checks performed internally within the firmware.
	Network: LAN + shield
	An enhancement to LAN mode that uses linux iptables to block outbound connections from the printer. Outbound UDP (for example, DNS, NTP and SSDP) and outbound ICMP are not blocked. The purpose behind this enhancement is to block outbound connections at the OS level, so even software bugs or malware would not be able to establish outbound connections.
	Enable SSH Server
	This is used to toggle the SSH server as well as rotate the SSH password. The 	user for SSH is ‘root’. The SSH server is disabled by default. 
	Screen Lock
	Screen lock locks the screen when the printer enters sleep mode. 








	If you forget your screen lock passcode, you can reset it using the ‘Reset X1Plus settings’ in the bootloader menu.

### On-Screen Console
Built-in terminal providing root shell access to the printer via on-screen keyboard.



## Tools -> Hardware









	Short Press, Long Press
	Extended functionality for the “Screen Sleep/Wake” and “Pause” physical buttons on the top of the printer. You can define actions for short press (less than 2 seconds) and long press (more than 2 seconds). After making changes to the settings, press the cycle icon in the upper right for the changes to take effect.
	Backlight
	Adjusts Backlight brightness 
	Toolhead LED
	Toggles the tool head LED 
	








	The On printer command line can be used to send commands to the printer without the use of SSH, the user is ‘root’ similarly to SSH.

Bootloader Menu


Start X1Plus from SD card
	Loads the X1Plus you have installed on the currently inserted SD card
Start X1Plus installer
	The preferred method for upgrading your X1Plus installations. Place the latest .x1p file in the root of the SD card and use this option.

Reset X1Plus Settings
	Resets X1Plus-specific configuration settings to default. For example resets the screen lock PIN.

Emergency Recovery Console
	Starts up a number of features (ssh, serial console, etc) intended to allow troubleshooting and repair of a broken X1Plus bootloader. EXTREMELY DANGEROUS! It is very easy to permanently brick your printer using the recovery console.

Start built-in firmware with updater disabled
	If you absolutely need to boot into the OEM firmware, this option will try to disable the OEM update function to prevent inadvertently erasing the bootloader and losing your ability to run or install X1Plus. Still, tread with extreme caution when running the OEM firmware, operating in LAN mode and avoiding use of Bambu Handy is still highly recommended.

Start built-in firmware unmodified
	Extremely dangerous if you intend to retain your ability to run or install X1Plus. Not recommended.





Personalization

You may personalize various images in the UI by placing files on the SD card:

Home screen image:
/x1plus/printers/(serialnumber)/images/home.png

Image displayed on the right side of the printing progress screen:
/x1plus/printers/(serialnumber)/images/printing.png


Performance Enhancements
A virtual memory system has been enabled on the printer, enhancing overall performance and reducing the occurrence of random pauses during printing caused by low memory scenarios.
The wifi performance of the AP6212 module has been significantly improved. Both signal strength and overall throughput should see increases. The easiest way to see the difference is to ping the printer running X1Plus firmware versus the printer running stock firmware. If your wireless AP reports link speed and signal strength you may also see a difference with X1Plus versus stock firmare.
Advanced Users
X1Plus now supports NTP servers assigned via dhcp. From ssh, run “ntpq -p” utility to view the printer’s NTP synchronization status with its assigned peers.

You can backup the contents of your emmc to SD card by placing an empty file with the name “dump-emmc” (minus quotes) in the directory x1plus/printers/(serialnumber)/ on the SD card. Upon bootup, the emmc will be backed up to a file named emmc.bin in the same directory. Approximately 3.7gb of free space on the SD card will be required and the process will take 5-10 minutes. The idea with an emmc backup is that tools may be developed in the future to allow even severely bricked printers to be recovered using an emmc backup image.

You can control your printer via VNC. ssh login to the printer and run the script /usr/bin/start_bbl_screen_vnc.sh and you can connect to the printer with a VNC client on the default port 5900. Screen responsiveness will be relatively slow due to the slow wifi speed.