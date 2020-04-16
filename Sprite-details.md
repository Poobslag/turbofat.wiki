Sprites are managed using the following tools:

# Paint Tool SAI

Paint Tool SAI is used for painting sprites.

# Clip Studio Paint

Clip Studio Paint is used for painting sprites, as well as animation.

# Aseprite

Aseprite generates the sprite sheets and inserts padding and extrusion.

## Exporting Sprites

When edge artifacts are a consideration, sprites are exported with "extrude" enabled and a spacing of "1". They include 1 pixel of empty padding and one pixel of 'extrusion' where the outermost pixels are duplicated to prevent seaming in tilemaps.

Some seaming is still often visible when large textures do not conform to even powers of 2. For example, a background with a size of 1748x250 had a visible seam along its bottom edge, even though its bottom edge had an alpha component of '0'. Changing its size to 1748x256 removed the seam.

The number of columns is fixed. For customer animations, the number of columns is fixed at 8. For block textures, the number of columns is fixed to sort the blocks into sensible rows.

Most customer sprites can be drawn facing forwards or backwards. When this is a consideration, frame [0] in the sprite sheet should be empty, frame [1] should be forward, and frame [2] should be backward. This allows animations or code to be written more consistently.

Customer sprites are drawn in four colors: black, red, green and blue. Black corresponds to an outline, red corresponds to the character's primary color. Green and blue correspond to other colors, such as the color of their horns or eyes. These colors are recolored during the game using a special shader.

## Importing Sprites

Customer sprites in Aseprite can be imported using the following values:

| field | value |
| - | - |
| x, y | 1, 1 |
| width, height | 1024, 1024 |
| padding | 3, 3 |

## Troubleshooting

Q: My exported sprites have a black border between them, which shows up in the game

A: Ensure Aseprite's color mode is set to 'RGB' when exporting, not to 'indexed'. Indexed sprite sheets have black borders for some reason, instead of transparent borders.