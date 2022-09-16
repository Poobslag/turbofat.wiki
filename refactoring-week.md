Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Maybe a centralized place for grade colors. Right now the green and yellow grade colors are copy/pasted
  * Combo bursts and spin move bursts should use the same color constants.
  * All 'rotated_cw', 'rotated_180', 'piece_dropped' etc signals should take the piece as a parameter. This would let SpinMoveDetector (and perhaps other places) not need a reference to the PieceManager
  * Extract a common node for Tutorial's level panel and PracticeMenu's level panel
  * Think of a better design for the chapter cheats. Maybe CareerRewinder can be a scene which accepts a cheat code path, and wires up all of the chapter cheats automatically. This would avoid duplication.
  * Instead of hard-coding the rank mode's button colors in code, levels could have an optional button color property
----
  * Make use of new Godot 3.5 tween features
  * SceneTransition can be a singleton canvas node as described by TheShaggyDev's YouTube Video
----
  * Can we replace the clumsy "tilemap corner cover" approach by just cutting our puzzle tile size in half?
  * If we break up Puzzle.tscn and load it last, will it avoid that weird loading hiccup?
  * Reuse 'ui_pressed_dir' in loading screen and player.gd (and maybe other places?)
  * CreatureManager is small and could possibly be merged into something else
