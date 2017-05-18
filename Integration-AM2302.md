Integration of the AM2302 sensor.  Also may be referred to as a DHT22.

# Arduino
There is a great [hookup guide](https://learn.adafruit.com/dht?view=all) at adafruit for this sensor.  NOTE: This sensor will use one digital pin.
## Hookup (temporary)
With the product facing you (see photos in hookup guide above), the pins from left to right are:
* P1: VCC
* P2: Data out
* P3: This pin is not used
* P4: Ground
```
Arduino Mega 2560
5V : to P1(VCC)
GND: to P4(Ground)
D3x: to P2(Data out)

NOTE: Do not forget the 10k ohm pull up resistor between the selected digital pin and VCC.
```