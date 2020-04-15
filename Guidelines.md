# Code style

Code follows the [GDQuest best practices](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/).

Comments and code should wrap at 120 lines.

## Method comments

Method comments should follow this style:

```
"""
Here is an example description. The description should wrap if it is more than 120 characters long. This comment is
long enough to wrap, so it is wrapped at 120 characters.

Parameters:
	`param_foo`: Description of parameter foo, indented with a single tab.

	`param_bar`: Description of parameter bar. The description should wrap to a newline prefixed with two tabs
		if it is more than 120 characters long. This line is long enough to wrap, so it is wrapped at 120
		characters.
"""
```

It's not necessary to document methods, parameters or return values if their value is obvious.

## Glossary

Here's a glossary of terms used within the code. When editing code, try to use consistent terms like "arrange two pieces into a box" instead of "arrange two blocks into a food item", or "whenever the player sees" instead of "whenever you see"

**box:** a 3x3, 3x4 or 3x5 rectangle built from intact pieces.

**block:** a solid element occupying one cell of the playfield.

**cake box:** a 4x3 or 5x3 rectangle built from either three pentominos or three quadrominos. Also 'rainbow cake' or 'rainbow box'.

**cell:** a unit square within the playfield.

**line:** a horizontal row of blocks.

**piece:** a set of blocks that moves as a unit. 

**player:** the person playing the game.

**playfield:** the grid of cells into which pieces are placed. 

**snack box:** a 3x3 square built from a pentomino and a quadromino.