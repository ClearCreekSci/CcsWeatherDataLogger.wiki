<-- [Back to Weather Data Logger Project](https://github.com/ClearCreekSci/CcsWeatherDataLogger)

# Introduction
[When configured properly](https://github.com/ClearCreekSci/CcsWeatherDataLogger/tree/main/software), the Clear Creek Scientific (CCS) Data Logger presents a web page that allows browsing and downloading the collected data. This short manual provides instruction on how to connect to the data logger and use its web interface.

# Connecting to the Data Logger

Like most web servers, the CCS Data Logger is accesible through a TCP/IP connection. When configuring the data logger, you should have recorded the IP address assigned to the data logger by your WiFi access point. Using this address along with TCP port 5000, you can connect to the data logger web server using the web browser on any device connected to your local Wifi access point.

Because DHCP leases change over time, you may want to assign a static IP address to the data logger. Before doing so, you should setup the DHCP server on your wifi access point to exclude a range of addresses from DHCP leasing (I usually exclude the first fifty address in the subnet). You can then choose one of those excluded addresses to be the static IP address of the CCS Data Logger. Describing how to setup the access point is outside the scope of this document. 

After configuring the DHCP server on your wifi access point, you can setup a static IP address on the CCS Data Logger by following these steps:
* Log into the data logger using either a physically connected keyboard and monitor or by using SSH from a separate computer (this step is described in the instructions for setting up the Raspberry Pi).
* Run nmtui on the Raspberry Pi. Note that the arrow keys, the tab key, and the enter key are used to navigate the menus in nmtui.
* Select "Edit a connection"
* Choose your wifi SSID (if you don't see any available SSIDs, you need to go back and connect the data logger to your local wifi network).
* Use the down arrow key to highlight the "IPv4 CONFIGURATION" menu item. Press enter and change the type from "Automatic" to "Manual">
* Use the right arrow key to highlight the "Show" option next to "IPv4 CONFIGURATION"
* Highlight the "Add" option next to "Addresses" and enter the desired static IP address (the value will depend on the subnet supported by your wifi access point and the range of DHCP-assigned addresses you previously configured).
* Use the down arry key to select "Gateway" and enter the IP address of your wifi access point.
* Select the "OK" option at the bottom
* Select the "Back" option at the bottom of the displayed screen
* Finally, select "OK" to save your changes.

Once you have configured the data logger, you can connect to the web server with a web browser on any device connected to your wifi access point's subnet. To do so, use the http protocol and specify the data logger's IP address and port 5000 as follows:
http://<data logger IP address>:5000

It is important you don't put an "s" on the end of http because the data logger doesn't support encrypted connections. As a concrete example, if your data logger has the address "192.168.1.20", you can open Firefox on a desktop connected to your wifi, and then type the following in the search bar: `http://192.168.1.20:5000` to see your data logger output.

# Data Logger Web Interface
  * image
  * Home
  * History
  * Download
  * Settings
  * About


<-- [Back to Weather Data Logger Project](https://github.com/ClearCreekSci/CcsWeatherDataLogger)