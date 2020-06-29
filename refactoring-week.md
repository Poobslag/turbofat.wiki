Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

* Can JSON.print replace the 'beautify json' plugin?
* Merge Creature2D and Creature -- or at least revisit where the divide is. Right now there's some cumbersome bugs made worse because things like the FoodLaser and sound effects are behind a viewport.
* Create 'project' directory for all Godot stuff. There should be other stuff, 'secrets', 'license', 'README.md', which is unrelated to the project.
* Some of the `PuzzleTileMap` utility methods can use `get_used_rect` instead of those ROW_COUNT/COL_COUNT constants.
----------------------------------------
* Viewing the creature in the editor needs to be less of a pain in the ass.
* Creature2D should just have a 'chatid'; the chat theme def and creature def should be looked up by that chatid.
* Fix or ignore some of these editor warnings.
* Refactor PieceManager.apply_player_input(); maybe have a 'PieceRotator' node, 'PieceMover' node, 'PieceDropper' node, 'PieceSquisher' node
----------------------------------------
* Export variables should be public throughout the project. This should also be documented in the wiki.
* LeafPoofs has some design improvements over FrostingGlobs, such as not needing a custom 'CELL_SIZE' constant and not depending on Playfield. Refactor FrostingGlobs to use these improvements.
  * (other CELL_SIZE constants too?)
* Fix or ignore more of these editor warnings.
----------------------------------------
* ChatLinePanel/ChatLineLabel both independently store the different chat box sizes. They should somehow share this information rather than duplicating it.
* OverworldTouchButtons and PuzzleTouchButtons have a lot in common. Can probably reuse the scene and a lot of code.
* Avoid hardcoding areas like PLAYFIELD_AREA, GUTTER_AREA for frosting physics
* "piece sweat" and frosting globs both have the concept of 'pick a random point in this cell', maybe that can be pulled into PuzzleTileMap 
* 'SquishMap' or 'StretchMap' has kind of an identity crisis. Is it for squishing or stretching?