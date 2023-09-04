Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * NightSkyGlow could use `tween.set_loops()` instead of relaunching the same tween over and over with different values
  * 'marsh-corners-sheet' should be 'marsh-ground-corners-sheet' for consistency
  * A few '.tres' files are in the `/assets/` folder, move them into `/src/` for consistency
  * sand autotiling logic and carpet autotiling logic could reuse the same scene/script
  * I entered some chatscript which evaluated "is_flag foo" and it errored out in a really confusing way. The chatscript parser should report this kind of error in a graceful way.
  * When pressing left and right in free roam mode, the player faces backwards
  * 'tween callback' error in EmotePlayer when fast forwarding cutscenes
  * Scrutinize `"_edit_group_": true,` meta; this appears to be something Godot adds randomly to break metadata in scenes. It made shadows disappear for one of your Cannoli Sandbar objects
  * Sort `metabolism_scale` field with other fields in creature-def.gd
  * Extract "toggle to next locale" demo logic into a utility method
  * InvisibleObstacleTiler could reuse some Vector2(x, y) code to avoid creating vectors over and over
  * It's tedious to remove all water from a map, but we want to do it sometimes. Maybe some kind of a "remove all" or "unify all" button.