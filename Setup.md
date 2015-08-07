# Initial setup

Please follow the instructions at https://www.raspberrypi.org/help/noobs-setup/ to install the Raspbian OS.
- Download NOOBS and copy it to your SD card
- connect your RPi to the monitor, keyboard and Ethernet and install the Raspbian OS.
- Boot to the GUI

Run [raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) using the command `sudo raspi-config`
- change locale (e.g. US-UTF8), timezone (US-East), and keyboard layout
- SSH is enabled by default
https://www.raspberrypi.org/documentation/configuration/raspi-config.md

You may want to set up [Password-less SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md). This makes it much more convenient to connect via SSH.