Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * Creature.orientation is sort of a strange field; it's used to set their initial orientation and then it's essentially ignored. Is there a cleaner way to handle this?
  * Remove 'talk-timer' stuff out of CreatureVisuals. This could instead be handled by some aspect of the overworld UI. If we have 10 creatures we shouldn't need 10 of these timers.
  * creature_id is assigned from NameUtils.short_name_to_id in many places. And, creature_short_name is assigned from creature_name in similarly many places. Maybe this behavior could be moved into a common place, such as CreatureEditor.
  * To avoid conflicts, chat tree items 'version', 'location' and 'meta' should be prefixed with an underscore
  * isometric-goo.shader uses different perlin noise from the rest of the game. Can we make it use a noise texture and still look OK?
  * Overworld's ScrewportTexRect stuff results in the overworld looking disjointed and out of scale unless you're in-game. Can we take some steps to make this more editor friendly? Maybe with a ViewportContainer, like in CreatureVisuals?
  * Replace 'remove_start' with 'remove_prefix', 'remove_end' with 'remove_suffix'
  * Extract constants for '000', '100' cutscene constants
  * Fix confusing node names. 'Level' is a singleton for level management merged with some transient level state info. 'LevelLock' is more like what Level should be. These could be split into something more like 'LevelManager', 'LevelState' and 'Level'.
  * Expand developer vocabulary page to include a few new vocab words; 'creature', 'chat', others
  * Should main menu have separate scripts for its 'Play' and 'Create' panels, similar to the debug panel, or is this too fragmented?
  * `chat-library.gd` has a `WARN_ON_MISSING_CHAT_TREE` property but most of its functions don't warn -- just a few.
  * The PuzzleTimer probably doesn't need to refresh every millisecond