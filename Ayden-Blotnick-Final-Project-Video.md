# Overview

This page provide's an overview of Ayden Blotnicks contribution to the AESD Final Project <Projectname>

# Video Outline
See <TODO: insert link to video>

The video demonstrates:
* Setup of widget X
* Connect to widget X using widget Y
* Show feature Z of Widget X

## Challenges
My most difficult challenge when implementing this project were:
* Installing all the necessary files to allow for openVPN to function properly on the device. I needed to add a series of additional modules and binaries alongside openVPN including ntpd, tun, easyrsa, wpa_supplicant and various wifi modules, and iptables to allow for openvpn to work.
* I originally was creating certificates for the client on the server side and transferring them to the client over scp, but the client was unable to connect due to an "expired certificate". I didn't quite understand as I had just made them and transferred them over. Turns out the time was not getting updated on the device boot so the device was creating them at the beginning of the unix epoch, or Jan 1 1970. Turns out my certificates were 50 years old, which is why I needed to do ntpd.
* Configuring each of the added installs as well for an empty linux image from scratch also proved to be a challenge. Such as creating the configuration files for client and server 

## Lessons Learned
The most important topics I learned from this project were:
* Always document and have a backup of what you are doing, aka the base_external config file.
* 
* ...

