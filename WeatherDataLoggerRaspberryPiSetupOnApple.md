<-- [Back to Weather Data Logger Raspberry Pi Setup](WeatherDataLoggerRaspberryPiSetup)

# Installing the Raspberry Pi operating system using an Apple computer

You will use your Apple computer to download an operating system image and write it to the micro SD card

## Download and Install the Raspberry Pi Imager software

* Visit the [Raspberry Pi software](https://www.raspberrypi.com/software/) website to download the Raspberry Pi Imager application to your Apple computer.
* Once downloaded, run the installer.
* Once installed, run the application.

## Install the Operating System on the micro SD card

Before completing the following steps, insert the micro SD card into the USB adapter and insert the USB adapter into a free USB slot on the computer. Then do the following inside the running Imager application:

* Select either "Raspberry Pi Zero" or "Raspberry Pi Zero 2" for the Raspberry Pi Device, depending on which version of the board you purchased. The version is printed on the underside of the device if you don't know which one you have.
* Select "Raspberry Pi OS Lite (32-bit)" for the Operating System (you may have to look under the "Raspberry Pi OS (other)" option
* Select the inserted SD card for Storage
* Click "NEXT"
* Select "Edit Settings" when asked
  * On the "General" tab (default), 
    * Set the hostname for the Raspberry Pi. The name can't contain any punctuation or spaces, other than a hyphen '-'. The hostname you set here will be the name that shows up when searching for the Raspberry Pi with a Bluetooth scan. Make the name something you'll remember, like "weather-station".
    * Choose a user name and password. We suggest using a strong password for security and storing the user name and password in a secure location in case you forget them and have to repeat the above steps.
    * Configure the wireless LAN to match your local wifi settings, including the country code. Although the imager program offers to configure the LAN settings from the values on your Apple computer, that option doesn't always work, so it is best to configure them manually.
    * If desired, set the other values
  * On the "Services" tab
    * Check the "Enable SSH" box
* Save your changes
* Click "YES" to apply the OS customisation changes.
* Click "YES" to continue and allow the operating system to be installed on the card.

Once the operating system is written to the micro SD card, remove it from the PC and insert it into the Raspberry Pi. Congratulations! Your Raspberry Pi is now ready to install the Clear Creek Scientific software of your choice.

<-- [Back to Weather Data Logger Raspberry Pi Setup](WeatherDataLoggerRaspberryPiSetup)

