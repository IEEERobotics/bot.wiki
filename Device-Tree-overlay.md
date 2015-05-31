When creating an device tree overlay, one must consider which pins on the P9 and P8 header are not being used by the beaglebone board. Below is a Figure that details the initial state of the pins at boot up.

![](https://insigntech.files.wordpress.com/2013/09/bbb_pinouts.jpg)


![](https://github.com/jasteve4/beaglebone-pictures-p9-p8-test/blob/master/p8_header.png)
Above is a spreed sheet of the available pinmux assignments for the p8 header. The pins that are marked in red are used by the beaglebone board. Pins 34 through 46 are tied to the boot configuration pins and the HDMI. These pins can be used after the ROM has been initialized. Any devices that is hooked up to these pins will need to be in the high impedance state on boot up.   

Below is a spreed sheet of the available pinmux assignments for the p9 header. 
![](https://github.com/jasteve4/beaglebone-pictures-p9-p8-test/blob/master/p9_header.png)
