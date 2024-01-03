Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Flawed tiler comment says 'imperfections too' instead of 'imperfections to'
  * `\project\assets\main\world\environment\restaurant\` has some unused assets, such as `light.png` and `speaker.png`
  * In `TurboFatEnvironment`, Stool2 is flagged as 'occupied'. (This is probably true for some other stools in other environments too.)
  * Reorder 'cyclio' cheat in career-map-ui
----
  * `PagedLevelPanel.tscn` writes some inconsequential changes when saved. There may be other similar scene files too.
  * A few tests in `test-piece-kicks-v` had inconsistent walls in the before and after shots. The block test framework should log a warning if this happens.
  * `region_cleared` flag is inconsistent with `level_finished`, they should be the same.
  * `LevelEditor._ready()` and `LevelEditor.load_level()` has a lot of identical code. This discrepancy caused a bug when we made it upgrade level files when loading them.
----
  * Most of our resources are CSP but a few old ones are SAI. Convert the SAI files to CSP.
  * Our `blocks-boxes-shadows.png` sprite sheets are very large and very repetitive. It might be nicer to have some game logic to avoid this repetition.
  * Some of Career Data's fields are arbitrarily prefixed with 'daily'. Why isn't it 'daily_distance_travelled' or 'daily_banked_steps', but it is 'daily_steps'?
  * Fields like `puzzle_environment_name`, `region_button_name`, `overworld_environment_name` should be called 'ids' instead. I think this makes more sense because these are unique identifiers like "lava/zagma" and not names like "Chocolava Canyon"
----
  * HookableLevelGradeLabel defines a z index of '1' because of a layering issue with the hardcore effects. It would be nice if we could either avoid this 'z index kludge', maybe by pushing the z index stuff to a better place (like the grade label container)

