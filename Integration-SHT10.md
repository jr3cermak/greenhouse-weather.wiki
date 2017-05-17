Integration of the SHT10 sensor

# Arduino
## Hookup (temporary)
This is an I2C like device but it is NOT an I2C device.  You must use two additional analog pins for this sensor.  SparkFun provides a good [hookup guide](https://learn.sparkfun.com/tutorials/sht15-humidity-and-temperature-sensor-hookup-guide/all) reference with more details on the sensor.  More than one SHTxx sensor can share the Clock data line.

Be careful with the wiring.  This sensor came with four wires: black, green, red and yellow.  If you have a green and black wire, the green is most likely the data line if you do not have also a blue wire.
```
Arduino Mega 2560
A14: green / blue wire (Data)
A13: yellow wire (Clock)
5V : red wire (VCC)
GND: black or green wire (Ground)

NOTE: Do not forget the 4.7k ohm pull up resistor between A14 and VCC.
```
## Code
* Which library to use?
* The [library](https://github.com/practicalarduino/SHT1x) referenced by AdaFruit seems to be a bit old.
* There is a SparkFun [library](https://github.com/sparkfun/SHT15_Breakout/tree/master/Libraries/Arduino) that
has different coefficients for humidity for different versions of the sensor.
* So, which version of the sensor do we have?  Is there a way to tell?  The data sheet says you need to physically look at the chip.  There is no way to query the chip for a version via I2C.  This will leave us with the need to calibrate this sensor for accuracy or develop some relative threshold to determine when to turn the watering system on.
* For initial testing, we will use the SparkFun library.
## Sampling
Slightly modifying the SparkFun SHT15_Basic.ino sketch so it talks to the correct data(A14) and clock data(A13) lines shows a perfectly good sensor.  We wired the ground and power to the GND and 5V(VCC) pins.  If we want to control power to the sensor, I suppose these can be tied to the digital outputs as was shown in the sketch.
```
//Create an instance of the SHT1X sensor
SHT1x sht10(A14, A13);//Data, SCK
```
## Output
```
SHT10 Soil Mosture/Temperature Read Test
 Temp = 78.39F, 25.79C
 Humidity = 31.91%
 Temp = 78.06F, 25.56C
 Humidity = 32.17%
 Temp = 77.94F, 25.48C
 Humidity = 32.37%
 Temp = 77.85F, 25.43C
 Humidity = 32.50%
 Temp = 77.79F, 25.40C
 Humidity = 32.63%
 Temp = 77.77F, 25.38C
 Humidity = 36.34%
 Temp = 77.99F, 25.48C
 Humidity = 53.43%
 Temp = 78.39F, 25.70C
 Humidity = 63.86%
 Temp = 78.84F, 25.94C
 Humidity = 69.71%
 Temp = 79.27F, 26.18C
 Humidity = 73.20%
 Temp = 79.75F, 26.46C
 Humidity = 75.47%
 Temp = 80.24F, 26.74C
 Humidity = 77.01%
 Temp = 80.73F, 27.01C
 Humidity = 77.74%
 Temp = 81.09F, 27.22C
 Humidity = 60.66%
```
## Notes
* The humidity sensor seems to be very sensitive.
* The temperature sensor seems to have a large time constant.  It takes a long time to respond to changes.
* [Operational notes](https://github.com/practicalarduino/SHT1x)
* The domain practicalarduino.com does not seem to exist anymore.
* LESSON LEARNED: If a sensor says it is two wire, this does not mean it is truly I2C compatible.