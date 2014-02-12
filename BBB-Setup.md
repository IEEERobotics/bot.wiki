## Installing Debian

The BBB comes with an image installed, but you'll want to flash a Debian image customized by RCN.

1) Download the [latest flasher image](http://rcn-ee.net/deb/flasher/wheezy/). From that link, choose the most recent image.

```
daniel@daniel-u ~$ wget http://rcn-ee.net/deb/flasher/wheezy/BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz # Image may change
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

![MicroSD card and SD adapter](https://lh5.googleusercontent.com/-FInSwvFEg7w/UvrIwD5drLI/AAAAAAAAUx0/wE7R_lrApVY/w826-h620-no/IMG_20140211_200445.jpg)

3) Decompress the image:
```
daniel@daniel-u bot$ unxz -k BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz # Name may change
daniel@daniel-u bot$ ls -rclh | tail -n 1
-rw-rw-r-- 1 daniel daniel 1.7G Feb 11 20:09 BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img
```

4) Find the SD card:
```
daniel@daniel-u bot$ sudo fdisk -l
<...snip'd my other disks...>
Disk /dev/mmcblk0: 15.9 GB, 15931539456 bytes
255 heads, 63 sectors/track, 1936 cylinders, total 31116288 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x00000000

        Device Boot      Start         End      Blocks   Id  System
/dev/mmcblk0p1            8192    31116287    15554048    c  W95 FAT32 (LBA)
```

Note that you're looking for the _disk_, not the partition. So, in our case, the disk is `/dev/mmcblk0` and the partition is `/dev/mmcblk0p1`. You can use the size given by fdisk to be sure that you're not choosing one of your drives (like the one that stores your OS!).

5) Copy the image bitwise onto the SD Card. Be careful with the output file name. _This can wipe out your hard drive._

Note that `BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img` is in my current working directory.

```
daniel@daniel-u bot$ sudo dd bs=1M if=BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img of=/dev/mmcbl 
1700+0 records in
1700+0 records out
1782579200 bytes (1.8 GB) copied, 248.878 s, 7.2 MB/s
``` 

6) Wait 10 minutes or so until the image is copied onto the SD card.

7) Once you have the image on the SD card, remove the MicroSD card from it's SD adapter and plug it into the BBB.

TODO: Image

Now plug the BBB into your laptop using a MiniUSB cable, which will power the BBB.

TODO: Image

8) Wait 10 minutes or so until all 4 LEDs turn on and stay on. The Debian image has now been flashed to the bone.

TODO: Image

9) SSH into the BBB to confirm your new image:  
`ssh root@192.168.7.2`
If you get a warning "Remote Host Identification Has Changed"  
`ssh-keygen -R 192.168.7.2`  
Confirm your linux kernel:  
`uname -r`  

## Install bot code

TODO