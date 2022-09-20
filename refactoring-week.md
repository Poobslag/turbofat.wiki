Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * SceneTransition can be a singleton canvas node as described by TheShaggyDev's YouTube Video
  * Can we replace the clumsy "tilemap corner cover" approach by just cutting our puzzle tile size in half?
  * If we break up Puzzle.tscn and load it last, will it avoid that weird loading hiccup?
  * CreatureManager is small and could possibly be merged into something else
----
  * _(new stuff here!)_