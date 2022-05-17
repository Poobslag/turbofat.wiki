Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Should this `LevelPosse` class be a part of CareerLevel? It could be tacked onto an existing object somewhere instead of being its own thing.
  * Rename spawns from `SpawnFoo` to just `Foo`. They're grouped under a 'Spawns' node so the existing naming convention is redundant.
  * Change `Engine.is_editor_hint()` to `Engine.editor_hint` globally
  * CareerCutsceneLibrary and CareerLevelLibrary both have the idea of 'is this chat tree a nonquirky chat tree' AND perform the computation over and over. This calculation should be shared, and perhaps cached when the chat tree is initially loaded
  * The delint script should catch unusual hyphens in chatscript files, such as the kind that were fixed in [#1435](https://github.com/Poobslag/turbofat/pull/1435)