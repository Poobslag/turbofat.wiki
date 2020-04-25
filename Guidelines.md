# Code style

Code follows the [GDScript style guide](https://docs.godotengine.org/en/latest/getting_started/scripting/gdscript/gdscript_styleguide.html) and [GDQuest best practices](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/).

A [delinter shell script](https://github.com/Poobslag/turbofat/blob/master/src/delint.sh) is included in the project. This should be run periodically to catch code which deviates from these guidelines.

## Standard guidelines

### Code order

```
01. tool
02. class_name
03. extends
04. # docstring
```
```
05. signals
06. enums
07. constants
08. exported variables
09. public variables
10. private variables
11. onready variables
```
```
12. optional built-in virtual _init method
13. built-in virtual _ready method
14. remaining built-in virtual methods
15. public methods
16. private methods
17. private signal receiver methods
```

## Project-specific guidelines

Comments and code should wrap at 120 lines.

### Comments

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

All public classes, fields and functions with a non-trivial description should be documented. A 'trivial description' is one which can be discerned from the field's name or context. For example, a `Score.add_score(score_delta: int)` function would not warrant a comment.

# Glossary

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