# Integration of the YL-69 moisture sensor
# Arduino
## Hookup (temporary)
There is very good [hookup guide](https://randomnerdtutorials.com/guide-for-soil-moisture-sensor-yl-69-or-hl-69-with-the-arduino/) for this sensor.

There is a digital output that is on/off.  The threshold is configured by the onboard potentiometer.   We use the analog input for the greenhouse project.
```
Arduino Mega 2560
A15: A0 of moisture sensor
GND: GND of moisture sensor
5V : VCC of moisture sensor 
```
## Code
* [YL69Demo.ino](https://github.com/jr3cermak/greenhouse-weather/blob/master/Arduino/YL69Demo.ino)

## Output
```
TL-69 Analog Soil Mosture Reading Demo
Soil moisture raw value: 1023
Soil moisture raw value: 1007
Soil moisture raw value: 990
Soil moisture raw value: 1023
```

## Notes
This sensor has two leds on the board.  One led is power.  One led turns on when the threshold is reached.  The sensor values could be calibrated against another sensor such as the SHT10 temperature/moisture sensor.  An interesting [research paper](https://www.researchgate.net/publication/306323891_DESIGN_AND_CALIBRATION_OF_SEMI-AUTOMATED_IRRIGATION_SYSTEM_BASED_ON_SOIL_MOISTURE_SENSOR) made a stab at calibration of values.   Readings may vary by soil type. 