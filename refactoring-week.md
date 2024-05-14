Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* wallpaper-border.shader's header comment is below `shader_type` where most shader's header comments are above `shader_type`.
* `chatscript-table-demo.gd` documents a dictionary key as `(Creatures.Mood)` in contrast with other places which say `(int) Enum from Creature.Mood`