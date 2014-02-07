This page will document how to get the bot up and running, including powering it, connecting to it and controlling it.

## Powering the bot

There are two sides of the bot's power systems: the logic side and the motor side. The logic side powers the BeagleBone Black, the wireless NICs, the ultrasonic sensors and the IR sensors. The motor side powers the drive motors, gun motors and turret servos. You can use the systems on the logic side without the motor side being powered, but you can't do intelligent things with the systems on the motor side without the logic side.

The logic side is physically located on the right side of the bot (using the standard convention that the bone is the front). By "physically located", I'm talking about its green rectangle voltage regulators and its on/off switch.

The motor side is physically located on the right side of the bot. It has the same style on/off switch, but uses a red voltage regulator with a prominent black and copper circle. 

### External power

When using the bot on the bench, it's best to power it from a bench power supply, in order to preserve the batteries. The video below describes how to start with a fresh-from-the-locker bot and get it powered from a bench PSU.

TODO: Video link

### Battery power

Battery power is much simpler, but is only recommend if you're going to do testing that requires the bot to be mobile or away from the bench. _Our batteries drain fairly quickly and charge slowly, so plan accordingly._

TODO: Video link

## Connecting to the bot

### Wired USB

Using the wired USB connection is easy and reliable, but has some major drawbacks. It's only suited for bench work do to your wired tether. Also, you'll lose your connection to the Internet unless you do some additional work. Unless the wireless setup is flaking out, it's best to use that method.

From the cables box, which typically lives in locker 43, you'll need a USB to micro USB cable. Plug the USB end into your laptop and the micro USB end into the bone, as pictured below.

TODO: Picture of micro USB port on the bone.

If the bone is already booted (which implies that it's getting power from the bot), then you may need to reset it once you plug in the USB cable. Almost nothing on the bone is plug-and-play - plugging in anything new requires a reboot.

This tiny switch labeled "reset" is located on the side of the bone with an Ethernet port, near the heartbeat lights (which flash when the bone is on and not crashed). Pressing it hard-resets the bone.

TODO: Photo of reset switch

On your laptop, once the bone comes up (which typically takes 30-45 seconds, but could take longer if the WNICs have trouble) you should see a new network interface:

```
daniel@daniel-u ~$ ifconfig
<snip>
eth4      Link encap:Ethernet  HWaddr c8:a0:30:b5:4d:52  
          inet addr:192.168.7.1  Bcast:192.168.7.255  Mask:255.255.255.0
          inet6 addr: fe80::caa0:30ff:feb5:4d52/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:36 errors:0 dropped:0 overruns:0 frame:0
          TX packets:647 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:4548 (4.5 KB)  TX bytes:91191 (91.1 KB)
<snip>
```

You can recognize the new interface by the `192.168.7.1` IP network address. You can now use SSH to connect to the bone:

```
daniel@daniel-u ~$ ssh root@192.168.7.2
Host key fingerprint is 11:46:25:3b:bb:8e:0a:90:5a:c1:00:f8:18:0f:fd:ea
+--[ECDSA  256]---+
|=.     .=..      |
|+o.    . +       |
| *o.    +        |
|..o..    +       |
|o ..    S        |
|.o.      .       |
|...     .        |
|  E.   o         |
|    ... .        |
+-----------------+

root@192.168.7.2's password: 
Linux arm 3.8.13-bone32 #1 SMP Fri Dec 13 16:57:41 UTC 2013 armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Dec 18 01:21:40 2013 from daniel-u.local
root@arm:~# 
```

Root's password is `root` (robotics seems incompatible with security, as much as that pains me, lol). There's also typically a user called `ncsubot`, which uses the password `bot2014`.

You're now connected to the bot via USB. Congrats!

### Wireless

The bot's USB port runs to a USB hub, which drives two wireless network interface cards (WNICs).

TODO: Photo of WNICs

One WNIC is set to automatically connect to the `ncsu` network at boot. The other is set to broadcast a wireless access point, just like your home router. You can connect to that access point just like you would connect to any other wireless network. It's called `ieeebot` and is open (no wireless security). The two interfaces are bridged, which implies that while connected to the bot's `ieeebot` network, you'll still have a connection to the Internet through the `ncsu` network. See the wiki page on dedicated to this subject for more details.

TODO: What IP does the bone listen on? Describe that here.

You're now connected to the bot via it's wireless network. Congrats!

## Controlling the bot

