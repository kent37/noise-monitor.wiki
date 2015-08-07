# Initial setup

## Installation
Please follow the instructions at https://www.raspberrypi.org/help/noobs-setup/ to install the Raspbian OS.
- Download NOOBS and copy it to your SD card
- connect your RPi to the monitor, keyboard and Ethernet and install the Raspbian OS.
- Boot to the GUI

## Configuration
Run [raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) using the command `sudo raspi-config`
- change locale (e.g. US-UTF8), timezone (US-East), and keyboard layout
- SSH is enabled by default
https://www.raspberrypi.org/documentation/configuration/raspi-config.md

## SSH
You may want to set up [Password-less SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md). This makes it much more convenient to connect via SSH.

## WiFi
- Select your WiFi network from the menu at the top-right of the screen and configure it with the correct password.
- WiFi Power management is off per `iwconfig` but it seems to lie! To keep the WiFi adapter from timing out
  - edit `/etc/network/interfaces` 
  - add the line `wireless-power off` *after* the `wpa_supplicant.conf` line

Tip: If the WiFi adapter does time out, you can restore it by unplugging and plugging the WiFi USB adapter.