Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Extract constants classes for scripts where import order matters, such as creature constants, overworld constants, and creature orientation. These should be separated into classes which have nothing but constants, which can be imported first.
- Currently, the player's definition is handled in a convoluted way. It's not loaded in Creature.gd, and instead the Player.gd and WalkingBuddy.gd scripts have special steps for loading it. Is there a reason it needs to be handled this way? Either change it so it's handled like everything else, or leave a comment clarifying why it needs to be handled weird.
- NarrationLinePanel and ChatLinePanel share a lot of common logic and copy/paste code. The 'calculate pauses' and 'show some characters' logic could be extracted or reused.

----

- If `overworld-world.gd`'s `add_creature()` method was replaced with something like `process_spawned_creature()`, perhaps `creature-spawner.gd` and `obstacle-spawner.gd` could be more similar
- level_key_from_path should work OK for file paths like 'C:\'; LevelEditor's 'level_name' should really be 'level_id'
- ChatHistory's 'prefix' logic is slightly nonsensical. For a chat like `level/marsh/pulling_for_bones_100`, it is checking the counts for something nonsensical like `level/marsh`
- puzzle.gd sets 'ShadowMap.piece_tile_map' which looks out of place. Can we do this a better way?
