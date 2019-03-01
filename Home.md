# ECE 387 - Spring 2019

## Remote Fire/Temperature Sensor Project - By Justin Demus

![](https://github.com/demusjc/ECE387-Midterm/blob/master/MidtermDiagram1.png?raw=true)

![](https://github.com/demusjc/ECE387-Midterm/blob/master/MidtermDiagram2.png?raw=true)

Utilizes IR Flame Sensor Module, Temperature Sensor, 16X2 LCD Display, 433 MHz TX/RX Modules, Piezo Speaker (Implemented using 2 Arduino Uno Microcontrollers)

### Overview
This project is an application of the aforementioned modules to implement a remote monitored temperature and flame detector. 

One Master Arduino is connected to a 433 MHz receiver (RX) module, accepting temperature data or fire warnings from the transmitter (TX) module. This information is formatted for display on the 16X2 LCD Display module (in Fahrenheit, effectively acting as a thermometer).

One Slave Arduino is connected to the default included temperature sensor module (TMP) as well as an IR based Flame Detector Module. The Flame Detector detects fires using the IR band within a distance of 3 feet to determine if a flame is present (clearly not intended to replace a smoke detector). If a fire is detected within a distance of 1.5 ft --> 3ft, then the fire is determined to be "Distant". If the fire is within 1.5 ft of the sensor, it is determined to be "Close". Should either of these conditions be satisfied, a "Distant" or "Close" string message is transmitted over the 433MHz module to the master to be displayed on the LCD in place of a temperature. Additionally, either of these conditions will also trigger a piezo buzzer to sound at 1000kHz until the fire has disappeared. If no fire is detected, then the voltage output from the temperature module is converted into Fahrenheit and transmitted to the master to be displayed.
