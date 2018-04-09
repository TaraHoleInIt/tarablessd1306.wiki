### SSD1306_SetMuxRatio:
```void SSD1306_SetMuxRatio( struct SSD1306_Device* DeviceHandle, uint8_t Ratio )```
  
Being totally honest I have no idea what this does.  
#### Parameters:
1. Pointer to device handle
2. New value for mux ratio
  
***Note:** Untested outside init  
  
### SSD1306_SetDisplayOffset:
```void SSD1306_SetDisplayOffset( struct SSD1306_Device* DeviceHandle, uint8_t Offset )```
  
***SSD1306 Datasheet page 37:***
>This is a double byte command. The second command specifies the mapping of the display start line to one of
COM0~COM63 (assuming that COM0 is the display start line then the display start line register is equal to 0).
For example, to move the COM16 towards the COM0 direction by 16 lines the 6-bit data in the second byte
should be given as 010000b. To move in the opposite direction by 16 lines the 6-bit data should be given by
64 – 16, so the second byte would be 100000b. The following two tables (Table 10-1, Table 10-2) show the
example of setting the command C0h/C8h and D3h. 
  
#### Parameters:
1. Pointer to device handle
2. New value for display offset
  
***Note:*** Untested outside init
  
### SSD1306_SetDisplayStartLine:
```void SSD1306_SetDisplayStartLine( struct SSD1306_Device* DeviceHandle, int Line )```
  
***SSD1306 Datasheet page 36:***
>This command sets the Display Start Line register to determine starting address of display RAM, by selecting
a value from 0 to 63. With value equal to 0, RAM row 0 is mapped to COM0. With value equal to 1, RAM
row 1 is mapped to COM0 and so on.
  
#### Parameters:
1. Pointer to device handle
2. New value for display start line
  
***Note:*** Untested outside init
