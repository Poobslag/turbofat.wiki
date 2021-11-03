Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Fix all `yield(get_tree()` one shot timers. These cause `Resumed function` errors if they are interrupted.
- Maybe 'starseed' can be a parent scene with a star and a seed child sprite. This would let us get rid of the goofy 'base scale' property for animating things.