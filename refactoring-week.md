Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

 * UndecoratedTurboFatEnvironment and TurboFatEnvironment use two copies of the same spawn points, resulting in bugs such as [#1924](https://github.com/Poobslag/turbofat/issues/1924). They should both share the same spawn points scene.
----
 * Onion ghost piece shadow map has copy/paste code and is maybe unnecessary.
----
 * The `piece_written` phase condition starts with 0, but the `line_cleared` phase condition starts with 1. We should be consistent.
 * Now that ChatUi relies on an OverworldUi instance, the ChatUiDemo got really ugly. Can we refactor this in some way, so that ChatUiDemo doesn't need to explicitly set the ChatUi visible, and doesn't need to have an OverworldUi?
----
 * Move generic "crowd sprite" out of poki desert. This includes the scripts, sprites and scenes. The only logic that should really stay in Poki Desert is the logic for facing towards the Poki Desert entrance.
 * HoldPieceDisplays should be its own separate `.tscn` file instead of being lumped into `Puzzle.tscn`.
