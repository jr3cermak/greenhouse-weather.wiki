Communication pathways for the various programs and devices

# mcp.py
* I2C **Master**
  * RTS line to HomeXBee turning the Master into a bit of a Slave.
* Commands -> I2C -> HomeXBee/cmdQ
* I2C -> HomeXBee/dataQ -> returned output/data
  * RTS line is pulled LOW indicating the Master should grab data from the dataQ

# HomeXBee
* I2C **Slave**
* Serial/I2C(mcp.py) -> cmdQ
  * Remote command: XBee -> GreenXBee -> cmdQ
  * Local command: dataQ
* dataQ -> I2C(mcp.py)

# GreenXBee
* I2C **Slave**
* Serial/XBee -> cmdQ
* cmdQ -> GreenMcp/I2C
* I2C -> dataQ
* dataQ -> XBee

# GreenMcp
* I2C **Master**
  * RTS line to GreenXBee (turns the Master into a Slave)
* I2C -> cmdQ
  * When RTS is pulled LOW, the Master contacts GreenXBee for pending commands
  * Perform tasks, return data to dataQ
* dataQ -> I2C/GreenXBee

# GreenSNet
* I2C **Slave**
* Sensors and data collection

# Security
In the grand scheme of things **GreenMcp** is performing the bulk of command processing and data collection.  We have added a "Private.h" file that is NOT contained in this repository.  You need to create it for your project with the private details to perform various tasks.  A template is provided.

## Private.h
```
#ifndef Private_h
#define Private_h

// Valid access code for command access (change this to meet your needs)
int validAccessCode = 1234;

#endif
```