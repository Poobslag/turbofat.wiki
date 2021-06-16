Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Replace special IDs in tilemaps (impassible tiles, countertop tiles) with blatantly unique IDs (87160, 32691). This will reduce the likelihood of other tiles randomly overlapping our IDs, and will make them easier to CTRL+F