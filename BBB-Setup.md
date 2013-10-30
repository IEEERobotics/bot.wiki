Latest Flasher Image:
http://rcn-ee.net/deb/flasher/wheezy/

To upload or synchronize a new image with your BBB:

1) Download the latest flasher image to your computer  
2) Plug a MicroSD card into your computer.  
3) Open terminal  
Decompress the image:  
`unxz -k BBB-eMMC-flasher...`  
Find the SD card and confirm  
`ls /dev/disk* `  
Copy the image bitwise onto the SD Card. Be careful with the output file name. This can wipe out your hard drive.  
`sudo dd bs=1M if=BBB-eMMC-flasher... of=/dev/disk# `  
4) Wait 10 minutes or so until the image is copied onto the SD card.  
5) Once you have the image on the SD card, plug the card into the BBB, and power up the BBB.
6) Wait 10 minutes or so until all 4 LEDs turn on and stay on.  

SSH into the BBB to confirm your new image:  
`ssh root@192.168.7.2`  
If you get a warning "Remote Host Identification Has Changed"  
`ssh-keygen -R 192.168.7.2`  
Confirm your linux kernel:  
`uname -r`  

Now get ready to load the current bot code onto the BBB