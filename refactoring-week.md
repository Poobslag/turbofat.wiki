Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Separate Merrymellow Marsh, Lemony Thicket assets into their own subfolders
  * CareerWorld._loaded_environment_path is perhaps generic enough to pull up into overworld-world
  * TileMap code should use `set_cellv` instead of `set_cell` if a vector is already available
  * Reconcile conflict between 'goop' and 'frosting' in terminology. Goop is shorter and more generic.
  * Move corner covers into their own tilemaps.
  * If FoodType defined a FoodType.NONE enum, EditorPickups.get_food_type() could return 'FoodType.NONE' instead of the magic number '-1'
  * Lemon/Marsh groundmaps, tilemaps should use a consistent tile order
  * Overworld frosting sprite names and scripts should consistently use words like 'no-frost/some-frost/all-frost' instead of 'block/midfrost/frost'.
  * Instead of 'lemon/lemon-obstacle' for resource names, it should be 'lemon-ground/lemon-obstacle'. This is less ambiguous
  * Utilize new 'Reset' animation on animation players
  * Editing the LemonTree's properties in the editor should have an immediate effect.
  * Delint script should find and report 'Environment2' nodes
  * FreeRoamWorld initializes the breadcrumb trail. Is this appropriate? Shouldn't this be done by the top-level FreeRoam scene?
  * Overworld scene background should be defined in one place and reused. Right now we have to define two similar backgrounds in RestaurantView.
  * All demos should be nodes, not controls or Node2Ds.
  * Extract scene for overworld shadows. Everyone seems to do the same thing, and it's tedious having to adjust things like the shadow opacity 10-15 times
  * Extract utility method for 'region.distance + region.length-1' which is used in many places.
  * 'Stool' and 'ButtercupStool' seem the same, can we merge them?
  * Two places reference 'Puzzle/Hud/HudUi/TutorialHud' and could probably do this in a simpler way.
  * Centralize 'project_resolution' field -- many places want it, it could be in 'Global'
  * PuzzleState.before_level_changed signal no longer needs a parameter