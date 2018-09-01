Welcome to the Winsen_ZH03B Python project wiki!

 This is the device:
[Winsen ZH03B vendor page](https://www.winsen-sensor.com/products/pm25-detection-module/zh03b-particle.html)


  This is a detailed document on testing Particle Detector performance:
[Performance testing Particle Detectors](http://www.aaqr.org/files/article/6748/AAQR-17-12-AC3-0611_proof.pdf)

  The sensor starts up in a auto-sample mode that outputs a sample every few seconds.  In this mode the sensor consumes its nominal current (~120mA )and runs the fan continuously. The simple version of the driver simply reads the binary stream and prints out the detected values as they arrive. The vendor refers to this behavior as "Initiative Upload" mode.  To obtain the ~10mA sleeping current, a more sophisticated driver is necessary that can set the "Q&A" interactive mode and control sensor sleep modes.


   A CP2102 USB adapter was used to provide the serial port interface and power supply for the sensor:
[CP2102 datasheet](https://www.silabs.com/products/interface/usb-bridges/classic-usb-bridges/device.cp2102)


![USB adapter to ZH03B connections](https://www.circuitlab.com/circuit/62rv677eme4z/winsen_zh03b/)

<a href="https://www.circuitlab.com/circuit/62rv677eme4z/winsen_zh03b/"><img src="https://www.circuitlab.com/circuit/62rv677eme4z/screenshot/540x405/"/></a>