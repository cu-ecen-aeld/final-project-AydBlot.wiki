# Overview
We have created a Linux image that contains a VPN server to be used from within someone's home. This image can be loaded onto a Raspberry Pi 3b+. There is an attached LCD that displays the current time, the static IP address of the device, and the status of the network (connected device IP). A kernel module was created that interfaces with the LCD and allows us to issue write, clear, and move cursor commands.


![Project Block Diagram](https://github.com/cu-ecen-5013/final-project-AydBlot/blob/master/ECEN5013_diagram_finalProject.png)


# Target Build System
We used buildroot to generate the image as it already had the capabilities to do so. 

# Hardware Platform
We intend to use the Raspberry Pi 3b+.
The Raspberry Pi already has a built in module for I2C, this can be [enabled in buildroot](https://openest.io/en/2020/01/18/activate-raspberry-pi-4-i2c-bus/).

[Link on using I2C on Pi](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all)

[Link on using Buildroot with Pi](https://cellux.github.io/articles/diy-linux-with-buildroot-part-1/)

[Link on setting up a VPN server with a Pi](https://pimylifeup.com/raspberry-pi-vpn-server/)

We intend to purchase our own hardware for this project.

# Open Source Projects
We used an open source [user space LCD driver .c file](https://github.com/eeenjoy/I2C_LCD2004/blob/master/For_Raspberry_Pi/C/i2c_lcd2004_test.c) as a reference and starting point, this code allowed us to better as understand how to use the I2C module to communicate with the LCD. 

# Previously used Content
We used the aesdchar driver as a reference on how to use the ioctl and llseek function to issue commands to the LCD.

# New Content
* We have not created a Buildroot image for a Raspberry Pi before. 
* We have not created a module that interacts with hardware before. 
* We have not configured a VPN server to be running on a Linux image. 

# Shared Material
N/A

# Source Code Organization 
Ayden's repo hosts the Buildroot Repository, Project Wiki, and individual issues [here](https://github.com/cu-ecen-5013/final-project-AydBlot)

Nick's repo hosts the Application and Module code and individual issues [here](https://github.com/cu-ecen-5013/final-project-ssssNick)

Martin's repo hosts individual issues [here](https://github.com/cu-ecen-5013/final-project-male2376)

# Group Overview
Ayden: Creating VPN server and Buildroot responsibilities.

Martin: I2C module and user space interaction with LCD.

Nick: LCD kernel module including ioctl, llseek, and write functionality.

# Team Project Members
Ayden Blotnick

Martin Lennartz

Nick Brubaker

# Schedule Page
Link: https://github.com/cu-ecen-5013/final-project-AydBlot/wiki/Project-Schedule

# Future Work
Future work possible can be configuring a static IP address on your network for the Pi, and configuring port forwarding on your router on port 1194 to the static IP address of the VPN server so that one can access the VPN server outside their local network.

# VPN setup steps:

1. Boot SD card image and login

2. Check the ip address of the device with the command "ip addr" (if none is there run the command "ifup wlan0"). Can test by pinging google or something.

3. Edit the file "/etc/network/vpn_ip_address.txt" to include the IP address that you just saw.

4. Run the script "/usr/startupscripts/vpn_setup.sh" (this may take a while ~5-15min).

5. To test on linux, install openvpn with "sudo apt-get install openvpn". To test on windows install the windows openvpn client GUI.

6. Export the files inside "/etc/openvpn/client/* to your local PC, wherever you want to run the client. (If you are on linux, rename client01.ovpn to client.conf and place inside /etc/openvpn/ alongside other imported files: ca.crt, client01.crt, client01.key)

7. On linux: run the command "sudo systemctl start openvpn" then "sudo service openvpn@client start" you can confirm the connection is valid by pinging 10.5.0.1 (the vpn server ip tunnel) or pinging google. On windows, make sure all the files exported earlier are in the same directory and drag and drop the .ovpn file into the openvpn gui.

Included buildroot modules and binaries:
Ntpd, iptables, wpa_supplicant and respective configuration files, wifi modules, tun modules, easyrsa binary, i2c modules for lcd, openvpn and respective configuration files. 

# Student Video Demos
Nick: https://github.com/cu-ecen-5013/final-project-AydBlot/wiki/Nick's-Final-Project-Video

Martin: https://github.com/cu-ecen-5013/final-project-AydBlot/wiki/Martin's-Final-Project-Video

Ayden: https://github.com/cu-ecen-5013/final-project-AydBlot/wiki/Ayden-Blotnick-Final-Project-Video