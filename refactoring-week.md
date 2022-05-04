Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Extract utility method for 'region.distance + region.length-1' which is used in many places.
  * TileMap code should use `set_cellv` instead of `set_cell` if a vector is already available
  * Overworld frosting sprite names and scripts should consistently use words like 'no-frost/some-frost/all-frost' instead of 'block/midfrost/frost'.
  * If FoodType defined a FoodType.NONE enum, EditorPickups.get_food_type() could return 'FoodType.NONE' instead of the magic number '-1'
  * Centralize 'project_resolution' field -- many places want it, it could be in 'Global', called 'Global.display_window_size' or something like that
  * Two places reference 'Puzzle/Hud/HudUi/TutorialHud' and could probably do this in a simpler way.
----
  * Extract scene for overworld shadows. Everyone seems to do the same thing, and it's tedious having to adjust things like the shadow opacity 10-15 times
  * All demos should be nodes, not controls or Node2Ds.
  * Editing the LemonTree's properties in the editor should have an immediate effect.
  * Instead of 'lemon' and 'lemon-obstacle' for resource names, it should be 'lemon-ground' and 'lemon-obstacle'. This is less ambiguous
  * 'Stool' and 'ButtercupStool' seem the same, can we merge them?
  * CareerWorld._loaded_environment_path is perhaps generic enough to pull up into overworld-world. Its comment 'The path of the environment scene current' makes no sense.
  * Overworld scene background should be defined in one place and reused. Right now we have to define two similar backgrounds in RestaurantView.
----
  * Lemon/Marsh groundmaps, tilemaps should use a consistent tile order
  * Reconcile conflict between 'goop' and 'frosting' in terminology. Goop is shorter and more generic.
  * FreeRoamWorld initializes the breadcrumb trail. Is this appropriate? Shouldn't this be done by the top-level FreeRoam scene?
  * Delint script should find and report 'Environment2' nodes
----
  * Utilize new 'Reset' animation on animation players
