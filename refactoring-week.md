Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * NightSkyGlow could use `tween.set_loops()` instead of relaunching the same tween over and over with different values
  * 'marsh-corners-sheet' should be 'marsh-ground-corners-sheet' for consistency
  * A few '.tres' files are in the `/assets/` folder, move them into `/src/` for consistency
  * sand autotiling logic and carpet autotiling logic could reuse the same scene/script