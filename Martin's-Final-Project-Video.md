# Overview

This page provides an overview of Martin Lennartz's contribution to the AESD Final Project **Linux VPN Server with Display**

# Video Outline
See [here for video outline](https://drive.google.com/open?id=13JhE5eU9pBLqTmjDhGFlXX3h4fk6F5Cl).

The video demonstrates:
* The userspace program's test ability to take multiple process streams of input into a single output process.
* The userspace program's test ability to used shared memory to pass information to another process for output to LCD using I2C module.
* The userspace program's ability to collect and format time, current device's IP address, connection IP's address for output to the LCD using Nick's LCD module.  Additional output of the project team member's names.

## Challenges
My most difficult challenges faced when implementing this project were:
* Creating the Makefile using multiple files into a single project in a sub-directory using buildroot.
* Developing a system of many-to-one process flow using non-blocking named pipe and shared memory.
* Accessing specific system information from userspace such as IP and host information.

## Lessons Learned
The most important topics I learned from this project were:
* Using buildroot to actually build an image that can be used on hardware.
* Understanding how processes can work together and different methods of inter-process communication. 
* The importance of having ioctl commands to fill general and specific purposes to allow hardware to handle operations that the software would struggle to meet timing. 