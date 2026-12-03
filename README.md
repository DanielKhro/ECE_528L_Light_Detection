# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

# Overview
The TI-RSLK MAX that utilizes the MSP432 microcontroller is now integrated with a OPT3001 ambient light sensor. Using the measured light intensity in LUX and displaying it on a terminal, a system was designed to increase motor speed gradually to represent different light levels beyond their value. This process utilizes I2C transactions to handle communication between the sensor and controller. The robot will move according to the light levels via I2C communication.

# Components Used
- USB-A to Micro-USB Cable (1)
- Flashlight (1)
- MSP432 LaunchPad and TI-RSLK MAX Chassis (1)
- BP-BASSENSORSMKII BoosterPack (1)
- Oscilloscope Probes (3)

# Analysis and Results
**Upload Image**

The robot moves accordingly by intervals of 10% for the duty cycle until 70% since we deemed that 70% would be max in lab. The robot will calculate the pwm values using lux where 10,000-19,999 will be 10%, 20,000-29,999 20%, etc. The car will move properly under testing and responds correctly when reading the lux values from the terminal. Image above represents the lux outputting on a terminal for evidence of connection. 

# Known Issues or Limitations
The only limitation that exists is my light source was only my phone light so it was hard to follow the sensor and apply a certain degree of light. With an actual flashlight, it responds a lot better. 

# References
- MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual
- MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide
- TI OPT3001 Ambient Light Sensor (ALS) Datasheet