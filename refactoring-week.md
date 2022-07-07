Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * There is some copy/paste code between "Hookable Region Grade Label" and "Hookable Level Grade Label", particularly around how the text is decorated.
  * Reuse logic for 'if it's career mode, consult the current region for a creature type'. This whole `PlayerData.career.current_region().demographic_data.random_creature_type()` thing is very verbose.
  * `american-female-given-names.txt` and other similar files shouldn't be in the 'editor' folder. They should be somewhere like the 'creature/names' folder or something like that. (Same for assets/test/ui/level-select too)