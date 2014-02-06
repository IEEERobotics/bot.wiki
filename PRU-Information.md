<b>Steps to get up and running</b>
* Start with RCN latest flasher image (www.rcn-ee.net)
* PRU Package that needs to be installed: https://github.com/beagleboard/am335x_pru_package
* Install device Tree compiler (DTC) from 
  * patch for DTC compiler "for -@ symbol"

```
$ git clone git://www.jdl.com/software/dtc.git
$ cd dtc
$ git checkout 27cdc1b16f86f970c3c049795d4e71ad531cca3d
$ wget https://github.com/beagleboard/meta-beagleboard/raw/master/common-bsp/recipes-kernel/dtc/dtc/0001-dtc-Dynamic-symbols-fixup-support.patch
$ patch -p1 < 0001-dtc-Dynamic-symbols-fixup-support.patch
$ make
```

* DTC used to 
  * modify device tree overlay
  * Fragment for one ultrasonic :  https://github.com/Teknoman117/beaglebot/blob/master/hcsr04-demo/hcsr04_demo.dts
  * Need to modify for 4 sensors and specific pins:

```
```

* sub-centimeter should be possible

A guide for using the PRU
http://www.element14.com/community/community/knode/single-board_computers/next-gen_beaglebone/blog/2013/05/22/bbb--working-with-the-pru-icssprussv2

Ultrasonic Demo
https://github.com/PaladinEng/beaglebot/tree/master/hcsr04-demo

<b>Setting up PRU on BBB</b>
<br>
* [BeagleBone Black: Introduction to PRU-ICSS](http://analogdigitallab.org/articles/beaglebone-black-introduction-pru-icss)
<br>
* [Working with the PRU-ICSS/PRUSSv2](http://www.element14.com/community/community/knode/single-board_computers/next-gen_beaglebone/blog/2013/05/22/bbb--working-with-the-pru-icssprussv2)

<b>PRU Instruction set Wiki</b>
<br>
* [PRU Software Development](http://processors.wiki.ti.com/index.php/Programmable_Realtime_Unit_Software_Development)

<b>AM335x PRU-ICSS Reference Guide Download</b>
<br>
* [GitHub Download](https://github.com/beagleboard/am335x_pru_package/blob/master/am335xPruReferenceGuide.pdf)

<b>Some Examples of Others Using PRUs</b>
<br>
* [Representation of a sinusoidal wave using pulse width modulation](http://elinux.org/ECE497_BeagleBone_PRU)
<br>
* [Imaging with a PRU connected Camera](http://www.element14.com/community/community/knode/single-board_computers/next-gen_beaglebone/blog/2013/08/18/bbb--imaging-with-a-pru-connected-camera)

