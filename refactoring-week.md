Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

 * Tests can extend `GutTest` instead of specifying a crazy path.
 * Rename, genericize 'Frying Pan Shader'. It's really something like a 'smooth outline shader'
 * Alphabetize items in `pybabel-extract.sh`
 * PuzzleMessages has a `show_buttons` method which appears to never get called. A few other `show_buttons` methods can be removed alongside it.
 * FontFitLabel could be extracted into a scene.
 * Replace OS.get_ticks_msec with Time.get_ticks_msec. (Also other similar calls with Time equivalents)
 * `Open User Folder` node in SettingsMenu should be CamelCase for consistency with other SettingsMenu nodes
 * Consider avoiding `int(rand_range(...` https://www.reddit.com/r/godot/comments/z792su/can_intrand_range0_5_actually_return_5/
 * Replace instances of `Vector2(1, 1)` with `Vector2.ONE`
 * `PieceQueue.shuffled_piece_types()` should be private
 * PuzzleState.DELAY_SHORT (and others) are only used by tutorials. They should be in a tutorial place.
 * TestLevelTriggerEffects has some redundant `to_json` tests which seem exactly like the `get_config` tests.
 * `start-end-sfx.gd` could extract its sfx nodes into onready fields
 * `$OptionButton` references throughout settings menu could be stored in onready variables.
 * Remove the `top_out_penalty` -- this is no longer referenced. Also remove it from the wiki.
 * Many career scenes such as "CareerRegionSelectMenu" and "CareerMap" are in `src/main/world`, not `src/main/career/ui`
----
 * LineClearer and LineFiller both have an internal 'topping out' field. This should probably just be tracked in PuzzleState.
 * Investigate orphaned nodes in Puzzle.tscn. There are about 150 orphaned nodes upon launching the scene. My best guess is that these are from replacing the restaurant environment scene.
 * 'unlock' cheat should also temporarily unlock all regions
 * If we break up Puzzle.tscn and load it last, will it avoid that weird loading hiccup?
 * LineClearedPhaseCondition's variable names and conventions are a little out of sync with PiecePlayedPhaseCondition. 'WhichLines' is ambiguous, and the 'init' expression has some unnecessary conditionals.
----
 * Pickups had some export variables `_piece_manager_path` that started with underscores. Other places probably do, too.
 * Fix code which uses `export(type)` with no separating space.
 * Multiple phase conditions define 'MAX_PIECE_INDEX', 'MAX_LINE_INDEX'. These can be consolidated
 * pickups.gd mentions rows that are 'deleted, but not erased'. Is this true? Is it talking about levels with the `float_fall` line clear type? Make these comments about 'deleted, but not erased' more explicit. We use similar logic when writing new critters, and it's important to understand how these mechanics will interact.
 * Lots of places check if "region.length == CareerData.MAX_DISTANCE_TRAVELLED", this could be a utility method
 * `currentlevel.settings.other.tutorial` could use a utility method
 * The '_refresh_xxx_path' methods in different places should work when the path is null; they should unhook listeners and set the reference to null. `Pickups._refresh_piece_manager_path` is a good example.
 * CareerData's 'is_restaurant_decorated' and 'is_sensei_turbo' methods used hardcoded constants, but could instead reference the chapter 1 and chapter 2 locations.
----
 * Some triggers use ConfigStringUtils.string_from_ints, but others store the string temporarily. This string_from_ints function will do bad things if it is passed in an ellipsis. We should resolve this so that all triggers do this the same way, possibly by expanding string_from_ints.
 * `timer group` could be a reusable scene; RestaurantView and PuzzleScene can both use it
 * ReleaseToolkit should report problems like using `p1:` for chat instead of `p:`. These are currently trapped by the ChatscriptParser and not passed on.
 * It's easy to make levels with unusual pickups/combos/boxes scoring but forget the 'hide_boxes_rank' options. ReleaseToolkit could check for this. Or, maybe hide_boxes_rank could be calculated automatically?
 * FontFitLabel's `FONT_GAP` is a magic number and varies from font to font. We should either calculate this or make it configurable via an export variable.
 * LineInserter uses 'tiles_keys arrays' as a key to its dictionaries, which is very flaky and will break if we do very sensible things like duplicate the arrays before passing them in. We should think of a more resilient approach.
 * Maybe LineFiller should somehow which lines have been erased and just fill those, instead of filling ALL empty lines.
----
 * Career Map has some special cases for the progress board not appearing, this could be handled better.
 * Progress board maps have a hardcoded size, because of the path2d scale issue. They should have a better way of scaling the Path2D points.
 * SceneTransition can be a singleton canvas node as described by TheShaggyDev's YouTube Video
 * Consider using 'polyphony audiostream player' from https://godotengine.org/qa/42869/play-multiple-sounds-in-quick-succession
----
 * Can we replace the clumsy "tilemap corner cover" approach by just cutting our puzzle tile size in half?
