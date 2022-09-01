Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * The `level_started` signal for the PracticeMenu's level select panel is a poor choice of names. It needs to differentiate between clicking the level once to select it, and clicking it twice to "select it select it" -- but maybe words like `highlighted` and `chosen`, or `selected` and `picked` or something like that
  * Instead of RegionSelectMenu tracking the last region button added
  * Combine `LevelSelectButton.level_coluimn_width` and `LevelSelectButton.rect_min_size.x`. They do the same thing.
  * Region buttons have `name text` but level buttons have `level title`. These are the same thing and should have similar names.
  * Move `level-lock`/`level-library`/others out of UI folder. They are not UI related.
  * Rename `OtherRegions` and `LevelLibrary` to be in sync with each other
  * There is a copy/pasted `speed_matrix` in two places. This could be moved to PieceSpeeds.
  * Scrutinize usage of `user` in comments. Do we mean player in some of these places?
  * Scrutinize `## key:` entries to ensure they have type hints
  * Instead of hard-coding the rank mode's button colors in code, levels could have an optional button color property
  * Maybe a centralized place for grade colors. Right now the green and yellow grade colors are copy/pasted
  * Extract a method in LevelHistory for 'is_level_successful', we already do it in RegionInfoPanel and PagedRegionButtons
  * Extract a common node for Tutorial's level panel and PracticeMenu's level panel
  * CreatureManager is small and could possibly be merged into something else
  * OverworldEnvironment.find_creature() is redundant with CreatureManager.get_creature_by_id
  * Some stuff like the 'FreeRoamUi' should be under the `/src/demo/ui` folder, right? It's inconsistent whether things like "Puzzle UI" stuff are under `/ui`/ or `/puzzle`
  * The chat history save item currently has an unnecessary extra layer of 'data structure' to it. It used to store history items, counts and filler_counts but now it only stores one thing, so we can simplify it.
  * Creatures are currently split between 'primary' and 'secondary' but this is artificial, and also incorrect. We should have a script (possibly in ReleaseToolkit) which moves characters to the correct location.
  * All 'rotated_cw', 'rotated_180', 'piece_dropped' etc signals should take the piece as a parameter. This would let SpinMoveDetector (and perhaps other places) not need a reference to the PieceManager
  * Combo bursts and spin move bursts should use the same color constants.
  * SceneTransition can be a singleton canvas node as described by [TheShaggyDev's YouTube Video](https://www.youtube.com/watch?v=yZQStB6nHuI)
  * Can we replace the clumsy "tilemap corner cover" approach by just cutting our puzzle tile size in half?
  * PieceSquisher uses `=` in const instead of `:=`... this should be caught by delint
  * Make use of new Godot 3.5 tween features
  * Move 'restaurant' assets from `project/assets/main/world/restaurant` into `project/assets/main/world/environment/restaurant`
  * Move 'chef' assets from `project/assets/main/world/chef` into `project/assets/main/world/creature` (and maybe separate voices from creature voices?)
  * Move MarshIndoorsEnvironment and DecoratedIndoorsEnvironment out of marsh directory. Rename `MarshIndoorsEnvironment` to something like `DecoratedIndoorsEnvironment`
  * Change comments referencing 'circular reference' to 'cyclic reference' to match godot's terminology
  * Multiple scripts have logic for "Is The Restaurant Decorated" which could be centralized
  * Reorganize piece kicks like [Techmino](https://github.com/26F-Studio/Techmino/blob/main/parts/RSlist.lua#L114), this is so pretty!
  * If we break up Puzzle.tscn and load it last, will it avoid that weird loading hiccup?
  * Think of a better design for the chapter cheats. Maybe CareerRewinder can be a scene which accepts a cheat code path, and wires up all of the chapter cheats automatically. This would avoid duplication.