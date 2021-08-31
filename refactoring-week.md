Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- `old-save.gd` alternates between `save_item["value"]` and `save_item.value`. It should be consistent
- The delint script should seek/fix spaces at the end of .gd, .chat files. (Tabs are OK.)
- Extract RankResult.BEST_RANK constant for use in rank calculator, rank result
- Move/rename ChatHistory.path_from_history_key. It's not history specific, it should be something like 'path_from_chat_key' and should be somewhere else.
- Settings scripts and scenes should have their own folder; `main/ui/settings`?
- tutorial_module_scene and creature_outline_scene should use names like 'TutorialModuleScene' and 'CreatureOutlineScene'. TargetPackedScene and CreaturePackedScene should use names like 'TargetScene' and 'CreatureScene'. This naming convention should be in our guidelines.
- Remove unused 'next_chat_tree' field. This was used before 'preroll' and 'postroll' cutscenes were a thing.
- ObjectSpawner/CreatureSpawner's overworld_world_path should default to "../..". This would prevent us from needing to assign it as much, and cut down on cruft in Overworld.tscn
- Multiple places have logic saying, 'If we're not playing chill bgm and not fading in, then do this.' This could be centralized in MusicPlayer

----

- Extract constants classes for scripts where import order matters, such as creature constants, overworld constants, and creature orientation. These should be separated into classes which have nothing but constants, which can be imported first.
- Currently, the player's definition is handled in a convoluted way. It's not loaded in Creature.gd, and instead the Player.gd and WalkingBuddy.gd scripts have special steps for loading it. Is there a reason it needs to be handled this way? Either change it so it's handled like everything else, or leave a comment clarifying why it needs to be handled weird.
- Replace chat_path with chat_key. Instead of creatures/chattables referencing full chat_paths like 'res://assets/main/chat/meet-the-competition.chat' we should be able to reference chat_keys like 'chat/meet-the-competition'
- NarrationLinePanel and ChatLinePanel share a lot of common logic and copy/paste code. The 'calculate pauses' and 'show some characters' logic could be extracted or reused.

----

- The backwards-compatibility 'convert' functions are almost the same, except for what they do with each save item. They could maybe be rewritten to use a common function which takes a callback, e.g `upgrade_save_items("process_1873")`
- If `overworld-world.gd`'s `add_creature()` method was replaced with something like `process_spawned_creature()`, perhaps `creature-spawner.gd` and `obstacle-spawner.gd` could be more similar
- level_key_from_path should work OK for file paths like 'C:\'; LevelEditor's 'level_name' should really be 'level_id'
- Is there a way to reuse the common stuff from OldPlayerSave and OldSystemSave? or PlayerSave and SystemSave? They have some common code.
- ChatHistory's 'prefix' logic is slightly nonsensical. For a chat like `level/marsh/pulling_for_bones_100`, it is checking the counts for something nonsensical like `level/marsh`
- puzzle.gd sets 'ShadowMap.piece_tile_map' which looks out of place. Can we do this a better way?
