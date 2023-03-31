Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * ProgressBoardSpots calls `remove_child()` without calling `queue_free()` which probably causes some orphans. We should check other `remove_child()` calls in other scripts as well.
  * Order methods in `moles.gd`; `add_moles()` appears after other private methods like `_refresh_playfield_path`
  * `Moles.advance_state()` method should mirror shark's method -- if they have no next state, the mole should just continue its current state. The mole creation step should explicitly add a final 'None' state.
  * `sharks.gd` and `moles.gd` have a lot of copy/paste code for managing a list of critters by cell, detecting which cells are empty/full/have a floor/etc. Also, they will overlap each other. There should instead be some sort of a `critter-manager.gd` or something similar which keeps track of critters per cell, and provides these kinds of utility methods.
  * `PieceType._to_string()` method is out of order; check other `_to_string()` methods as well. They should be sorted with methods like `_ready()`
  * `PieceType.get_box_type()` returns `color_arr[0][0][1]`... Why `[1]`? That seems so weird. If it's accidental, change it to `[0]`. If it's purposeful, add a comment.