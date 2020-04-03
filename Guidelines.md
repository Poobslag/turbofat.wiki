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