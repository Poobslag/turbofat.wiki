Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * The settings menu defines a custom TabContainer UI; can this be extracted into a theme?
  * Shaders alternate between camelCase and snake_case. We should be consistent
  * Overworld tiles have a lot of unnecessary whitespace; squish them a bit.
  * Overworld corner map's 'connected logic' differs from the logic in Connect.gd, and uses different enums. These enums seem redundant.
  * Overworld's ScrewportTexRect stuff results in the overworld looking disjointed and out of scale unless you're in-game. Can we take some steps to make this more editor friendly? Maybe with a ViewportContainer, like in CreatureVisuals?
  * Remove unused Kenney assets (pngs, license info)
  * Remove pathing logic for Kenney assets
  * isometric-goo.shader uses different perlin noise from the rest of the game. Can we make it use a noise texture and still look OK?
  * Can we make the 'creature shadow' logic similar to the other shadow logic?
  * Document coding practice of 'child signals should be hooked up in code'
  * Our 'how long ago did we have this conversation' logic might be cleaner if we used 99999999 instead of -1 for conversations we've never had
  * `load_chat_events_for_creature(creature: Creature, level_num: int = -1)` is error prone; a lot of the code references a `level_num` which is different from the parameter passed in.
  * BubbleType's frames/enums currently have an arbitrary order. Perhaps there's a logical ordering; most important to least important, or we can at least keep them in sync.
  * ChatLibrary's 'chat_icon_for_creature' and 'load_chat_events_for_creature' have some parallel logic. Maybe this can be refactored to avoid bugs where one is changed, and the other stays the same.
  * ChattableManager.get_focused() should be get_focused_chattable.
  * Reuse common nodes between OverworldIndoors, Overworld
  * Remove 'grass tufts' logic and resource: GrassTuft.tscn, grass-tufts.gd, grass-tuft.png
  * Indoor scene files like the 'wood pillar' scene should be separated from outdoor files like 'tree'
  * Extract a 'seating area' scene for OverworldIndoors, with two chairs and a table
  * Reuse common nodes between OverworldIndoors, Overworld
  * Remove 'grass tufts' logic and resource: GrassTuft.tscn, grass-tufts.gd, grass-tuft.png
  * Seat and Stool scenes seem redundant
  * Change 'instructor' to 'sensei' throughout code
  * The 'export_presets.cfg.template' file explicitly references 'c:/workspace/turbofat/secrets'. It should either use a relative path or some kind of property file.
  * Find a way to automate itch.io uploads (butler?) and gitlab releases (?)