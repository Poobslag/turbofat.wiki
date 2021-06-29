Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Replace special IDs in tilemaps (impassible tiles, countertop tiles) with blatantly unique IDs (87160, 32691). This will reduce the likelihood of other tiles randomly overlapping our IDs, and will make them easier to CTRL+F
- ChatBoolParser's 'end' field is redundant -- it can be calculated with 'start' and the token length
- ChatBoolParser uses a lot of recursion and indirection; can it be rewritten to avoid so many nested calls?
- Replace `= !` references with `= not`... And, other exclamation point references too
- Rename `locked_until` to `unlocked_if` for consistency with other `skip_if` type conditions
- Consider changing `unlocked_if`, `locked_until`, `prioritized_if` to present tense: `unlock_if`, `lock_until`, `prioritize_if`
- Write a command line script which sorts all connection signals (in `delint.sh`?), to prevent unnecessary/obscured `.tcsn` changes