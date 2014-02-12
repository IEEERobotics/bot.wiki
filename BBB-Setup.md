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
daniel@daniel-u $ unxz -k BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img.xz # Name may change
daniel@daniel-u $ ls -rclh | tail -n 1
-rw-rw-r-- 1 daniel daniel 1.7G Feb 11 20:09 BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img
```

4) Find the SD card:
```
daniel@daniel-u $ sudo fdisk -l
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
daniel@daniel-u $ sudo dd bs=1M if=BBB-eMMC-flasher-debian-7.3-2014-01-24-2gb.img of=/dev/mmcbl 
1700+0 records in
1700+0 records out
1782579200 bytes (1.8 GB) copied, 248.878 s, 7.2 MB/s
``` 

6) Wait 10 minutes or so until the image is copied onto the SD card.

7) Once you have the image on the SD card, remove the MicroSD card from it's SD adapter and plug it into the BBB.

![MicroSD card in BBB](https://lh6.googleusercontent.com/-J212dwKDhks/UvrQoVf14AI/AAAAAAAAUyI/53FtNHXvr9s/w826-h620-no/IMG_20140211_203829.jpg)

Now plug the BBB into your laptop using a MiniUSB cable, which will power the BBB.

![BBB connected via MiniUSB](https://lh4.googleusercontent.com/-_6gVtNVRqkY/UvrQ38Rz9iI/AAAAAAAAUyU/oeEey-Udv3w/w826-h620-no/IMG_20140211_203915.jpg)

8) Wait 10 minutes or so until all 4 LEDs turn on and stay on. The Debian image has now been flashed to the bone.

![BBB flashed with 4 solid lights](https://lh5.googleusercontent.com/-qsZHJr94Bw8/UvrTNdamGxI/AAAAAAAAUyw/TmMS_wJxq7Y/w826-h620-no/IMG_20140211_204933.jpg)

The bone should should accept SSH connections after a few minutes of boot time (even while the image is being copied from the SD to the BBB). It will appear as a network interface with network IP address 192.168.7.1.

```
daniel@daniel-u $ ifconfig
<...snip'd other interfaces...>
eth5      Link encap:Ethernet  HWaddr 90:59:af:56:d2:b3  
          inet addr:192.168.7.1  Bcast:192.168.7.3  Mask:255.255.255.252
          inet6 addr: fe80::9259:afff:fe56:d2b3/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:40 errors:0 dropped:0 overruns:0 frame:0
          TX packets:40 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:6493 (6.4 KB)  TX bytes:10569 (10.5 KB)
<...snip'd other interfaces...>
```

Once this interface shows up, you can SSH into the bone and actually see the rsync process running (which is what's copying the SD image onto the Bone's storage). The root user's default password is `root`.

```
daniel@daniel-u $ ssh root@192.168.7.2
The authenticity of host '192.168.7.2 (192.168.7.2)' can't be established.
ECDSA key fingerprint is 75:82:ae:4f:44:37:e5:bb:c6:0f:8d:a8:cd:f3:7c:d7.
+--[ECDSA  256]---+
|            .    |
|         . o     |
|        o = o    |
|       o o + .   |
|        S   .    |
|       o   o +   |
|      . . . * . .|
|       o +.o o. E|
|        o ooo... |
+-----------------+
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.7.2' (ECDSA) to the list of known hosts.
root@192.168.7.2's password: 
Linux arm 3.8.13-bone37 #1 SMP Thu Jan 23 00:56:41 UTC 2014 armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
root@arm:~# ps -ely | grep rsync
S     0  3260  2235  1  80   0  1292  1635 -      ?        00:00:05 rsync
S     0  3261  3260  0  80   0   748  1445 -      ?        00:00:00 rsync
D     0  3262  3261  8  80   0   996  1609 -      ?        00:00:21 rsync
```

Once the four lights stay solid-on, use your SSH connection to properly shutdown the bone (we don't know if this is necessary, but it seems like a reasonable idea).

```
root@arm:~# shutdown -hP now

Broadcast message from root@arm (pts/0) (Fri Jan 24 22:33:06 2014):

The system is going down for system halt NOW!
root@arm:~# Connection to 192.168.7.2 closed by remote host.
Connection to 192.168.7.2 closed.
daniel@daniel-u $ 
```

9) At this point, you have Debian installed on the BBB's internal storage. Congrats! 

Remove the MicroSD card from the bone.

![MicroSD card removed from BBB](https://lh6.googleusercontent.com/-mP_hI7kA0K0/UvrUV6y9N2I/AAAAAAAAUzA/VWPDG4-gCkg/w826-h620-no/IMG_20140211_205425.jpg)

Unplug the bone and the plug it back into your laptop, to power it and start it booting.

![MiniUSB cable plugged back into bone with MicroSD card removed in background](https://lh4.googleusercontent.com/-SU_D9GuLviI/UvrVE1XLITI/AAAAAAAAUzw/Q1hvDX57pzo/w826-h620-no/IMG_20140211_205556.jpg)

Note that during one setup, after doing this I had only a power light and no heartbeat lights. Unplugging the bone and plugging it back in yet again solved the problem.

10) SSH into the BBB to confirm your new image: 

```
daniel@daniel-u $ ssh root@192.168.7.2
Host key fingerprint is 75:82:ae:4f:44:37:e5:bb:c6:0f:8d:a8:cd:f3:7c:d7
+--[ECDSA  256]---+
|            .    |
|         . o     |
|        o = o    |
|       o o + .   |
|        S   .    |
|       o   o +   |
|      . . . * . .|
|       o +.o o. E|
|        o ooo... |
+-----------------+

root@192.168.7.2's password: 
Linux arm 3.8.13-bone37 #1 SMP Thu Jan 23 00:56:41 UTC 2014 armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Fri Jan 24 22:24:52 2014 from daniel-u.local
```

You may get this crazy-looking but no-big-deal warning:
```
daniel@daniel-u $ ssh root@192.168.7.2
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ECDSA key sent by the remote host is
75:82:ae:4f:44:37:e5:bb:c6:0f:8d:a8:cd:f3:7c:d7.
Please contact your system administrator.
Add correct host key in /home/daniel/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/daniel/.ssh/known_hosts:22
  remove with: ssh-keygen -f "/home/daniel/.ssh/known_hosts" -R 192.168.7.2
ECDSA host key for 192.168.7.2 has changed and you have requested strict checking.
Host key verification failed.
```

Fix it with the command given in the warning message:
```
daniel@daniel-u $ ssh-keygen -f "/home/daniel/.ssh/known_hosts" -R 192.168.7.2
/home/daniel/.ssh/known_hosts updated.
Original contents retained as /home/daniel/.ssh/known_hosts.old
```

Now that you're SSH'd in, confirm your linux kernel:
```
root@arm:~# uname -r
3.8.13-bone37
```

## Getting Internet access on the BBB

At this point, you need to get network access.

### Using IP forwarding

Run the following on your laptop:

```
daniel@daniel-u ~$ sudo -i
[sudo] password for daniel: 
root@daniel-u ~$ echo 1 > /proc/sys/net/ipv4/ip_forward
root@daniel-u ~$ iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
root@daniel-u ~$ iptables -A FORWARD -i eth0 -o eth1 -m state --state RELATED,ESTABLISHED -j ACCEPT
root@daniel-u ~$ iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
```

### Using a WNIC

TODO

## Getting necessary packages and code

When connected to the bone, with internet access, run the following and follow the prompts:

```
root@arm:~# wget -O setup_bone.sh https://raw.github.com/NCSUhardware/bot/master/scripts/setup_bone.sh?token=2446394__eyJzY29wZSI6IlJhd0Jsb2I6TkNTVWhhcmR3YXJlL2JvdC9tYXN0ZXIvc2NyaXB0cy9zZXR1cF9ib25lLnNoIiwiZXhwaXJlcyI6MTM5Mjc3Nzg5NH0%3D--24270da67692a1525225c9be72080084b31fe089
root@arm:~# chmod +x setup_bone.sh
root@arm:~# ./setup_bone.sh
```
