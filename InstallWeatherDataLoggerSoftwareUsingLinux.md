<-- [Back to Weather Data Logger Project](https://github.com/ClearCreekSci/CcsWeatherDataLogger)


# Installing the CCS Data Logger Software with an Installation Computer That Runs Linux

Most Linux distributions come with an ssh client already installed. Run the following command to connect to the
Raspberry Pi:

`ssh <user name>@<ip address>`

where `<user name>` is the user name you previously chose when setting up the Raspberry Pi, and `<ip address>` is the ip address you recorded when setting up the Raspberry Pi. For example, if you chose "user" as your username and your ip address was 192.168.1.23, you would type the following:

`ssh user@192.168.1.23`

You will be prompted to enter the password you selected for the Raspberry Pi. Once you successfully log in, the commands you type will run on the Raspberry Pi. Type `exit` to return to the command prompt on your computer.

If ssh is not installed, consult the documentation for your distribution for instructions on setting up ssh.


## Installing the CCS Weather Data Logger Software on the Raspberry Pi

Once you have SSH running, do the following on the installation computer:

### Downloading the Weather Data Logger Code

* Download and extract the Clear Creek Scientific Weather Data Logger software.
  * Navigate to the [Weather Data Logger project page](https://github.com/ClearCreekSci/CcsWeatherDataLogger)
  * Click on the "<> Code" button and select "Download ZIP" from the bottom of the menu.
  * Extract the files from the ZIP archive using your favorite decompression software.


### Copying Files to the Raspberry Pi Zero

Use some version of scp (secure copy) to move files from the installation computer to the Raspberry Pi.

* On the installation computer, open a command prompt and navigate to the directory where you downloaded the weather station software. Change to the "software" directory. Use the scp command to copy the following files to your Raspberry Pi user's home directory. In the example commands shown, replace `<username for PI>` with the username you previously chose for the Raspberry Pi. Replace `<IP address for PI>` with the IP address you recorded when setting up the Raspberry Pi. For example, if you chose "user" as your username and your IP address was 192.168.1.23, the first command below would be: `scp install_CcsWeatherDataLogger.sh user@192.168.1.23:/home/user`

After running each command, you will be asked for the password for the Raspberry Pi. Run these commands on the installation computer:
  * `scp install_CcsWeatherDataLogger.sh <username for PI>@<IP address for PI>:/home/<username for Pi>`
  * `scp DataLogger_Install_Bundle_v1.zip <username for PI>@<IP address for PI>:/home/<username for Pi>`
  * `scp install_CcsWeatherDataServer.sh <username for PI>@<IP address for PI>:/home/<username for Pi>`
  * `scp DataServer_Install_Bundle_v1.zip <username for PI>@<IP address for PI>:/home/<username for Pi>`


## Running the Installation Script

The last step is to run the installation script on the Raspberry Pi which will copy necessary files and configure the Raspberry Pi to run the data collection software and web server. You can either use a keyboard and monitor connected to the Raspberry Pi or run SSH on the installation computer to connect to the Raspberry Pi.

### Using a Keyboard and Monitor Connected to the Raspberry Pi

If you have a keyboard and monitor connected to the Raspberry Pi, navigate to your user's home directory and run the following, one after the other:

* `sudo install_CcsWeatherDataLogger.sh DataLogger_Install_Bundle_v1.zip`
* `sudo install_CcsWeatherDataLogger.sh DataServer_Install_Bundle_v1.zip`

After each script runs, you should see a message indicating successful installation.

### Using SSH

* On the installation computer, use SSH to connect to the Raspberry PI (you'll be asked for the password):
  * `ssh <username for PI>@<IP address for PI>`
* Once connected to the Raspberry Pi, run the install script as root, passing the install bundle as a parameter:
  * `sudo install_CcsWeatherDataLogger.sh v1.0.0_DataLogger_Install_Bundle.zip`
  * `sudo install_CcsWeatherDataServer.sh v1.0.0_DataServer_Install_Bundle.zip`

After each script runs, you should see a message indicating successful installation.


## Rebooting the Raspberry Pi

Either from the keyboard connected to the Raspberry Pi, or over SSH from the installation computer, run the following command on the Raspberry Pi:

`sudo reboot`

<-- [Back to Weather Data Logger Project](https://github.com/ClearCreekSci/CcsWeatherDataLogger)
