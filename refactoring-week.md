Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * The logic for converting 'box ints' into points is in two places (spears.gd and the regular scoring logic.) Combine it into one place.
  * Make sure no sounds are going to the master bus by mistake
----
  * Change titles like "EX Hungry Moles" to "Hungry Moles EX" so they alphabetize better. Also update save files.