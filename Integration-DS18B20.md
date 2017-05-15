# Integration of the DS18B20 sensor
[Reference](https://www.adafruit.com/product/381)
## Discovery
The sensor has 64-bit ID burned in at the factory to differentiate them.  So we need to temporarily hook them up to discover the ID for use later. 
### Hookup (temporary)
Wire colors may vary, check documentation.  [Hookup diagram](https://create.arduino.cc/projecthub/TheGadgetBoy/ds18b20-digital-temperature-sensor-and-arduino-9cc806) can be found on Step 4 of this example.   In general:
* Blue/Black -> Ground
* Yellow/White -> DATA
* Red -> VCC (5V or 3V3)

There is a 4.7k ohm resistor tied between DATA and the VCC line.

```
Arduino Mega 2560
D30: Yellow (DATA)
GND: Black (GND)
5V : Red (VCC/5V)
```

With the Dallas Temperature Control Library, there is a sketch called oneWireSearch.ino that may help identify devices.  The sketch loops over a small block of digital pins.  I commented out the loop and told the program just to scan digital pin 30.
```
findDevices(30);
```
Compile, upload and open the serial monitor.   If all goes well you should see a similar response:
```
// Start oneWireSearch.ino 
//

uint8_t pin30[][8] = {
  { 0x28, 0xFF, 0xC6, 0xB2, 0x61, 0x15, 0x03, 0x9F  },
};
// nr devices found: 1

//
// End oneWireSearch.ino 
//
```
# Sampling

# Notes
It took me a while to locate a 4.7k ohm resistor.  It was fortunate I had stopped at Radio Shack a while ago before they closed down.  I happened to pick up an assorted resistor pack.  See final project code for actual location of DATA pin.