Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Should this `LevelPosse` class be a part of CareerLevel? It could be tacked onto an existing object somewhere instead of being its own thing.
  * Rename spawns from `SpawnFoo` to just `Foo`. They're grouped under a 'Spawns' node so the existing naming convention is redundant.
  * Change `Engine.is_editor_hint()` to `Engine.editor_hint` globally
  * CareerCutsceneLibrary and CareerLevelLibrary both have the idea of 'is this chat tree a nonquirky chat tree' AND perform the computation over and over. This calculation should be shared, and perhaps cached when the chat tree is initially loaded
  * The delint script should catch unusual hyphens in chatscript files, such as the kind that were fixed in [#1435](https://github.com/Poobslag/turbofat/pull/1435)
  * Extract 'population' class for a region. This could encompass the special chefs, customers, observers, and demographic data.
  * Reuse logic for 'if it's career mode, consult the current region for a creature type'. This whole `PlayerData.career.current_region().demographic_data.random_creature_type()` thing is very verbose.
  * 'MAX_DISTANCE_TRAVELLED' conflicts with 'max_distance_travelled'. We should rename one of these two 'furthest_distance_travelled' or 'best_distance_travelled'.
  * There is some copy/paste `result.seconds_rank if result.compare == "seconds"` code.
  * Maybe move the "CareerData region completion" logic somewhere. This script is already ~500 lines long, and this is 100 lines which is doing a specific sort of niche thing.
  * There is some copy/paste code between "Hookable Region Grade Label" and "Hookable Level Grade Label", particularly around how the text is decorated.
  * `RankResult.from_json_dict` references 999.0, but could reference WORST_RANK instead.