## Overview

<strike>The IR Array is (will be) a self contained 16 bit analog IR device that will use a MSP430 to report the input via I2C output.</strike>
Now investigating a self-contained I2C adc chip with 8 analog inputs.

## Hardware and Software


* 2 x [Pololu QTR-8A Reflectance Sensor Array](http://www.pololu.com/catalog/product/960)
* 2 x [ADC128D818 ](http://www.ti.com/lit/ds/snas483e/snas483e.pdf)

<strike>* 1 x [16 bit analog mux](https://docs.google.com/file/d/0B_7IPKiQjuIZZ2t2a2V5LWNiMWs/edit?usp=sharing)
<strike>* 1 x [MSP430G2332](https://docs.google.com/file/d/0B_7IPKiQjuIZV0FKM3llbllxbDg/edit?usp=sharing)
<strike>* 1 x Perfboard (eventually will design a PCB board)
<strike>* 1 or 2 (undecided) x 2*8 headed 16 bit cables </strike>


<strike> The MSP430 device is programmed with TI's Launchpad Developer.



<strike>The software used is TI's Code Composer Studio (CCS 5.4.0).
<strike>Important information about using CCStudio can be found on [this wiki][1].

<strike>For Linux Systems, attempting to use mspgcc and msp430-gdbproxy.
<strike>[mspgcc wiki] </strike>

## Current Development
Testing the I2C control of the adc chip, from either BBB or arduino.

<strike>The g2332_adc_with_mux project has been developed, and the mux does switch easily in the microseconds range.
<strike>The I2C clock can easily be set up to 16MHz.

<strike>Next, I2C code needs to be fleshed out.
<strike>One current working code is the adc_mux_slave_I2C code, which works in pair with the <strike>mspg2xx2_usci_i2c_master_tx code.
<strike>The BBB I2C code is still being developed, as is the slave code that actually parses and transmits the IR Array data. </strike>


## Documentation

* [Beginning Microcontrollers with the MSP430 Tutorial](https://docs.google.com/file/d/0B_7IPKiQjuIZM0ViWUMxT1A0c0U/edit?usp=sharing)
* [MSP-EXP430G2 LaunchPad Experimenter Board User's Guide](https://docs.google.com/file/d/0B_7IPKiQjuIZQmpDenZYcnpqUk0/edit?usp=sharing)
* [Launchpad Pinout Guide]

## BeagleBone Black as Master

This is definitely a work in progress, but I'm just listing some tools and whatnot used here.

* [smbus package for Debian] (if downloading directly use the armfh architecture)
* [smbus commands]
* smbus usage
  * [StackOverfow: Using Python smbus on a Raspberry Pi - confused with syntax]
  * [Interfacing with I2C Devices]
* [i2c-tools package for Debian] (if downloading directly use the armfh architecture)
* [How-To i2c-tools] 
* [Adafruit_I2C library]
* [adafruit_I2C tutorial] (not very in-depth)


[1]: http://processors.wiki.ti.com/index.php/Projects_and_Build_Handbook_for_CCS#File_specific_options
[smbus package for Debian]: http://packages.debian.org/squeeze/python-smbus
[smbus commands]: http://wiki.erazor-zone.de/wiki:linux:python:smbus:doc
[StackOverfow: Using Python smbus on a Raspberry Pi - confused with syntax]: http://stackoverflow.com/questions/17317317/using-python-smbus-on-a-raspberry-pi-confused-with-syntax
[Interfacing with I2C Devices]: http://elinux.org/Interfacing_with_I2C_Devices
[i2c-tools package for Debian]: http://packages.debian.org/sid/utils/i2c-tools
[How-To i2c-tools]: http://www.lm-sensors.org/wiki/i2cToolsDocumentation
[Adafruit_I2C library]: https://github.com/adafruit/Adafruit-Raspberry-Pi-Python-Code/tree/master/Adafruit_I2C
[adafruit_I2C tutorial]: http://learn.adafruit.com/setting-up-io-python-library-on-beaglebone-black/i2c
[Launchpad Pinout Guide]: http://www.43oh.com/2011/11/tutorial-to-use-your-launchpad-as-a-programmer/
[mspgcc wiki]: http://sourceforge.net/apps/mediawiki/mspgcc/index.php?title=MSPGCC_Wiki