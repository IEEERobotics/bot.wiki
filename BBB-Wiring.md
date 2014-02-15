## Pin Assignments

Connected Device | Physical Location | Mode # | Mode
-----------------|-------------------|--------|-----
IR Select Line 0 | P9_12 | 7 | GPIO_44
IR Select Line 1 | P9_14 | 7 | GPIO_26
IR Select Line 2 | P9_16 | 7 | GPIO_46
IR Select Line 3 | P9_18 | 7 | GPIO_65

## Explanation

### Connected Device

Description of the robot system connected to this pin.

### Physical Location

Physical address of the pin on the BBB. The physical address schema has two components. The first, given by P8/P9, tells which of the two large banks on the bone the pin is located on. The second tells where on the bank the pin is located. One side of each bank is even and the other side is odd. The small numbers start in the end of the bone closest to the 5V barrel jack.

TODO: Pictures

### Mode #

The mux modes determine what each physical pin is actually configured to do. So, for example, most pins that are put into mode 7 act as GPIOs. Putting the same pin into mode 6 may reconfigure it to act as a PWM pin, for example.

### Mode

TODO: What is this?