Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* creature.gd exposes many fields like 'creature_id' and 'dna' but doesn't export a field for 'fatness'.
* Lots of warnings when running the credits scene, ./core/rid.h:142 - Condition "!id_map.has(p_rid.get_data())" is true. Returned: nullptr drivers/gles3/rasterizer_storage_gles3.cpp:579 - Condition "!texture" is true.
* Can DeconflictedAudioStreamPlayer.tscn be used in more places? Some places use the utility method, but maybe they could just use this scene instead to avoid writing code.
* pinup-camera-mover.gd and pinup-camera.gd could be combined, just like customer-camera-mover.gd and chef-camera-mover.gd
* We should check for orphaned files like project/assets/main/credits/letter-sheet.png.import which have no corresponding image file. (I cleaned this one up, but there may be others.)
* Extract a common .tscn for Fat Sensei's free roam "chase the player" logic
----
* There's no consistency with credits stuff being mixed in with normal stuff, being placed in the 'lava' directory or the 'credits' directory. We should try to make this more consistent.