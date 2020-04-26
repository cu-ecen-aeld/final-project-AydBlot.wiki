# Overview

This page provides an overview of Nick Brubaker's contribution to the AESD Final Project Linux VPN Server with Display

# Video Outline
See https://drive.google.com/file/d/1ZPyHUytjEsKilUFNFa3QLEsZ5tewKJ9q/view?usp=sharing

The video demonstrates:
* LCD initialization by startup scripts that load driver module
* Writing strings to the LCD though the command line
* Running test program that uses more advanced LCD driver module features (seeking and clearing screen with ioctl command)

## Challenges
My most difficult challenges faced when implementing this project were:
* Figuring out how to do I2C reads and writes in a Linux kernel module
* Mapping logical f_pos to actual positions on the LCD screen
* Debugging module functions that couldn't be tested from the command line

## Lessons Learned
The most important topics I learned from this project were:
* Return values of low-level driver functions used in a Linux kernel module should be checked and returned if an error occurred
* Understand how your hardware works before creating a device driver module for it or you may be surprised by its behavior and have to rewrite some code
* A test program should be created and used throughout the module development process since not all module functions can be tested from the command line and writing the entire test program at the end is time consuming

