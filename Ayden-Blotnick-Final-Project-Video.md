# Overview

This page provide's an overview of Ayden Blotnick's contribution to the AESD Final Project Raspberry Pi VPN server.

# Video Outline
[Please click here to access the video](https://drive.google.com/file/d/1dpc_a0yku4O3qNK9Fvo7zUvJDeQ945Wv/view?usp=sharing)

The video demonstrates:
* Creation of server and client certificates and keys.
* Firewall rules that allow the server to propagate traffic to the gateway. 
* Dynamic IP address assigning for the vpn server.
* Connection of client to server and functional client through the vpn.

## Challenges
My most difficult challenge when implementing this project were:
* Installing all the necessary files to allow for openVPN to function properly on the device. I needed to add a series of additional modules and binaries alongside openVPN including ntpd, tun, easyrsa, wpa_supplicant and various wifi modules, and iptables to allow for openvpn to work.
* I originally was creating certificates for the client on the server side and transferring them to the client over scp, but the client was unable to connect due to an "expired certificate". I didn't quite understand as I had just made them and transferred them over. Turns out the time was not getting updated on the device boot so the device was creating them at the beginning of the unix epoch, or Jan 1 1970, so my certificates were 50 years old. This is why I needed to install ntpd.
* Configuring each of the added modules and binaries via their respective configuration files. Also using an entirely empty linux image from scratch also proved to be a challenge since I needed to understand the capabilities of the device, which were limited.

## Lessons Learned
The most important topics I learned from this project were:
* Always document and have a backup of what you are doing, aka the base_external config file.
* Sketching out your entire network topology allows one to better understand what you are trying to accomplish.
* Read the documentation multiple times to understand.
* openVPN forums are very useful.

