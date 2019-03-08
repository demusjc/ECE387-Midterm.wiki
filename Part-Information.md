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

The IR flame detector monitors the IR band (760nm ~ 1100nm) within a distance of approximately 3 feet for a flame source emitting heat in this spectrum (assumes sensor is pointed directly in direction of flame). The original component allowed for analog output, allowing for a more accurate description of how close a flame is; however, this module proved to be dead on arrival. The replacement chip allows only digital output.

The module has three pins: 5V, GND, and a Digital Output Pin. The presence of a flame is communicated via digital logic read from any digital pin. An LED on the device also indicates if it has detected a flame, mirroring the digital output. The original component was capable of outputing analog values to designate in what approximate range a fire was detected (eg. a fire is detected with 1.5 ft vs within 3 ft). Code interpreting an analog readout was commented when implementing the replacement chip. There is also a sensitivity adjustment setting on the device that allows for an accurate reading up to three ft. Further increasing the sensitivity past this point makes the module liable for sensing ambient heat and may output digital HIGH constantly.

### Piezo Buzzer
![](https://github.com/demusjc/EC387-Midterm/blob/master/Piezo.PNG?raw=true)

This is the same simple Piezo buzzer included with the Arduino starter kit. It is controlled using default Arduino libraries to output tones.

The module requires only power and GND pin connections (must include a current limiting resistor).

### TMP Sensor
![](https://github.com/demusjc/EC387-Midterm/blob/master/TMP.jpg?raw=true)

The temperature sensor is the default sensor included in the Arduino starter kit. This sensor houses a material with temperature-resistant properties. The voltage reading from the DATA output pin of the device corresponds to the voltage across the temperature sensitive resistive material. This voltage reading has a simple conversion algorithm for interpreting the temperature in C or F. Readings can frequently switch within 1 degree F when idle, so accuracy is somewhat limited to +/- 1 Degree F.