Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* dynamic-viewport-container.gd has a 'restaurant_viewport_path' which could have a more generic name
* Is the size_override_stretch flag necessary? We use it in a few places but I can't tell if it does anything.
* Some WalkingBuddy onready fields can be private: destination, buddy
* SpearDemo's 'keys' whitespace is unusual
* Wallpaper has a generic name and could be called something like FruitWallpaper
* environment-shadows.gd should log a warning if its 'Obstacles' property isn't set. This subtly makes all creatures in the environment not have shadows, and it's something that slipped through the cracks previously
* PokiWalkEnvironment and maybe a few other environments use footprint-eraser.gd but they don't need it.
* Repeated occurrences of the word pieces's in loading-piece.gd; should just be piece's
* customer-camera-mover.gd has logic for updating its _target_camera_position field, but i don't think this is ever used
* Nobody uses the credits-lines group, we could remove it
* LoadingPiece.initialize() method is out of order. Is there a reason it doesn't use the basic _init() method?
* LavaCrowd and PokiCrowd have slightly misleading names, since it's really just a crowd member. Crowd member is kind of a mouthful but maybe a made up word like crowdie
----
* Extract scenes for WalkingBuddy, CrowdWalkingBuddy, CrowdSurfingBuddy. These are used twice (for the player and sensei) so we should avoid the duplication.
* creature.gd exposes many fields like 'creature_id' and 'dna' but doesn't export a field for 'fatness'.
* Lots of warnings when running the credits scene, ./core/rid.h:142 - Condition "!id_map.has(p_rid.get_data())" is true. Returned: nullptr drivers/gles3/rasterizer_storage_gles3.cpp:579 - Condition "!texture" is true.
* Can DeconflictedAudioStreamPlayer.tscn be used in more places? Some places use the utility method, but maybe they could just use this scene instead to avoid writing code.
* pinup-camera-mover.gd and pinup-camera.gd could be combined, just like customer-camera-mover.gd and chef-camera-mover.gd
* We should check for orphaned files like project/assets/main/credits/letter-sheet.png.import which have no corresponding image file. (I cleaned this one up, but there may be others.)
* Extract a common .tscn for Fat Sensei's free roam "chase the player" logic