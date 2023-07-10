Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * ProgressBoardSpots calls `remove_child()` without calling `queue_free()` which probably causes some orphans. We should check other `remove_child()` calls in other scripts as well.
  * Order methods in `moles.gd`; `add_moles()` appears after other private methods like `_refresh_playfield_path`
  * `Moles.advance_state()` method should mirror shark's method -- if they have no next state, the mole should just continue its current state. The mole creation step should explicitly add a final 'None' state.
  * `sharks.gd` and `moles.gd` have a lot of copy/paste code for managing a list of critters by cell, detecting which cells are empty/full/have a floor/etc. Also, they will overlap each other. There should instead be some sort of a `critter-manager.gd` or something similar which keeps track of critters per cell, and provides these kinds of utility methods.
  * `PieceType._to_string()` method is out of order; check other `_to_string()` methods as well. They should be sorted with methods like `_ready()`
  * `Foods.FOOD_TYPES_BY_BOX_TYPES` should be `..._BY_BOX_TYPE`, singular. There are a few other similar constants in this class, and possibly elsewhere. It should only be plural if it returns an array.
  * The `Dropper.soft_dropped` signal doesn't include a piece, but `PieceManager._on_Dropper_soft_dropper` assumes it does. We should bring these in sync.
  * Initial hard drop/soft drop DAS doesn't appear to emit rocket drop/squish move signals reliably. This was most notable in 6a008bad before the 'only emit squish signals if necessary' bug fix -- these squish signals weren't being emitted by initial DAS. This doesn't appear to cause any bugs that I can tell, but it's still surprising/confusing behavior.
  * StateMachine has a comment `Called once when the state is first entered` which is unnecessarily specific and verbose. It should just read `Called when the state is entered`. Additionally, the parameter names are incorrect.
  * ComboBurst _calculate_colors() should have another line of whitespace preceding it.
  * Some of our comments reference 'tile map' or 'tile set' but I'd rather refer to it as one word. The godot documentation is inconsistent, but it usually refers to it as 'tilemap' or 'TileMap' and rarely as 'tile map'.
  * Our code has some references to Godot #30668, which was fixed a few years ago. We might not need this workaround anymore.
  * Replace `randf() >` with `randf() <`. It's moot for the `0.5` case, but for numbers like `< 0.85` less-than is better. It corresponds to an 85% chance, which is what people would probably expect.
  * `mole.gd` `_state_nodes_by_enum` field is sorted wrong
  * `Shark.eat()` is messy; it has about four other prerequisite methods. Some must be called beforehand, and some must be called afterwards. Some consistency would be nice here.
  * PuzzleTileMap has some weird defaults; it has a z_index of 1 and a scale of 0.5. These are only needed within Puzzle but not in a lot of other places (next piece queue, sharks, etc)
  * `sharks.gd` is awfully big. Maybe we can split off some other functionality or helper classes?
  * "MusicPlayer" should call them "songs" not "players"; players is a pretty overused word in the context of a game
  * "XxxxTween" nodes could be renamed to be more intuitive, maybe something like "XxxxTweenManager"
  * Different parts of code handle the minimum volume check differently; `carrots.gd` checks if it's within 0.01 of the minimum volume, but `music-player.gd` does an `==` between two floats. These should be the same, presumably using `is_equal_approx()`
  * Reorder `MusicPlayerDemo` demo keys -- the match statement lists "C, =, N, U, T..." It is not alphabetical and is almost a very bad word
  * RestaurantView's 'swoop bubbles onscreen one at a time' animation can be rewritten using the new tween logic, it does not need an AnimationPlayer
  * BoxLevelChunkControl (and presumably other similar controls) reference `$"../../Buttons/RotateButton"` which is gross. They could maybe get these nodes with node groups or something else.
  * "States" and "TileTypes" enums should be singular, "State", "TileType".
  * Remove redundant GraphicsSettings.set_feeding_animation() method
  * Our Godot 4 upgrade introduced some weird PuzzleState 'tutorial_section_finish_emitted' signals and methods; this might not be a naming antipattern as much as a behavior antipattern
  * During our Godot 4 upgrade, our `RegionSelectButton.grab_focus()` method was renamed to avoid overriding, but a different design might be better
  * Our Godot 4 upgrade introduced some `if not... else` statements which we might reconsider.
  * `piece-dropper.gd` (and possibly elsewhere) does not utilize Vector2.ONE or Vector2.DOWN
  * "coordintaes" is misspelled.
  * `FoodItems._on_Playfield_food_spawned()` has a missing parameter.
  * `ui_pressed_dir()` returns a Vector2, but `ui_released_dir()` returns a bool. These should be symmetrical.
  * Resolve "Blend File Format" warning introduced in Godot 4
  * Instead of having a bunch of themes for each font size, we can have one theme; font size and underlinedness can be set on each label. (Is that better?)
  * A few gdscript files used `#` instead of `##`; we can catch a lot of this with a simple regex for `^# `
  * Remove 'Array of...' from comments. The type tells you its an array, this is almost always redundant.
  * Change 'the minimum amount...', 'a pair of' in comments to 'minimum amount', 'pair of'
  * `OutdoorShadows` is defined in `environment-shadows.gd`, these names should align
  * PlayfieldFx has a few places that call `light_map` and `glow_map` with the same call. In some places we loop over them, and I think that's clever and we should do it more times
  * Avoid `Callable(self, "_foo")`, use `_foo` instead. It's much shorter.
  * ProgressBoardDemo's `-/=` keys don't work after advancing
  * Why doesn't ChatFrame use the NametagPanel scene?
  * Some scripts like `body.gd` have `@tool` below `class_name` in violation with our guidelines
  * Creature throws errors when tool scripts are on, it would be nice if it was silent
  * `tweak-allele-row.gd` could store `$Edit` in a field
  * Money font 'outline of 3, etc' stuff used to be centralized in money-font.tres. Find a way to centralize this again so we don't repeat it everywhere
  * Avoid `@warning_ignore("native_method_override")`
  * Carrot smoke's angular_velocity only ranges from 0-360 because of limitations in Godot 3, but now we can make it go in both directions if it looks better. This also applies to all other angular_velocity particles
  * Remove unused `OnionSfx._crickets` field
  * `environment-shadows.gd` should use an onready variable for its `$ObstacleMapShadows` node. (This was removed on 20230616 because it was unused)
  * `NightPlayfieldTileMap._reset()` is out of order
  * `puzzle-frying-pans-ui.gd` extends `frying-pans-ui.gd` using the script name instead of a class name
  * In RestaurantView, the chef nametag and customer nametag have subtly different layouts -- the chef's nametag grows downward, but the customer nametag grows upward. They should be the same.
  * SplashScreen (or at least BadSaveDataControl) should have a corresponding demo. It would be nice to be able to test the failed backup message without needing to break our save data.
  * Rename `playfield-fx.gd`'s `_color_tile_indexes` to something like `_light_map_tiles_by_color`... something with a `_by_` in it
  * Literally 100 "Can't get resource FontFile" error messages on startup