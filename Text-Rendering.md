## Built-in Fonts
* ***Droid Sans Fallback:***
* Droid Sans Fallback 11x12
* Droid Sans Fallback 16x17
* Droid Sans Fallback 25x25
  
* ***Droid Sans Mono:***
* Droid Sans Mono 7x12
* Droid Sans Mono 13x21
* Droid Sans Mono 17x30
  
* ***Liberation Mono:***
* Liberation Mono 8x11
* Liberation Mono 13x20
* Liberation Mono 17x27
  
## Text Anchors:
* ***TextAnchor_East*** 
* ***TextAnchor_West*** 
* ***TextAnchor_North*** 
* ***TextAnchor_South***
* ***TextAnchor_NorthEast***
* ***TextAnchor_NorthWest***
* ***TextAnchor_SouthEast***
* ***TextAnchor_SouthWest***
* ***TextAnchor_Center***
  
Rather than write a description for each one of these, just imagine a compass on top of your display.  
For example, text with TextAnchor_SouthEast will be drawn in the bottom right of the screen.
  
### SSD1306_FontForceProportional:
```void SSD1306_FontForceProportional( struct SSD1306_Device* Display, bool Force )```
  
Forces the current font to be rendered as proportional even if it's defined as monospace.   
No effect if the font is already proportional.  
#### Parameters:
1. Pointer to display handle
2. True to force proportional font rendering
  
### SSD1306_FontForceMonospace:
```void SSD1306_FontForceMonospace( struct SSD1306_Device* Display, bool Force )```
  
Forces a proportional font to be rendered as if it was monospace.  
No effect if the font is already monospace.  
***Note:*** This looks weird in my opinion but eh, someone might use it :)  
#### Parameters:
1. Pointer to display handle
2. True to force monospace font rendering
  
### SSD1306_FontGetWidth:
```int SSD1306_FontGetWidth( struct SSD1306_Device* Display )```
  
For monospace fonts this returns the width of every character, for proportional fonts this returns the width of the widest character.  
#### Parameters:
1. Pointer to display handle
  
### SSD1306_FontGetHeight:
```int SSD1306_FontGetHeight( struct SSD1306_Device* Display )```
  
Returns the height of the current font, it is the same for all characters.  
#### Parameters:
1. Pointer to display handle
  
#### SSD1306_FontGetCharWidth:
```int SSD1306_FontGetCharWidth( struct SSD1306_Device* Display, char Character )```
  
Returns the width in pixels of character (Character) in the current font.  
#### Parameters:
1. Pointer to display handle
2. Character to get the width of  
#### Returns:
Width of the given character (Character).  
***Note:*** Can return 0 if (Character) does not exist in the font or a font was not set.
