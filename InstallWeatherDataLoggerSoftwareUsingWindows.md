<-- [Back to Weather Data Logger Project](https://github.com/ClearCreekSci/CcsWeatherDataLogger)


# Installing the CCS Weather Data Logger onto the Raspberry Pi using a Windows Installation Computer

Windows doesn't come with a built-in SSH client, so one needs to be installed. We suggest either downloading and installing [Putty](https://www.putty.org/) or activating the Windows Subsytem for Linux (WSL) to use the native SSH client contained therein.

### Installing PuTTY

* Download the [PuTTY installation software](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* Run the installer. Make a note of the directory in which PuTTY is installed. The default is `C:\Program Files\Putty`
* Once PuTTY is installed, you can use it to connect to the Raspberry Pi. In the dialog box that appears, type the IP address in the box named "Host Name (or IP address)". Click the "Open" button. When asked to login, use the credentials that you previously configured when setting up the Raspberry Pi. The terminal you log into will allow you to run commands on the Raspberry Pi. Type `exit` to close the connection and the terminal window.

### Installing WSL

* [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
* In a command prompt, run the command: `wsl`
* To connect to the Raspberry Pi, run the following in the WSL command window:

`ssh <user name>@<ip address>`

where `<user name>` is the user name you previously chose when setting up the Raspberry Pi, and `<ip address>` is the ip address you recorded when setting up the Raspberry Pi. For example, if you chose "user" as your username and your ip address was 192.168.1.23, you would type the following:

`ssh user@192.168.1.23`

You will be prompted to enter the password you selected for the Raspberry Pi. Once you successfully log in, the commands you type will run on the Raspberry Pi. Type `exit` to return to the WSL prompt on your computer.


## Installing the CCS Weather Data Logger Software on the Raspberry Pi

Once you have successfully installed an SSH client, do the following on the installation computer:

### Downloading the Weather Data Logger Code

* Download and extract the Clear Creek Scientific Weather Data Logger software.
  * Navigate to the [Weather Data Logger project page](https://github.com/ClearCreekSci/CcsWeatherDataLogger)
  * Click on the "<> Code" button and select "Download ZIP" from the bottom of the menu.
  * Extract the files from the ZIP archive using your favorite decompression software.

### Copying Files to the Raspberry Pi Zero

Use some version of scp (secure copy) to copy files from the installation computer to the Raspberry Pi.

#### Copying Files Using PuTTY

* On the installation computer, open a command prompt and navigate to the folder where you downloaded the weather station software. Change to the "software" folder. Use pscp.exe to copy the following files to the your Raspberry Pi user's home directory. You will need to know the directory where PuTTY is installed. This example assumes the default installation directory. In the example commands shown, replace `<username for PI>` with the username you previously chose for the Raspberry Pi. Replace `<IP address for PI>` with the IP address you recorded when setting up the Raspberry Pi. For example, if you chose "user" as your username and your IP address was 192.168.1.23, the first command below would be: `"C:\Program Files\PuTTY\pscp.exe" install_CcsWeatherDataLogger.sh user@192.168.1.23:/home/<username for Pi>`

After running each command, you will be asked for the password for the Raspberry Pi. 
  * `"C:\Program Files\PuTTY\pscp.exe" install_CcsWeatherDataLogger.sh <username for Pi>@<IP address for Pi>:/home/<username for Pi>`
  * `"C:\Program Files\PuTTY\pscp.exe" DataLogger_Install_Bundle_v1.zip <username for Pi>@<IP address for Pi>:/home/<username for Pi>`
  * `"C:\Program Files\PuTTY\pscp.exe" install_CcsWeatherDataServer.sh <username for Pi>@<IP address for Pi>:/home/<username for Pi>`
  * `"C:\Program Files\PuTTY\pscp.exe" DataServer_Install_Bundle_v1.zip <username for Pi>@<IP address for Pi>:/home/<username for Pi>`


##### Copying Files Using WSL

* On the installation computer, open a command prompt and navigate to the folder where you downloaded the weather station software. Change to the "software" folder. Run the command: `wsl`. Use the scp command to copy the following files to your Raspberry Pi user's home directory. In the example commands shown, replace `<username for Pi>` with the username you previously chose for the Raspberry Pi. Replace `<IP address for Pi>` with the IP address you recorded when setting up the Raspberry Pi. After running each command, you will be asked for the password for the Raspberry Pi.
  * `scp install_CcsWeatherDataLogger.sh <username for Pi>@<IP address for PI>:/home/<username for Pi>`
  * `scp DataLogger_Install_Bundle_v1.zip <username for Pi>@<IP address for PI:/home/<username for Pi>`
  * `scp install_CcsWeatherDataServer.sh <username for Pi>@<IP address for PI>:/home/<username for Pi>`
  * `scp DataServer_Install_Bundle_v1.zip <username for Pi>@<IP address for PI:/home/<username for Pi>`


## Running the Installation Script

The last step is to run the installation script on the Raspberry Pi which will copy necessary files and configure the Raspberry Pi to run the data collection software and web server. Depending on your setup, do one of the following:

### Using a Keyboard and Monitor Connected to the Raspberry Pi

If you have a keyboard and monitor connected to the Raspberry Pi, navigate to your user's home directory and run the following, one after the other:

* ```sudo install_CcsWeatherDataLogger.sh DataLogger_Install_Bundle_v1.zip```
* ```sudo install_CcsWeatherDataLogger.sh DataServer_Install_Bundle_v1.zip```

After each script runs, you should see a message indicating successful installation.


#### Using SSH with PuTTY

Start PuTTY by clicking on the PuTTY icon. In the dialog box that appears, type the IP address of the Raspberry Pi in the box named "Host Name (or IP address)". Click the "Open" button. When asked to login, use the credentials that you previously configured for the Raspberry Pi. In the terminal window that appears, type the following:

* ```sudo install_CcsWeatherDataLogger.sh DataLogger_Install_Bundle_v1.zip```
* ```sudo install_CcsWeatherDataServer.sh DataServer_Install_Bundle_v1.zip```

After the each script runs, you should see a message indicating successful installation.


#### Using SSH with WSL

* On the installation computer, start WSL by running the command:
  * `wsl`.
* Once WSL has started, use SSH to connect to the Raspberry PI (you'll be asked for the password):
  * `ssh <username for Pi>@<IP address for PI>`
* Once connected to the Raspberry Pi, run the install script as root, passing the install bundle as a parameter:
  * ```sudo install_CcsWeatherDataLogger.sh DataLogger_Install_Bundle_v1.zip```
  * ```sudo install_CcsWeatherDataServer.sh DataServer_Install_Bundle_v1.zip```

After each script runs, you should see a message indicating successful installation.
 

## Rebooting the Raspberry Pi

Either from the keyboard connected to the Raspberry Pi, or over SSH from the installation computer, run the following command on the Raspberry Pi:

`sudo reboot`

<-- [Back to Weather Data Logger Project](https://github.com/ClearCreekSci/CcsWeatherDataLogger)
