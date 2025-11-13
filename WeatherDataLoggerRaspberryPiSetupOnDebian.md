<-- [Back to Weather Data Logger Raspberry Pi Setup](WeatherDataLoggerRaspberryPiSetup)

# Installing the Raspberry Pi operating system using Debian Package Management Tools (includes Debian, Ubuntu etc.)

You will use your Debian-based computer to download an operating system image and write it to the micro SD card.

## Download and Install the Raspberry Pi Imager software

* Visit the [Raspberry Pi software](https://www.raspberrypi.com/software/) website to download the Raspberry Pi Imager application to your PC.
* Once downloaded, use dpkg or apt to install the application.
* Once installed, run the application.

## Install the Operating System on the micro SD card

Before completing the following steps, insert the micro SD card into the appropriate adapter for you PC and insert the adapter into a free slot on the computer. Then do the following inside the running Imager application:

* Select either "Raspberry Pi Zero" or "Raspberry Pi Zero 2" for the Raspberry Pi Device, depending on which version of the board you purchased. The version is printed on the underside of the board if you don't know which one you have.
* Under "Operating System", select "Raspberry Pi OS (other) and then select "Raspberry Pi OS Lite (32-bit)".
* Click on "SDHC card" and the select the inserted SD card for "Storage"
* Click "NEXT"
* Select "Edit Settings" when asked. Note that while entering settings, you can use the TAB key to move through the options.
  * On the "General" tab: 
    * Click the "Set hostname" checkbox and then enter a name. The name can't contain any punctuation or spaces, other than a hyphen '-'. Make the name something you'll remember, like "weather-station".
    * Click the "Set username and password" checkbox and then enter a username and password. We suggest using a strong password for security and storing the selected values in a secure location in case you forget them and have to repeat the above steps.
    * Click the "Configure wireless LAN" checkbox and then enter the SSID and Password for your wifi access point. You will also need to enter a country code.
    * If you don't want to use the UK English keyboard layout, be sure to click the "Set locale settings" checkbox and then enter the appropriate information.
  * On the "Services" tab
    * Click the "Enable SSH" box, and choose "Use password authentication"
* Save your changes
* Click "YES" to apply the OS customisation changes.
* Click "YES" to continue and allow the operating system to be installed on the card.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi. Connect your keyboard, monitor and power supply to the Raspberry Pi and watch it boot. At the login prompt, enter the username and password that you previously configured. You should now see a command prompt, ready to run commands you type into the Pi. Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.

<-- [Back to Weather Data Logger Raspberry Pi Setup](WeatherDataLoggerRaspberryPiSetup)