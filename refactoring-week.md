Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Replace special IDs in tilemaps (impassible tiles, countertop tiles) with blatantly unique IDs (87160, 32691). This will reduce the likelihood of other tiles randomly overlapping our IDs, and will make them easier to CTRL+F
- chat-advancer.gd has to translate between 'link choices' and 'chat choices' which is awkward. Can we do something different?
- need a less clunky/separated way of handling cutscene state... currently it's manipulated by puzzle.gd, and by set_launched_level. places like level-buttons.gd, puzzle.gd and overworld-ui.gd all need to check 'is this cutscene skipped'. it should be simpler and more centralized