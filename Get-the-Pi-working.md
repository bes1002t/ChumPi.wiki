**UNDER CONSTRUCTION**

# Raspberry Pi
First of all you have to install a distribution of your choice. In our case we choose Raspbian Jessy with the new PIXEL desktop.

1. Download the image from https://www.raspberrypi.org/downloads/raspbian/
2. Put your SD card in your pc and format it with the FAT32 filesystem
3. Install the image on your SD card (with Linux you can use dd: sudo dd bs=4M if=path/to/image/file.img of=/path/to/device)
NOTE: you have to declare the right path to the sd card device and not an partition, so e.g. sdb not sdb1!
4. put the sd card in the raspberry pi
5. Connect a monitor and keyboard to your raspberry pi
6. plug in a micro usb cable to your pi to power up
7. Now the PIXEL environment should start and you can use it like a normal Linux
8. Open the terminal, type "sudo apt-get update" and afterwards "sudo apt-get dist-upgrade"
9. Reboot and the Pi is ready for usage 

# Camera
1. Connect the camera to the camera hardware interface on the pi
2. open the terminal, type "sudo raspi-config" and enable the camera support
3. go to the menu (top left) > preferences > Raspberry Pi configuration > Interfaces Tab > change camera to enabled
4. Reboot your pi to activate your changes
5. Now the camera can be used with several APIs like python and java

# Display
enable SPI and  
