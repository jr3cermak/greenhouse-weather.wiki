# Documents
A place with pointers to part, manuals, data sheets, tutorials and code referenced for this project.  The vendor shown may be the original producer or just a supplier.
# Parts
A consolidated parts list for this project can be found [here](https://github.com/jr3cermak/greenhouse-weather/wiki/Parts).
## AdaFruit
### [AM2302](https://www.adafruit.com/product/393) or [DHT22](https://www.adafruit.com/product/385)
There is a library and sample sketch provided by adafruit.  Do not forget the 10k ohm resistor to provide a signal pull up from DATA to VCC.
* [Integration](https://github.com/jr3cermak/greenhouse-weather/wiki/Integration-AM2302)
### [DS18B20](https://www.adafruit.com/product/381) waterproof temperature sensor
This requires two libraries.  [OneWire](http://www.pjrc.com/teensy/td_libs_OneWire.html) and [Dallas Temperature Control Library](http://www.milesburton.com/?title=Dallas_Temperature_Control_Library).  Do not forget the 4.7k ohm resistor to provide a signal pull up from DATA to VCC.  
* [Integration](https://github.com/jr3cermak/greenhouse-weather/wiki/Integration-DS18B20) 
### [SHT10](https://www.adafruit.com/product/1298) temperature/moisture sensor
* [Integration](https://github.com/jr3cermak/greenhouse-weather/wiki/Integration-SHT10)
## Arduino
### [Mega 2560](https://www.arduino.cc/en/Main/arduinoBoardMega2560)
## DROK
### DC Voltage Regulator [LM2596](http://www.droking.com/tag/lm2596/)
## Particle
### [Electron](https://store.particle.io/products/electron)
For this project, we have the [Sensor Kit](https://docs.particle.io/datasheets/particle-shields/#electron-sensor-kit) with Electron.  We will use a few sensors from this kit.  Look for the parts elsewhere.
### [Photon](https://store.particle.io/products/photon)
### [Relay Shield](https://store.particle.io/products/relay-shield)
## SparkFun 
### Weather Shield [DEV-12081](https://www.sparkfun.com/products/retired/12081)
For this project, we need to remap some pins to the Arduino Mega 2560.
### XBee 2mW RPSMA - Series 2 (ZigBee Mesh) [WRL-10416](https://www.sparkfun.com/products/10416)
These are setup using the [XBee Explorer USB/WRL-11812](https://www.sparkfun.com/products/11812) and then mounted on a [XBee Shield/WRL-12847](https://www.sparkfun.com/products/12847) for development.
## Unknown vendor
### YL-69
I am not sure where I picked this sensor up.  We will need multiple points in which to sense if the soil needs watering from the drip irrigation system.  
* [Integration](https://github.com/jr3cermak/greenhouse-weather/wiki/Integration-YL-69)