# Overview
We intend to design a Linux image that contains a VPN server to be used from within someone's home. This image will be loaded onto a Raspberry Pi 3b+. There will be an attached LCD that displays the status of the VPN such as the number of clients currently connected, the static IP address of the device, and the status of the network. A kernel module will be created that interfaces with the LCD and allows us to issue write, clear, and move cursor commands. The raspberry Pi's I2C module will be utilized in order to communicate with the LCD inside the LCD module. 


![Project Block Diagram](https://github.com/cu-ecen-5013/final-project-AydBlot/blob/master/ECEN5013_diagram_finalProject.png)


# Target Build System
We intend to use buildroot to generate the image as it already has the capabilities to do so. 

# Hardware Platform
We intend to use the Raspberry Pi 3b+.
The Raspberry Pi already has a built in module for I2C, this can be [enabled in buildroot](https://openest.io/en/2020/01/18/activate-raspberry-pi-4-i2c-bus/).

[Link on using I2C on Pi](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all)

[Link on using Buildroot with Pi](https://cellux.github.io/articles/diy-linux-with-buildroot-part-1/)

[Link on setting up a VPN server with a Pi](https://pimylifeup.com/raspberry-pi-vpn-server/)

We intend to purchase our own hardware for this project.

# Open Source Projects
We intend to use an open source [user space LCD driver .c file](https://github.com/eeenjoy/I2C_LCD2004/blob/master/For_Raspberry_Pi/C/i2c_lcd2004_test.c) as a starting and fallback point, this code will allow us to better as understand how to use the I2C module to communicate with the LCD. 

# Previously used Content
We will use the aesdchar driver as a reference on how to use the ioctl and llseek function to issue commands to the LCD.

# New Content
* We have not created a Buildroot image for a Raspberry Pi before. 
* We have not used a module (the I2C module) within another module (LCD module) before. 
* We have not created a module that interacts with hardware before. 
* We have not configured a VPN server to be running on a Linux image. 

# Shared Material
N/A

# Source Code Organization 
Ayden's repo will host the Buildroot Repository, Project Wiki, and individual issues [here](https://github.com/cu-ecen-5013/final-project-AydBlot)

Nick's repo will host the Application and Module code and individual issues [here](https://github.com/cu-ecen-5013/final-project-ssssNick)

Martin's repo will host individual issues [here](https://github.com/cu-ecen-5013/final-project-male2376)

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