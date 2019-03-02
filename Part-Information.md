# Part Information

## Background Information
### 16X2 LCD Display
![](https://github.com/demusjc/EC387-Midterm/blob/master/LCD.PNG?raw=true)

The LCD Display comes included with the standard Arduino Uno Starter Kit. This module is manipulated by manipulating data contained within its register. This module must be compatible with the Hitachi HD44780 Driver for the Arduino built-in libraries to interface with it.

The contents of the register are manipulated using 4 data pins (11-14), an enable pin (6), and an RS pin (4). The remaining pins are responsible for powering the display backlight and the on screen character pixels or are not used this implementation.

As mentioned in the Overview, this display outputs either the temperature read by the slave Arduino or fire warnings depending on the message received by the Master Arduino. The temperature is always displayed in Fahrenheit (Displaying the F suffix as appropriate).

### 433 MHz TX/RX Module
![](https://github.com/demusjc/EC387-Midterm/blob/master/TX_RX.jpg?raw=true)

**Internal Circuitry**

Receiver:

![Receiver](https://github.com/demusjc/ECE387-Midterm/blob/master/RF-remote-receiver-circuit-diagram.png?raw=true)

Transmitter:

![Transmitter](https://github.com/demusjc/ECE387-Midterm/blob/master/RF-remote-transmitter-circuit-diagram.png?raw=true)

The wireless TX/RX modules transmit information over the 433 MHz wireless band. The effectiveness of the range is not very consistent between each produced set of modules, with some users online reporting that effective transmission is lost after only 5ft with others attaining more success. Allegedly, some modules are capable of up to 90m of range, though this requires a very slow transmission rate to maintain a stable connection and is subject to environmental factors. Out of line of sight, transmission is poor if not negated entirely. Determining effective range is further complicated by the module's reliance on a wire to be used as an antennae. The use of a wire will, to a degree, improve performance.

These modules transmit using the ASK protocol (Amplitude Shift Keying). This system transmits indiscriminately to all devices within range with no retransmit or acknowledgement of transmission, but uses 4-6 bit encoding as default. Each module has one dedicated 5V pin and one GND pin as well as one DATA pin (Diagrams may include additional pins in depiction of module).

The RadioHead open source library supports many inexpensive transmission devices including these modules. Thus, functions from this library were used to send information between the master and slave devices. For this implementation, char[] arrays were communicated between modules to transmit temperature or warning messages.

### IR Flame Detector
![](https://github.com/demusjc/EC387-Midterm/blob/master/IR.jpg?raw=true)

The IR flame detector monitors the IR band (760nm ~ 1100nm) within a distance of approximately 3 feet for a flame source emitting heat in this spectrum. Within this distance it can detect the relative intensity of the flame to determine how close it is. In this implementation, the 3 foot distance is divided equally into a "Close" range of 0-1.5 ft and a "Distant" range of 1.5-3 ft.

The module has four pins: 5V, GND, and an Analog and Digital Output Pin. The presence of a flame can be communicated in either analog or digital readings (analog in this interpretation). An LED on the device indicates if it has determined a flame to exist or not. There is also a sensitivity adjustment setting on the device.

### Piezo Buzzer
![](https://github.com/demusjc/EC387-Midterm/blob/master/Piezo.PNG?raw=true)

This is the same simple Piezo buzzer included with the Arduino starter kit. It is controlled using default Arduino libraries to output tones.

The module requires only power and GND pin connections (must include a current limiting resistor).

### TMP Sensor
![](https://github.com/demusjc/EC387-Midterm/blob/master/TMP.jpg?raw=true)

The temperature sensor is the default sensor included in the Arduino starter kit. This sensor houses a material with temperature-resistant properties. The voltage reading from the DATA output pin of the device corresponds to the voltage across the temperature sensitive resistive material. This voltage reading has a simple conversion algorithm for interpreting the temperature in C or F. Readings can frequently switch within 1 degree F when idle, so accuracy is somewhat limited to +/- 1 Degree F.