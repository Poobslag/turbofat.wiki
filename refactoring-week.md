Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

 * [Godot #35084](https://github.com/godotengine/godot/issues/35084) was [cherry-picked into Godot 3.3.4](https://github.com/godotengine/godot/pull/52493#issuecomment-929879580) and released in October 2021. We can get rid of our signal reordering delint script, and reorder all of our signals one last time.
  * FrameOverworldObstacle has a few variants (OverworldObstacle) which reference $Sprite in different ways. These should follow our convention of assigning $Sprite to a field.
  * CareerCutsceneLibrary methods are out of order (public/private)
  * OverworldExit is currently an Area2D with a sprite, and it has some vestigal `_player_overlapping` `player_exiting` fields. It should just be a sprite with an animationplayer. (Make sure not to break Poki Desert's 'face the exit' logic.)
  * Some places in es.po and en.po still reference `#sensei#`, and probably have a lot of other outdated dialog too. We should prune this.
  * ObstacleSpawner is a Node2D but should be a Sprite.
  * Now that ChatUi relies on an OverworldUi instance, the ChatUiDemo got really ugly. Can we refactor this in some way, so that ChatUiDemo doesn't need to explicitly set the ChatUi visible, and doesn't need to have an OverworldUi?
  * Move generic "crowd sprite" out of poki desert. This includes the scripts, sprites and scenes. The only logic that should really stay in Poki Desert is the logic for facing towards the Poki Desert entrance.
  * Some scenes like the TurboFatEnvironment scene still have 'player' and 'sensei' spawns; I don't think we need these anymore.
  * The Chatscript wiki page has a list of moods; it should also have a list of locations
  * A lot of puzzle code like RestaurantView uses the `creature_index: int = -1` convention where a value of -1 means the current customer. This isn't obvious; I thought it might mean a random customer. Add code comments for this.
  * RestaurantView.scroll_to_new_creature does not need a parameter, nobody uses it.
  * ObstacleSpawner's comment should read 'Spawns the obstacle and removes...', not 'remove'
  * Some places call 'queue.push_back' and others call 'queue.append' -- intuitively I think 'append' makes more sense, since we should only be appending to the end of a queue. Pushing makes more sense for a stack. It avoids accidental calls to 'queue.push_front'.
  * UndecoratedTurboFatEnvironment and TurboFatEnvironment use two copies of the same spawn points, resulting in bugs such as [#1924](https://github.com/Poobslag/turbofat/issues/1924). They should both share the same spawn points scene.
  * `fix-creatures-button.gd` (and possibly similar scripts) have some repetitive `output_label.text += "\n"` code. OutputLabel should just have a method to append a new item.
  * ChatscriptParser refers to 'character_name' instead of 'character_id'
  * localizables-extracted.py has a lot of duplicate entries. Maybe we can prune these to keep the file a little smaller.
  * `? in range(PuzzleTileMap.ROW_COUNT)` and `? in range(PuzzleTileMap.COL_COUNT)` statements should be consistent with whether they use x/y or row/col. Most places use x/y.
  * Instead of SquishFx needing a reference to its parent, it could have a TileMap path. This would also possibly avoid a circular reference.
  * Are the 'GoopMain' and 'GoopGutter' nodes used anywhere? I couldn't find any references.
  * HoldPieceDisplays should be its own separate `.tscn` file instead of being lumped into `Puzzle.tscn`.
  * The Utils comment 'the input arrays are not modified, this code is adapted from commons collections' is noisy and unnecessary. Plus, Java Commons Collections has changed so much that the code doesn't resemble our code anymore.
  * 'fields/variables missing type hint' script in delint.sh should esceape the periods, and should be alphabetized
  * PuzzleDemo's keys should be sorted in some order
  * 'leaf poof' logic could use a tune-up -- there is an edge case where it will spawn 8 poofs in a 7 veg row, causing two leaves to spawn in the same cell. Additionally, there is an unnecessary amount of logic in the listener method. These improvements could also be applied to the new 'star poof' logic
  * Tween.interpolate_property() defaults to the node's current property if a value of 'null' is specified. We can use this to eliminate some redundant code.
  * Reorder 'moles/carrots/onions' wherever it makes sense. Alphabetize them. This includes `puzzle.gd` and other places.
  * Move all 'onion' assets into the critter folder -- some of the sky assets are mixed in with the regular puzzle assets
  * Reorder MusicPlayer fields; 'all_bgms' field is out of order
  * Onion ghost piece shadow map has copy/paste code and is maybe unnecessary.
  * The `piece_written` phase condition starts with 0, but the `line_cleared` phase condition starts with 1. We should be consistent.