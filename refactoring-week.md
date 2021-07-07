Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Replace special IDs in tilemaps (impassible tiles, countertop tiles) with blatantly unique IDs (87160, 32691). This will reduce the likelihood of other tiles randomly overlapping our IDs, and will make them easier to CTRL+F
- ChatBoolParser's 'end' field is redundant -- it can be calculated with 'start' and the token length
- ChatBoolParser uses a lot of recursion and indirection; can it be rewritten to avoid so many nested calls?
- Add an easy way to enable/disable chat flags in the CutsceneDemo.
- CutsceneDemo needs a way to avoid retyping the cutscene name over and over
- chat-advancer.gd has to translate between 'link choices' and 'chat choices' which is awkward. Can we do something different?
- Grep statements should provide context: Long lines, bad whitespace, missing type hints, etc. Something like this:
```
if grep -R -n "[foo]" --include="*.chat" project/assets
then
  echo " (sanitized non-ascii characters)"
fi
```
- Does OverworldCamera need to react to so many OverworldUi events? Could it maybe just have one signal for something like 'the camera needs to move?'
- Change miscellaneous_settings to misc_settings
- need a less clunky/separated way of handling cutscene state... currently it's manipulated by puzzle.gd, and by set_launched_level. places like level-buttons.gd, puzzle.gd and overworld-ui.gd all need to check 'is this cutscene skipped'. it should be simpler and more centralized