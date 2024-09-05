# Table of Contents

[Overview](https://github.com/RLH-2110/gbCalc/wiki/grapicsROM.asm#overview)  
[Tile Data](https://github.com/RLH-2110/gbCalc/wiki/grapicsROM.asm#tile-data)  
[Tilemap Data](https://github.com/RLH-2110/gbCalc/wiki/grapicsROM.asm#tilemap-data)  
[Object data](https://github.com/RLH-2110/gbCalc/wiki/grapicsROM.asm#object-data)  

# Overview

This file just contains all the graphics data that will be copied into video RAM on initialisation in [main.asm](https://github.com/RLH-2110/gbCalc/wiki/main.asm#entry-point)  

There are 3 different types of data in this file (the links lead to **pan docs**)  
[Tile Data](https://gbdev.io/pandocs/Tile_Data.html)  
[Tilemap Data](https://gbdev.io/pandocs/Tile_Maps.html)  
[Object data](https://gbdev.io/pandocs/OAM.html) (Not Used here)   


# Tile Data

Here is an example of how tiles are stored
```
Tiles::
; empty		: $00
dw `00000000
dw `00000000
dw `00000000
dw `00000000

dw `00000000
dw `00000000
dw `00000000
dw `00000000
```

I quote [gbdev.io](https://rgbds.gbdev.io/docs/v0.4.2/rgbasm.5) for an explanation
> The last one, Gameboy graphics, is quite interesting and useful. After the backtick, 8 digits between 0 and 3 are expected, corresponding to pixel values. The resulting value is the two bytes of tile data that would produce that row of pixels. For example, ‘`01012323’ is equivalent to ‘$0F55’.

You can read more at [Pan docs](https://gbdev.io/pandocs/Tile_Data.html)

Here are all the stored tiles in order.
[Empty Tile]  0  1  2  3  4  5  6  7  8  9  C  +  -  *  /  %  =  [Upper selector]  [Lower selector]  E  


# Tilemap Data

This is just the initial screen Data, Each byte is a tile. [More info](https://gbdev.io/pandocs/Tile_Maps.html)
```
Tilemap::

db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $12, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $0C, $01, $01, $01, $01, $01, $00, $0C, $00, $0C, $01, $01, $01, $01, $01, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $13, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $11, $00, $01, $01, $01, $01, $01, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
db $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, $00, 0,0,0,0,0,0,0,0,0,0,0,0
TilemapEnd::
```
here is what it looks like when loaded:  
![Screenshot 2024-09-02 113624](https://github.com/user-attachments/assets/ac14b9f4-cc3f-4d39-8c49-71e4cd6c3801)



# Object data

```
Objects::
ObjectsEnd::
```
This is empty, since we don't use objects, but they are still copied into VRAM if some were to be added. See [main.asm](https://github.com/RLH-2110/gbCalc/wiki/main.asm#entry-point) 