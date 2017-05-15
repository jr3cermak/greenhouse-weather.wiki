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

With the Dallas Temperature Control Library, there is a sketch called oneWireSearch.ino that will help identify devices.  The sketch loops over a small block of digital pins.  I commented that loop out and since we have tied the wire to digital pin 30.
```
findDevices(30);
```
