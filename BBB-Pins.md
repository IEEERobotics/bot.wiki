## Pin Assignments

![Pinout](https://lh4.googleusercontent.com/hNVCAQCWzSN9wNL-aVBbJcCnK7Ami9bfr1BwYDvsulpJGD6EKBuo_kIo9zjKiCBUSuXuSnbRdwo=w1261-h471)

Connected Device | Physical Location | Mux Mode | Kernel# | µController#  | Notes
-----------------|-------------------|------------|----------|----------------|------
IR Select Line 0 | P8_12 | 7 | gpio44 | | SEL_D
IR Select Line 1 | P8_14 | 7 | gpio26 | | SEL_C
IR Select Line 2 | P8_16 | 7 | gpio46 | | SEL_B
IR Select Line 3 | P8_18 | 7 | gpio65 | | SEL_A
IR Read Front | P8_04 | 7 | gpio39 | |
IR Read Back | P8_06 | 7 | gpio35 | |
IR Read Left | P8_08 | 7 | gpio67 | |
IR Read Right | P8_10 | 7 | gpio68 | |
I2C-2_SCL(3) | P9_19 | 
I2C-2_SDA | P9_20 |
color_sensor LED | P8_19 |   |  |
Simon Says | | | | 
Simon-arm: Stepper-motor (1) | P8_37 | 7 | gpio78 | gpio2[14]
Simon-arm: Stepper-motor (2) | P8_39 | 7 | gpio76 | gpio2[12]
Simon-arm: Stepper-motor (3) | P8_41 | 7 | gpio74 | gpio2[10]
Simon-arm: Stepper-motor (4) | P8_43 | 7 | gpio72 | gpio2[8]
Simon-arm: Servo pwr | P9_21 | 7 | ehrpwm0B |
Simon Sensor- red | P9_11 | 7 | gpio30 |gpio0[30]
Simon Sensor- green | P9_12 | 7 | gpio60 |gpio1[28] | 
Simon Sensor- blue | P9_13 | 7 | gpio31 | gpio0[31]
Simon Sensor- Yellow | P9_15 | 7 | gpio48  | gpio1[16]
Rubix cube | | | |
Rubix gripper FWD | P9_27 | 7 | gpio115 | gpio3[19]
Rubix gripper REV | P9_29 | 7 | gpio111 | gpio3[15]
Rubix cube PWR    | P9_31 | 7 | gpio110 | gpio3[14]

Etch-a-sketch | | | | 
etch-left stepper-motor | P9_14 | 6 | ehrPWM1A_mux1 | | (all pwm's can be muxed to different outputs)
etch-right stepper-motor | P9_16 | 6 | ehrpwm1B_mux1 | | (check pwm muxing)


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

### Microcontroller Number

TODO

[Pitch]: http://www-rohan.sdsu.edu/~stewart/cs583/LearningXNA3_figs/Fig11-5_YawPitchRoll_usingCameraUpDir.png
[Yaw]: http://www-rohan.sdsu.edu/~stewart/cs583/LearningXNA3_figs/Fig11-5_YawPitchRoll_usingCameraUpDir.png