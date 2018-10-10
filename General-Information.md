# General project information

### This is the device: [Winsen ZH03B vendor page](https://www.winsen-sensor.com/products/pm25-detection-module/zh03b-particle.html)

### This is a document on testing Particle Detector performance that includes the "A" version of this sensor:

[Aerosol Chamber Characterization for Commercial Particulate Matter (PM) Sensor Evaluation
](http://www.aaqr.org/files/article/6748/AAQR-17-12-AC3-0611_proof.pdf)

The "B" version has improved linearity.

  The sensor starts up in a auto-sample mode that outputs a sample every few seconds.  In this mode the sensor consumes its nominal current (~100mA )and runs the fan continuously. The simple version of the driver simply reads the binary stream and prints out the detected values as they arrive. The vendor refers to this behavior as "Initiative Upload" mode.  To obtain the ~20mA sleeping current, a more sophisticated driver is necessary that can set the "Q&A" interactive mode and control sensor sleep modes.


   A CP2102 USB adapter was used to provide the serial port interface and power supply for the sensor:
[CP2102 datasheet](https://www.silabs.com/products/interface/usb-bridges/classic-usb-bridges/device.cp2102)


<a href="https://www.circuitlab.com/circuit/62rv677eme4z/winsen_zh03b/"><img src="https://www.circuitlab.com/circuit/62rv677eme4z/screenshot/540x405/"/></a>

    Communication protocol
    Serial port baudrate: 9600; Parity: None; Stop Bits: 1; packet length is fixed at 32 bytes.

    Start Character 1	0x42(fixed bit)
    Start Character 2	0x4d(fixed bit)
    Frame Length 16-byte	Frame Length = 2*9+2 (data+check bit)
    Data 1, 16-byte	concentration of PM1.0, ug/m3
    Data 2, 16-byte	concentration of PM2.5, ug/m3
    Data 3, 16-byte	concentration of PM10.0, ug/m3
    Data 4, 16-byte	Internal test data
    Data 5, 16-byte	Internal test data
    Data 6, 16-byte	Internal test data
    Data 7, 16-byte	the number of particulate of diameter above 0.3um in 0.1 liters of air
    Data 8, 16-byte	the number of particulate of diameter above 0.5um in 0.1 liters of air
    Data 9, 16-byte	the number of particulate of diameter above 1.0um in 0.1 liters of air
    Data 10, 16-byte	the number of particulate of diameter above 2.5um in 0.1 liters of air
    Data 11, 16-byte	the number of particulate of diameter above 5.0um in 0.1 liters of air
    Data 12, 16-byte	the number of particulate of diameter above 10.0um in 0.1 liters of air
    Data 13, 16-byte	Internal test data
    Check Bit for Data Sum, 16-byte	Check Bit = Start Character 1 + Start Character 2 + ...all data
