Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Fix all `yield(get_tree()` one shot timers. These cause `Resumed function` errors if they are interrupted.
- level-settings 'if json.has' statements are almost alphabetized, but not quite.
- Convert all levels to the newest format. Write a script to automate this -- the format will definitely change again.
- Maybe 'starseed' can be a parent scene with a star and a seed child sprite. This would let us get rid of the goofy 'base scale' property for animating things.
- 'piece_changed' could use a less misleading name. The phrase piece_changed sounds like it refers to the piece changing into a new piece. (I have no idea what that new name should be.)
- For symmetry, the 'lines_deleted' signal could be changed to 'line_deleted'. This would require a little extra code in Playfield to call 'after_piece_written' appropriately.
- Globally change 'push_warning', 'push_error' handling. 'push_warning' should log something and continue. 'push_error' should log something and return (like an exception).
- 'blocks_during' should be something different now that it handles pickups too
- RuleParser could report unparsed rules with an extra call at the end, 'verify_no_more_rules' or something like that
- Level settings conversion logic is repeated, but SaveConverter's logic only runs once. SaveConverter's logic should be repeated too.
- SaveConverter should be SaveUpgrader. All references to 'transform' and 'convert' related to this class should be changed to 'upgrade'.
- More places can use Utils.enum_from_snake_case functions. LevelTrigger.PHASE_INTS_BY_STRING, BlocksDuringRules.LINE_CLEAR_TYPES_BY_NAME, BlocksDuringRules.PICKUP_TYPES_BY_NAME
- Tests should have simpler (or no) class comments, unless they are testing something unusual.
- RankRules.success_bonus is a float, but RankRules.top_out_penalty is an int. They should both be floats.
- Change "Creature Graphics" node name and scripts to "Creature Detail" to match UI
- Change "CheckboxButton" nodes, signals in SettingsMenu (and elsewhere?) to "CheckBox". This matches Godot's naming convention; Godot has "CheckBox" and "CheckButton" but "CheckboxButton" is ambiguous.
- Change timing code to use 'msec' instead of 'usec'. Microseconds are unnecessarily specific, and other similar code such as Gut uses msec.