# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

# Pre-Lab
# Question 1:

What is lux? What formula is used to calculate the lux measured by the OPT3001 Ambient Light Sensor? Refer to the OPT3001 Datasheet in the Result Register section (7.6.1.1.1).

Lux is the unit that is used to measure incoming light. For example on the OPT3001 light sensor, there is an output that is measured in lux for the amount of light the sensor detects. 

The formula: lux = LSB_Size x R[11:0] where the LSB_Size = 0.01 x 2^(E[3:0]) and R represents the read data from the register.

# Question 2:

What possible I2C addresses can be used by the OPT3001 Ambient Light Sensor? In a table, list the addresses in hexadecimal format and provide each pin connection. Refer to the OPT3001 Datasheet in the Serial Bus Address section (7.3.4.1).

ANSWER: 

0x44	Pin: GND

0x45	Pin: VDD

0x46	Pin: SDA

0x47	Pin: SCL

# Question 3:

What is a struct in C? What can it be used for? Provide an example of using a struct by writing a short program that defines a struct with two int members. Initialize the members of the struct with any values of your choice and print their values

A struct or structure in C is a user-defined data type that essentially groups variables that the user creates under that one struct name. It helps for clean data management in the script by.

Code Example:

struct Example 
{

	int age;
	int time;
};

int main()
{

	struct Example values = { 19, 13 };
	printf("John is %d years old at %d military time.\n", values.age, values.time);
}


# Overview
The TI-RSLK MAX that utilizes the MSP432 microcontroller is now integrated with a OPT3001 ambient light sensor. Using the measured light intensity in LUX and displaying it on a terminal, a system was designed to increase motor speed gradually to represent different light levels beyond their value. This process utilizes I2C transactions to handle communication between the sensor and controller. The robot will move according to the light levels via I2C communication.

# Components Used
- USB-A to Micro-USB Cable (1)
- Flashlight (1)
- MSP432 LaunchPad and TI-RSLK MAX Chassis (1)
- BP-BASSENSORSMKII BoosterPack (1)
- Oscilloscope Probes (3)

# Analysis and Results
<img width="167" height="359" alt="Code_Output" src="https://github.com/user-attachments/assets/a0395388-4a82-4be7-b2b0-18a5fbdc1b4a" />

<img width="344" height="213" alt="Controller_1_Block" src="https://github.com/user-attachments/assets/41db2fbb-9294-48a0-9542-cdf7054483d7" />

The robot moves accordingly by intervals of 10% for the duty cycle until 70% since we deemed that 70% would be max in lab. The robot will calculate the pwm values using lux where 10,000-19,999 will be 10%, 20,000-29,999 20%, etc. The car will move properly under testing and responds correctly when reading the lux values from the terminal. Image above represents the lux outputting on a terminal for evidence of connection. 

# Known Issues or Limitations
The only limitation that exists is my light source was only my phone light so it was hard to follow the sensor and apply a certain degree of light. With an actual flashlight, it responds a lot better. 

# References
- MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual
- MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide
- TI OPT3001 Ambient Light Sensor (ALS) Datasheet

# Post-Lab Questions

# Question 1
If you increase the pull-up resistors, then the rising edges of SCL and SDA will look more rounded. The time constant increases hence why you get a more rounded edge.

# Question 2
Everything is connected through the same two lines so everything is routed together. Each peripheral has a specific address assigned to it so if that address is read then the proper device will respond.

# Question 3
Advantages:
- Minimal Hardware (2 data lines)
- Bidirectional
- Supports multiple peripherals

Disadvantages:
- Slower than other protocols like SPI
- Need to use pull-up resistors
- Potential addressing conflicts

# Question 4
I recorded about 303 kHz for the SCL frequency. It's lower than the expected 400 kHz but that most likely is due to the PUR that is enabled for I2C. The waveforms also took a toll as well from them as they didn't appear as square waves but heavily sloped signals.
