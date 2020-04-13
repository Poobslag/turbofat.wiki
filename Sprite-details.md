Sprites are managed using the following tools:

# Paint Tool SAI

Paint Tool SAI is used for painting sprites.

# Clip Studio Paint

Clip Studio Paint is used for painting sprites, as well as animation.

# Aseprite

Aseprite generates the sprite sheets and inserts padding and extrusion.

## Exporting Sprites

When edge artifacts are a consideration, sprites are exported with "extrude" enabled and a spacing of "1". They include 1 pixel of empty padding and one pixel of 'extrusion' where the outermost pixels are duplicated to prevent seaming in tilemaps.

The number of columns is fixed. For customer animations, the number of columns is fixed at 8. For block textures, the number of columns is fixed to sort the blocks into sensible rows.

## Importing Sprites

Customer sprites in Aseprite can be imported using the following values:

| field | value |
| - | - |
| x, y | 1, 1 |
| width, height | 1024, 1024 |
| padding | 3, 3 |