# Supporting Code/References

The Midterm.ino file represents code used by the Master Arduino
The Midterm2.ino file represents code used by the Slave Arduino

## Included Modules
Modules that were included with the Arduino starter kit are all supported by built in libraries and public domain examples online. Sample code from these resources were used to implement the use of the display, though modifications were obviously made to use information other than basic strings.

## IR Flame Detector
The IR flame detector does not require the use of any library functions to operate - it is dependent on a voltage value returned by the device.

## TX/RX 433 MHz Module
As mentioned in the Part Information page, the RadioHead.h library was used to interact with the device. This is an open source library often used in interfacing with cheap wireless communication devices.

The basic examples that can be found online for each of these models was modified and combined to effectively implement a remote monitoring system for temperature and imminent flames.

### Linked Libraries:
* [RadioHead Library](http://www.airspayce.com/mikem/arduino/RadioHead/)
* [433 MHz TX/RX Module](https://www.instructables.com/id/RF-315433-MHz-Transmitter-receiver-Module-and-Ardu/) - Does not reference the correct library (deprecated)
* https://www.instructables.com/id/Arduino-Modules-Flame-Sensor/
* [433 MHz TX/RX Module Internal Circuitry](https://circuitdigest.com/electronic-circuits/rf-transmitter-and-receiver-circuit-diagram)