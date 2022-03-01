Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Improve symmetry between LevelHistory's methods and ChatHistory's methods. I'm fine with either simple names like 'add' 'delete' or verbose names like 'add_history_item' and slightly leaning towards the latter, they just need to be consistent.
  * CutsceneManager could be called something like "CutsceneQueue". Its behavior is definitely just, 'here's a bunch of cutscenes to play before and after a level'.
  * CareerCutsceneLibrary.find_chat_key_pairs() accepts a very specific dictionary parameter, but could accept an object which would be less error prone (no misnamed keys, invalid types, etc)
  * rename some 'Overworld' classes to 'FreeRoam'
----
  * Avoid copy/paste _refresh_environment_scene code. Maybe with inheritance? (OverworldWorld, FreeRoamWorld)
  * ChatScript lets you specify multiple customers -- but the game logic only uses one. Should ChatScript only use one customer as well?
  * PlayerData has intricate logic about 'when the last cutscene is played...' which should be in a more granular class
----
  * CareerData is getting too big, and currently handles 3-4 things: storing the player's career data, advancing the clock, advancing the calendar, and deciding which career cutscenes should play. Some of these things could be split out into their own classes, like a 'CareerClock' class or something like that.
  * Split OverworldUi from CutsceneUi -- A new CutsceneUi scene could be massively stripped down, and allow us to delete OverworldUi when we no longer need things like a 'talk button'
  * cutscene-world.gd has code saying stuff like "disable the player's input, and disable sensei's following logic". This could be done in a more generic way -- maybe a class could be responsible for preparing the cutscene and disabling the input, or maybe the player/sensei could have a generic 'disable_overworld_movement' or 'immobilize_for_cutscene' method which varies from implementation to implementation
  * ChatLibrary should cache parsed chat trees to reduce the amount of times you're reading resources form disk and parsing them as json
----
  * Comments should be in third-person present tense. Open a bunch of random source files and see what you can do.