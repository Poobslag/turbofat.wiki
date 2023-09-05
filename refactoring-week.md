Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * It's tedious to remove all water from a map, but we want to do it sometimes. Maybe some kind of a "remove all" or "unify all" button.
  * NightSkyGlow could use `tween.set_loops()` instead of relaunching the same tween over and over with different values
  * I entered some chatscript which evaluated "is_flag foo" and it errored out in a really confusing way. The chatscript parser should report this kind of error in a graceful way.
  * When pressing left and right in free roam mode, the player faces backwards

----

  * 'tween callback' error in EmotePlayer when fast forwarding cutscenes
  * sand autotiling logic and carpet autotiling logic could reuse the same scene/script