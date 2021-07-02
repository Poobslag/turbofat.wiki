Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Replace special IDs in tilemaps (impassible tiles, countertop tiles) with blatantly unique IDs (87160, 32691). This will reduce the likelihood of other tiles randomly overlapping our IDs, and will make them easier to CTRL+F
- ChatBoolParser's 'end' field is redundant -- it can be calculated with 'start' and the token length
- ChatBoolParser uses a lot of recursion and indirection; can it be rewritten to avoid so many nested calls?
- Replace `= !` references with `= not`... And, other exclamation point references too
- Rename `locked_until` to `unlocked_if` for consistency with other `skip_if` type conditions
- Consider changing `unlocked_if`, `locked_until`, `prioritized_if` to present tense: `unlock_if`, `lock_until`, `prioritize_if`
- Write a command line script which sorts all connection signals (in `delint.sh`?), to prevent unnecessary/obscured `.tcsn` changes
- Add an easy way to enable/disable chat flags in the CutsceneDemo.
- CutsceneDemo needs a way to avoid retyping the cutscene name over and over
- `reset creature` should also reset stuff like EmoteGlow's rotation, EmoteBrain's position -- anything which changes after randomizing the creature and playing with some moods
- chat-advancer.gd has to translate between 'link choices' and 'chat choices' which is awkward. Can we do something different?
- Grep statements should provide context: Long lines, bad whitespace, missing type hints, etc. Something like this:
```
if grep -R -n "[foo]" --include="*.chat" project/assets
then
  echo " (sanitized non-ascii characters)"
fi
```
- Does OverworldCamera need to react to so many OverworldUi events? Could it maybe just have one signal for something like 'the camera needs to move?'
- Can `level-select.gd` reference its LevelButtons instance with a NodePath?
- Is the second argument in `ChatLibrary.chat_tree_for_creature_id()` still used?
- Change miscellaneous_settings to misc_settings
- Opening scenes (MainMenu.tscn, TutorialMenu.tscn) is changing their whitespace. Can we open every .tscn (or at least the common ones) to get these changes out of the way?
- need a less clunky/separated way of handling cutscene state... currently it's manipulated by puzzle.gd, and by set_launched_level. places like level-buttons.gd, puzzle.gd and overworld-ui.gd all need to check 'is this cutscene skipped'. it should be simpler and more centralized