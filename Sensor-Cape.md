#Sensor Cape

The sensor cape can interface with 4 resistive inputs and 32 analog inputs.
The sensor cape use the following basic conponents:
 
1) Four ADC ics. ADS7830

2) One 4 channel pnp bjt. MMPQ2907A

3) Two 4 channel pot. ISL23348  

##ADCs

The ADS7830 is a i2c Addressable devices. The i2c addresses range form 0x48 to 0x4b.
Each adc can read up to 8 analog inputs. 
Each adcs is connected to a 16 pin connector. This 16 pin connector is used to interface with the 8 channel ir array.

##Resistive Inputs

