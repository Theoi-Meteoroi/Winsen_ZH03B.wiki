## Welcome to the Winsen_ZH03B wiki!

Laser Dust sensor module is a common type, small size sensor, using laser scattering principle to detect the dust particles in air, with good selectivity and stability. It is easy to use, with serial port output & PWM output. This series of products include ZH03,ZH03A and ZH03B.

[This appears to be a similar sensor, from a different company described here - dfrobot SEN0177](https://www.dfrobot.com/wiki/index.php/PM2.5_laser_dust_sensor_SKU:SEN0177)


# Features
Good consistency, Real time response
Accurate data, Low power consumption
Minus resolution of particle diameter 0.3 μm

# Main Applications
It’s widely used in air purifiers , ventilation systems , portable instrument, air quality monitoring equipment, air conditioner, and smart home equipment.

[Datasheet](https://www.winsen-sensor.com/d/files/air-quality/zh03-series-laser-dust-module-v2_0.pdf)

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


Tested power usage and sampling behavior in Dormant _(sleep)_ mode.

1. If readings are taken while in Dormant (sleep, fan off) mode, readings are not reliable and may be zero. 
2. Power consumption drops to 0.02A with fan OFF.
3. Fan should be enabled before sample request, allow 10 seconds to obtain reliably stable air-stream sample. FanON command results in Q&A mode of operation ( explicit read command required ).  
4. ReadSample return is reliably faster in Q&A mode ( using _QAReadSample()_ function ) since reply is immediate rather than having to wait for stream-mode timing.)

Power consumption in stream-mode:

0.07-0.08A while awaiting a read command (Q&A mode) or in interval between automatic (Streaming) reading output.
0.10A  while sending a reading.
