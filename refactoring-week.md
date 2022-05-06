Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Lemon/Marsh groundmaps, tilemaps should use a consistent tile order
  * FreeRoamWorld initializes the breadcrumb trail. Is this appropriate? Shouldn't this be done by the top-level FreeRoam scene?
  * Delint script should find and report 'Environment2' nodes
----
  * Utilize new 'Reset' animation on animation players
  * Add range to 'int' fields in editor: export (int, foo, bar)
  * Change OverworldWorld.set_environment_scene to something else -- everyone is always calling load() with a resource, this could be centralized in the superclass
  * Fix MarshIndoors so it doesn't update its tile_data every time it's loaded