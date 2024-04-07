# Overview
TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.
## Goals:
## Motivation:
## Block Diagram:
![Smart Multi-Purpose Temperature Monitoring System](https://github.com/cu-ecen-aeld/final-project-ishassharmaa/assets/123535278/a7df809a-8d4c-4fd9-9260-c8b7c94fa88c)

# Target Build System
This project uses the Buildroot build system. 

# Hardware Platform
Microcontroller: 2 Raspberry Pi 3 Model B boards will be used.
Sensor:   MLX90641 Temperature sensor       
Actuator: HD44780 16 x 2 LCD       
(The boards were borrowed from the department whereas we sourced the sensor and LCD.) 

# Open Source Projects Used
TBD: Mention any open-source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.
* [MLX90641 Temperature sensor](https://www.melexis.com/en/product/MLX90614/Digital-Plug-Play-Infrared-Thermometer-TO-Can).
* [HD44780 16 x 2 LCD](https://cdn-shop.adafruit.com/datasheets/HD44780.pdf).
* [Raspberry Pi help](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints).

# Previously Discussed Content
* Referencing Buildroot build as used in assignment 4.
* Referencing Socket Implementation as done for assignment 5. 

# New Content
* I2C interface
* LCD interface
* Developing Kernel Image with Raspberry Pi
* Socket Server + Client Implementation

# Shared Material
Not Applicable.

# Source Code Organization
Raspberry Pi Buildroot Server and temperature sensor implementation will be hosted [here](https://github.com/cu-ecen-aeld/final-project-SrirajVemparala).

Raspberry Pi Buildroot Client and LCD implementation will be hosted [here](https://github.com/cu-ecen-aeld/final-project-ishassharmaa.git).

# Group Overview
This project will be done as a team. 
> Isha Sharma (issh2124@colorado.edu):
* Raspberry Pi 3B image buildup
* Buildroot Client development
* LCD interface development

> Sriraj Vemparala (Raghu.vemparala@colorado.edu):
* Raspberry Pi 3B image buildup
* Buildroot Server development
* Temperature interface development

# Team project members:
Isha Sharma and Sriraj Vemparala.

# Schedule Page
The link to the Project Schedule can be found here : [Project Schedule](https://github.com/cu-ecen-aeld/final-project-ishassharmaa/wiki/Project-Schedule)

