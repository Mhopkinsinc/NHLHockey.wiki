# NHL Hockey (EA 1991) .map.jim Format Documentation

The `.map.jim` format is a custom binary file format used in EA's NHL Hockey (1991) for the Sega Genesis/Mega Drive to store graphical data including palettes, tile maps, and stamp (tile) data.

## Format Structure

### Header (12 bytes)
```
Offset  Size    Description
0x00    4       Offset to palette data
0x04    4       Offset to map data 
0x08    2       Number of stamps (tiles)
0x0A    2       Reserved/padding
```

### Stamp Data
Located between the header and palette data. Each stamp represents an 8x8 pixel tile using 32 bytes of data.

### Palette Data 
- Located at the offset specified in header
- Contains 64 colors (128 bytes)
- Each color is 16-bit Genesis format: `0000 bbb0 ggg0 rrr0`

### Map Data
```
Offset  Size    Description
0x00    2       Map width
0x02    2       Map height 
0x04    varies  Map tile data (16-bit values)
```

## File Usage

The code references several `.map.jim` files used for different graphical elements:

- `GameSetUp.map.jim` - Game setup screens
- `Title1.map.jim` - Title screen background
- `Title2.map.jim` - Title screen overlay
- `NHLSpin.map.jim` - NHL logo animation
- `Scouting.map.jim` - Scouting report screen
- `Framer.map.jim` - UI frame elements
- `FaceOff.map.jim` - Face-off graphics
- `IceRink.map.jim` - Main rink graphics
- `Refs.map.jim` - Referee graphics
- `BigFont.map.jim` - Large font tileset
- `SmallFont.map.jim` - Small font tileset
- `TeamBlocks.map.jim` - Team logos and graphics
- `Arrows.map.jim` - UI arrow indicators
- `Stanley.map.jim` - Stanley Cup graphics
- `EASN.map.jim` - EA Sports Network graphics

## Loading Process

The engine loads these files into VRAM using the following process:

1. Read header to get offsets and stamp count
2. Load stamp data into VRAM at specified character positions
3. Load palette data into color RAM
4. Process map data to create tile layouts

## Code Example

```assembly
; Load map.jim file
; a0 = map data source
; a1 = map data destination 
; d0 = x position
; d1 = y position
; d2 = width
; d3 = height
; d4 = start char
; d5 = palette/priority flags

dobitmap:
    move    disflags,-(a7)
    bset    #dfng,disflags      ; Disable graphics interrupts
    movem.l d0-d5/a0-a3,-(a7)   ; Save registers

    ; Process palette data
    move.l  #palfadenew,a3      ; Palette fade buffer
    
    ; Process stamp data
    move    (a2)+,d0            ; Get stamp count
    move.l  a2,a0               ; Point to stamp data
    move    d4,d1               ; Start char position
    asl     #4,d0               ; Multiply by 16
    asl     #5,d1               ; Multiply by 32
    bsr     DoDMA               ; Transfer to VRAM

    ; Process map data
    move.l  a1,a2               ; Point to map
    add     #4,a1               ; Skip header
    move    printa,d5           ; Get attributes
    and     #$f800,d5           ; Mask priority/palette
    
    ; Remaining transfer code...
```

## Notes

- The format appears designed for efficient transfer to the Genesis VDP
- Supports multiple palettes through attribute flags
- Maps can use variable width/height configurations
- Tiles are always 8x8 pixels as required by VDP
- The format is optimized for the Genesis's tile-based graphics system
- Each tile can be assigned different palette and priority attributes
- The map data allows for flexible screen layouts and scrolling backgrounds

## Implementation Details

The format is used extensively throughout NHL Hockey for all graphics from UI elements to gameplay sprites. Each map.jim file serves a specific purpose:

### UI Elements
- `BigFont.map.jim` and `SmallFont.map.jim` provide text rendering capabilities
- `Framer.map.jim` contains reusable UI border elements
- `Arrows.map.jim` provides directional indicators

### Gameplay Graphics  
- `IceRink.map.jim` contains the main rink tiles and markings
- `FaceOff.map.jim` provides specialized graphics for face-off sequences
- `Refs.map.jim` contains referee sprites and animations

### Menu Systems
- `GameSetUp.map.jim` handles setup screen layouts
- `Scouting.map.jim` manages the scouting report interface
- Title screens are split between `Title1.map.jim` and `Title2.map.jim`

### Team Assets
- `TeamBlocks.map.jim` contains all team logos and related graphics
- `Stanley.map.jim` provides Stanley Cup ceremony graphics
- `EASN.map.jim` contains EA Sports Network branding elements

## Programming Considerations

When working with .map.jim files, developers should:

1. Always validate header offsets before reading data
2. Ensure VRAM has sufficient space for stamp data
3. Handle palette loading during VBlank to avoid artifacts
4. Consider map dimensions when planning VRAM layout
5. Account for palette and priority bits in tile attributes

The format proved efficient for the Genesis hardware and influenced later EA sports titles on the platform.