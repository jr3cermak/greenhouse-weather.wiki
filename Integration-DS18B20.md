# Integration of the DS18B20 sensor
[Reference](https://www.adafruit.com/product/381)
# Arduino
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
Use the Single.ino sketch to test out reading temperatures from the sensor.  Looking into the library, the default bit resolution is 9.  This can be changed anywhere from 9 to 12.   Again, change the digital pin location to D30.  The address assignment has to be done at allocation.

```
// arrays to hold device address
DeviceAddress insideThermometer = { 0x28, 0xFF, 0xC6, 0xB2, 0x61, 0x15, 0x03, 0x9F };
```

# Output
I changed the resolution to 12 bits.  I also added a delay(3000); to the code.

To change the requested resolution, edit the call in setup():
```
  // set the resolution to 12 bit (Each Dallas/Maxim device is capable of several different resolutions)
  // The default in the library seems to be 9.  TemperatureC will change by increments of 0.5 degrees.
  sensors.setResolution(insideThermometer, 12);
```

Serial output:
```
Dallas Temperature IC Control Library Demo
Locating devices...Found 1 devices.
Parasite power is: OFF
Device 0 Address: 28FFC6B26115039F
Device 0 Resolution: 12
Requesting temperatures...DONE
Temp C: 26.81 Temp F: 80.26
Requesting temperatures...DONE
Temp C: 26.81 Temp F: 80.26
Requesting temperatures...DONE
Temp C: 26.87 Temp F: 80.37
Requesting temperatures...DONE
Temp C: 26.94 Temp F: 80.49
Requesting temperatures...DONE
Temp C: 27.00 Temp F: 80.60
```
# Error codes
If you obtain negative numbers, then the device is not working.
```
// Error Codes
#define DEVICE_DISCONNECTED_C -127
#define DEVICE_DISCONNECTED_F -196.6
#define DEVICE_DISCONNECTED_RAW -7040
```
# Notes
It took me a while to locate a 4.7k ohm resistor.  It was fortunate that I had stopped at Radio Shack.  I picked up an assorted resistor pack.  See final project code for actual location of DATA pin.