<!-- TRANSLATE-README-LANGUAGES-START -->
# Undocumented BBL Linux OS Features

⚠ Disclaimer: These features are not officially supported by the X1Plus. Improper use may brick or otherwise damage your printer. Proceed with caution. ⚠

## Toolhead camera access

It's worth noting that this camera was previously inaccessible to end-users, which is what makes it particularly exciting now.

⚠ However, it's important to be aware that executing this script will stop the GUI on the LCD screen, and you may have to reboot your printer to return to the normal screen. Proceed with caution. ⚠

Executing the script located at `/usr/bin/camera_debug.sh` enables real-time viewing of images from webcams. Option 10, in particular, streams video from the second webcam positioned near the Lidar sensor to the LCD screen. The image will be displayed in a small rectangle and may appear very dark, potentially appearing entirely black on the screen. Activating the Nozzle LED beforehand from the Gcode Terminal on the printer's LCD GUI could be helpful in such situations.

Currently, this feature may not seem very useful. However, it holds potential for creating interesting timelapses or videos in the future.

<img src="images/edba89d9-1e97-4b5e-84c3-eb8ee23e88bf.jpg" width=60%>

## Screen service restart

If your screen service needs a restart, you may use this command from the SSH console: `/etc/init.d/S99screen_service restart`. This is especially useful after running VNC server or camera debug scripts, as they may stop the screen service.

It is still recommended to reboot your printer after running those scripts to ensure that all scripts are launched in the order they are intended.
<!-- TRANSLATE-README-LANGUAGES-END -->