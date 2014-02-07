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

Using the wired USB connection is easy and reliable, but is only suited for bench work.

From the cables box, which typically lives in locker 43, you'll need a USB to micro USB cable. Plug the USB end into your laptop and the micro USB end into the bone, as pictured below.

TODO: Picture of micro USB port on the bone.

### Wireless

## Controlling the bot