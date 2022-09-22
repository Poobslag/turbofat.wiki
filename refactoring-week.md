Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Investigate orphaned nodes in Puzzle.tscn. There are about 150 orphaned nodes upon launching the scene. My best guess is that these are from replacing the restaurant environment scene.

## Incomplete items from previous sprints

  * SceneTransition can be a singleton canvas node as described by TheShaggyDev's YouTube Video
  * Can we replace the clumsy "tilemap corner cover" approach by just cutting our puzzle tile size in half?
  * If we break up Puzzle.tscn and load it last, will it avoid that weird loading hiccup?
