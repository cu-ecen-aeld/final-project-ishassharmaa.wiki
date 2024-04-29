# Overview
In today's healthcare and industrial sectors, non-invasive temperature measurement stands as a cornerstone for ensuring safety and efficiency. This project; Smart Multi-Purpose Temperature Monitoring System; aims to pioneer a robust system for temperature measurement and monitoring, addressing critical needs within hospitals and industries alike. 

The primary objective of this endeavor is to engineer a sustainable solution capable of accurate temperature measurement and seamless data monitoring. By harnessing the power of socket communication, the project seeks to efficiently collect data from multiple sources, aggregating it within a centralized client for comprehensive analysis and actionable insights.

## Goals:
1. Build a custom Linux Image using Buildroot for the server.
2. Build a custom Linux image using Buildroot for the client.
3. Using I2C protocol Interface MLX90614 temperature sensor.
4. Implement TCP-based socket communication for data transfer.
5. Interface 16x2 LCD to display sensor value.

## Motivation:
The motivation behind this project is to understand and develop the build root build environment on RPi. Learn and understand the challenges of developing I2C drive configuration and GPIO configuration in the RPI environment.

## Block Diagram:
![Smart Multi-Purpose Temperature Monitoring System](https://github.com/cu-ecen-aeld/final-project-ishassharmaa/assets/123535278/1cf5ae23-d53b-47cb-a0ab-bb29da72d3d5)

## Applications of the Project: 
1. Health Monitoring Systems in Hospitals: In healthcare settings, the ability to monitor temperatures non-invasively holds immense significance. By deploying this solution, hospitals can effortlessly gather user data across various points of care. This data, once collected and stored within the client, serves as a valuable resource for healthcare professionals, enabling them to track patient temperatures accurately and make informed decisions regarding patient care and treatment plans.
2. Industrial Monitoring Systems: In industrial environments, maintaining optimal temperatures is paramount to ensuring both safety and operational efficiency. By integrating this innovative temperature measurement device into industrial monitoring systems, companies can effectively monitor temperatures across diverse settings. From manufacturing floors to storage facilities, this solution provides real-time temperature data, allowing industrial operators to preemptively address any deviations and uphold safety protocols.

# Target Build System
This project uses the Buildroot build system. 

# Hardware Platform
Microcontroller: 2 Raspberry Pi 3 Model B boards will be used.
Sensor:   MLX90641 Temperature sensor       
Actuator: HD44780 16 x 2 LCD       
(The boards were borrowed from the department whereas we sourced the sensor and LCD.) 

# Open Source Projects Used
* [MLX90641 Temperature sensor](https://www.melexis.com/en/product/MLX90614/Digital-Plug-Play-Infrared-Thermometer-TO-Can).
* [HD44780 16 x 2 LCD](https://cdn-shop.adafruit.com/datasheets/HD44780.pdf).
* [Raspberry Pi help](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints).
* [WiringPi](https://github.com/WiringPi/WiringPi)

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

Application code will be hosted [here](https://github.com/SrirajVemparala/AESD_application_code.git).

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
The link to the Project Schedule can be found here : [Project Schedule](https://github.com/users/ishassharmaa/projects/1/views/1)

# Student Demo Videos
Isha's demo video wiki page can be found [here](https://github.com/cu-ecen-aeld/final-project-ishassharmaa/wiki/Isha-Sharma's-Final-Project-Video).

Sriraj's demo video wiki page can be found [here](https://github.com/cu-ecen-aeld/final-project-ishassharmaa/wiki/Sriraj's-DEMO-OF-AESD-PROJECT).