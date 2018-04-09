### SSD1306_Init_I2C
```bool SSD1306_Init_I2C( struct SSD1306_Device* DeviceHandle, int Width, int Height, int I2CAddress, int ResetPin, WriteCommandProc WriteCommand, WriteDataProc WriteData, ResetProc Reset );```
   
Sets up the device structure using user supplied callbacks for writing commands, data, and resetting the display in hardware.  
***Note:*** See ifaces/default_if_i2c.c for an example on how these are implemented  
#### Parameters:
1. Pointer to object which will be the display device handle
2. Width of display
3. Height of display
3. I2C Address
4. GPIO Number of reset pin ***(Optional: Pass -1 if not using a reset pin)***
5. Callback to a function which will write a command over the i2c bus
6. Callback to a function which will write data over the i2c bus
7. Callback to a function that will reset the device via hardware means
#### Returns:
* True if the device structure was successfully initialized  
  
***Note:*** Because this display is write only we cannot guarantee that the display was ACTUALLY initialized.  
A return value of true just there were no errors during setup of local structures.