Communication pathways for the various programs and devices

# mcp.py
* Commands -> I2C -> HomeXBee/cmdQ
* I2C -> HomeXBee/dataQ -> returned output/data

# HomeXBee
* Serial/I2C(mcp.py) -> cmdQ
  * Remote command: XBee -> GreenXBee -> cmdQ
  * Local command: dataQ
* dataQ -> I2C(mcp.py)

# GreenXBee
* Serial/XBee -> cmdQ
* cmdQ -> GreenMcp/I2C
* I2C -> dataQ
* dataQ -> XBee

# GreenMcp
* cmdQ -> I2C
  * Perform tasks, return data to dataQ
* dataQ -> I2C/GreenXBee

# GreenSNet
* Sensors and data collection
* I2C slave
