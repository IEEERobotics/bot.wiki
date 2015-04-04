## Pin Assignments

![Pinout](https://lh4.googleusercontent.com/hNVCAQCWzSN9wNL-aVBbJcCnK7Ami9bfr1BwYDvsulpJGD6EKBuo_kIo9zjKiCBUSuXuSnbRdwo=w1261-h471)

Connected Device | Physical Location | Mux Mode | Kernel# | µController#  | Notes
---------------------|-------------------|------------|----------|----------------|------
I2C-2_SCL(3) | P9_19 | 
I2C-2_SDA | P9_20 |
color_sensor LED | P8_19 |   |  |
---------------------|-------------------|------------|----------|----------------|------
Simon Says | | | | 
Simon-arm: Stepper-motor (1) | P8_37 | 7 | gpio78 | gpio2[14]
Simon-arm: Stepper-motor (2) | P8_39 | 7 | gpio76 | gpio2[12]
Simon-arm: Stepper-motor (3) | P8_41 | 7 | gpio74 | gpio2[10]
Simon-arm: Stepper-motor (4) | P8_43 | 7 | gpio72 | gpio2[8]  
Simon-arm: Servo pwr | P9_21 | 7 | ehrpwm0B |
---------------------|-------------------|address|----------|----------------|------
Simon-arm- red(1) | P8_21 | |gpio62 |  0x080  
Simon-arm- red(2) | P8_23 | |gpio36 |  0x010  
Simon-arm- green(1) | P8_25 | |gpio32 | 0x000  
Simon-arm- green(2) | P8_27 | |gpio86 | 0x0E0  
Simon-arm- blue(1)  | P8_29 | |gpio87 | 0x0E4
Simon-arm- blue(2)  | P8_31 | |gpio10 | 0x0D8  
Simon-arm- yellow(1) | P8_33 | |gpio9 | 0x0D4  
Simon-arm- yellow(2) | P8_35 | |gpio8 | 0x0D0  
Simon-arm- center(1) | P8_3 | |gpio38 | 0x018  
Simon-arm- center(2) | P8_5 | |gpio34 | 0x008    
backup  |  P8_36 | | |  
backup  |  P8_38 | | |  
backup  |  P8_40 | | |  
---------------------|-------------------|------------|----------|----------------|------
Simon Sensor- red | P9_11 | 7 | gpio30 |gpio0[30]
Simon Sensor- green | P9_12 | 7 | gpio60 |gpio1[28] | 
Simon Sensor- blue | P9_13 | 7 | gpio31 | gpio0[31]
Simon Sensor- Yellow | P9_15 | 7 | gpio48  | gpio1[16]
---------------------|-------------------|------------|----------|----------------|------
Rubix cube        | | | |
Rubix turn-servo  | P9_42 | 7 | pwm 2 | |
Rubix gripper FWD (I1 or I3) | P8_32 | 7 | gpio_11 | |
Rubix gripper REV (I2 or I4) | P8_30 | 7 | gpio_89 | |
Rubix cube PWR  E  | P8_28 | 7 | gpio_88 | |
---------------------|-------------------|------------|----------|----------------|------
Etch a sketch | | | |
Etch_Left Step Motor(1) | P8_12 | 7 | gpio44 | gpio1[12] |
Etch_Left Step Motor(2) | P8_14 | 7 | gpio26 | gpio0[26] |
Etch_Left Step Motor(3) | P8_16 | 7 | gpio46 | gpio1[14] |
Etch_Left Step Motor(4) | P8_18 | 7 | gpio65 | gpio2[1] |
Etch_Right Step Motor(1) | P9_23 | 7 | gpio49 | gpio1[17] |
Etch_Right Step Motor(2) | P9_24 | 7 | gpio15 | gpio0[15] |
Etch_Right Step Motor(3) | P9_25 | 7 | gpio117 | gpio3[21] |
Etch_Right Step Motor(4) | P9_26 | 7 | gpio14 | gpio0[14] |



## Pin Assignments Explanation

### Connected Device

Description of the robot system connected to this pin.

### Physical Location

Physical address of the pin on the BBB. The physical address schema has two components. The first, given by P8/P9, tells which of the two large banks on the bone the pin is located on. The second tells where on the bank the pin is located. One side of each bank is even and the other side is odd. The small numbers start in the end of the bone closest to the 5V barrel jack.

This shows P8, at the high-numbered end.
![P8 bank on high end](https://lh6.googleusercontent.com/-ACPY8qqFWg8/Uv_KOYu88FI/AAAAAAAAU0w/JaCXiWZfFuo/w1185-h889-no/IMG_20140215_150911.jpg)

### Mux Mode

The mux modes determine what each physical pin is actually configured to do. So, for example, most pins that are put into mode 7 act as GPIOs. Putting the same pin into mode 6 may reconfigure it to act as a PWM pin, for example. 


### Kernel Number

These are the pin numbers as they are presented by the kernel to user space programs (like our code, [more info](https://www.kernel.org/pub/linux/kernel/people/mochel/doc/papers/ols-2005/mochel.pdf)). __If you're writing code to interface with the hardware, this is likely the number you're looking for__. You can interact with GPIO pins by writing values to the files in `/sys/class/gpio`. Same for PWM pins, using the files in `/sys/class/pwm`.

To find the kernel number:
Look at the pinout of the beaglebone, located on page 71 and 73 of the BeagleBone Black manual. (note, these numbers may change as they revise it, but it'll be in there).

You'll find the micro-controller number, which will be in the format gpio0[6], which denote the number of the GPIO controller, and the number of the GPIO on that controller.

To get the kernel number: multiply 32 by the first number and add the second number.
ie:
gpio0[6] = 32*0 + 6 = 6   
gpio1[5] = 32*1 + 5 = 37   

### PWM number

0A = 1   
0B = 2   
1A = 3    
1B = 4   
2A = 5   
2B = 6   

### Microcontroller Number

TODO

### Assigning pins  

From the root directory of the project there is a script `setup_all.sh`   
`bot2014/bot/setup/fs-common/root/startup/setup_all.sh`
which handles exporting gpios and pwm's to the codebase.
Simply find the kernel/pwm number, and type in `load_gpio ##` or `load_pwm ##`.
Be sure to add relevant comments to make what you're exporting explicit.


[Pitch]: http://www-rohan.sdsu.edu/~stewart/cs583/LearningXNA3_figs/Fig11-5_YawPitchRoll_usingCameraUpDir.png
[Yaw]: http://www-rohan.sdsu.edu/~stewart/cs583/LearningXNA3_figs/Fig11-5_YawPitchRoll_usingCameraUpDir.png