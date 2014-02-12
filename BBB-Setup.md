## Installing Debian

The BBB comes with an image installed, but you'll want to flash a Debian image customized by RCN.

1) Download the [latest flasher image](http://rcn-ee.net/deb/flasher/wheezy/).

```
daniel@daniel-u ~$ wget http://rcn-ee.net/deb/flasher/wheezy/BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz
--2014-02-11 20:03:22--  http://rcn-ee.net/deb/flasher/wheezy/BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz
Resolving rcn-ee.net (rcn-ee.net)... 69.163.128.251
Connecting to rcn-ee.net (rcn-ee.net)|69.163.128.251|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 172707532 (165M) [text/plain]
Saving to: `BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz.1'

100%[==============================================================================================>] 172,707,532 5.85M/s   in 64s     

2014-02-11 20:04:27 (2.58 MB/s) - `BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz.1' saved [172707532/172707532]
```

2) Plug a MicroSD card into your computer.

3) Open terminal  

Decompress the image:
`unxz -k BBB-eMMC-flasher...`

Find the SD card and confirm  
`ls /dev/disk* `  

Copy the image bitwise onto the SD Card. Be careful with the output file name. _This can wipe out your hard drive._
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