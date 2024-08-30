# Level editor

The level editor can be accessed from the main menu, or by launching the `LevelEditor` scene directly. This editor is still very unstable and omits some very basic UI features. Bad things will happen if you type invalid json. You can lose all of your data if you forget to save; it will not prompt you. Hopefully I'll improve it some day, but my first priority is finishing the game and making it fun.

![Level editor screenshot](https://github.com/user-attachments/assets/5908cf43-5f75-4cad-b856-dfd6e62787b3)

## Left panel: Palette

The left panel provides a palette of pieces which can be dragged to the playfield to the right. The **🔄** button rotates the pieces, while the **⬅️** **➡️** buttons change the snack/vegetable blocks into other varieties.

## Center panel: Playfield

The playfield can be edited by dragging pieces from the palette on the left.

Pieces can be erased from the playfield with the right mouse button.

## Right panel: Save and load

The top text field is the scenario name. This should be `snake_case` and should match the scenario filename. It's never displayed to the user, but is used when storing save data.

The **Open File** button loads a scenario from the file system. The **Open Resource** button loads a scenario from the game's resource files. The **Save** button saves a scenario to the file system.

The **Test** button will let you try out the scenario. When you're in test mode, clicking "Back" will bring you back to the level editor.

## Bottom panel: Json file

All scenario data is stored in json. This text area shows you what will be written to disk. You can manually edit this.

## Exit

The exit button is in the bottom-right corner. Make sure to save your changes first.

# File format

Scenarios are stored in json files which define things how you win, how you lose, what types of pieces you're given, special scoring criteria and other obstacles.

## Current implementation

  * **blocks_during:** Blocks/boxes which appear or disappear while the game is going on.
    * **blocks_during.no_clear_filled_lines:** Lines will not be cleared when the player fills them. They can still be cleared with a level trigger effect. _(Default: clear_filled_lines)_
    * **blocks_during.clear_on_top_out:** The entire playfield is cleared when the player tops out. _(Default: false)_
    * **blocks_during.filled_line_clear_delay:** How many pieces or trigger effects a line waits before being cleared; 0 = immediate. _(Default:  0)_
    * **blocks_during.filled_line_clear_max:** The maximum number of lines which can be cleared simultaneously. _(Default: 999999)_
    * **blocks_during.filled_line_clear_min:** The minimum number of lines which must be filled to trigger line clears. _(Default: 0)_
    * **blocks_during.filled_line_clear_order:** The order in which filled lines are cleared. `oldest`, `lowest`, `random`, `default`. _(Default: default)_
    * **blocks_during.fill_lines:** Tiles key for 'filled' lines -- lines which fill from the top for levels with narrow playfields. _(Default = ''; no lines will be inserted)_
    * **blocks_during.line_clear_type:** Whether lines drop when the player clears a line. `default`, `float`, `float_fall` _(Default: default)_
    * **blocks_during.pickup_type:** Whether pickups move with blocks. `default`, `float`, `float_regen` _(Default: default)_
    * **blocks_during.refresh_on_top_out:** If true, the playfield is restored to its initial state when the player tops out. _(Default: false)_
    * **blocks_during.shuffle_filled_lines:** `bag`, `none`, `slice` _(Default: bag)_
    * **blocks_during.shuffle_inserted_lines:** `bag`, `none`, `slice` _(Default: bag)_
    * **fill_lines 0:** If assigned, blank lines will be filled from the specified tile set. _(Default: '')_
  * **color_string:** Level button color. This is usually random, but for rank mode we use specific colors. `red`, `blue`. _(Default: '')_
  * **combo_break:** Things that disrupt the player's combo. `veg_row` _(Default: [])_
    * `pieces 0`, `pieces 1`, `pieces 999999`: Combo breaks if you drop this many pieces without continuing your combo. A value of '0' means you can't build combos. _(Default: pieces 2)_
    * `veg_row`: Clearing a vegetable row breaks the player's combo.
  * **finish_condition:** How the player finishes. When the player finishes, they can't play anymore, and the level just ends. It should be used for limits such as serving 5 customers or clearing 10 lines.
    * **finish_condition.type:** `customers`, `lines`, `none`, `pieces`, `score`, `time_over`, `time_under`. _(Default: none)_
    * **finish_condition.value:** `5`, `60`, `1000`. _(Default: 0)_
  * **icons:** Icons shown when selecting a level which warn the player about gimmicks. `carrot`, `mole`, `shark`, `onion`, `spear`, `piece_j`, `piece_l`, `piece_o`, `piece_p`, `piece_q`, `piece_t`, `piece_u`, `piece_v`, `piece_s`, `piece_z`, `piece_c`, `piece_k`, `snack_box`, `cake_box`, `veggie`, `basic`, `slow`, `fast`, `dig`, `surprising`, `annoying`, `confusing`, `sneaky`, `narrow`, `blind`, `stop`, `turn`
  * **input_replay:** A set of computer-controlled piece inputs. This is used to steer pieces around during tutorials, and will prevent the player from controlling the piece. _(Default: [])_
  * **lose_condition:** How the player loses. For some levels, the player might lose in the middle of a level if they don't make enough blocks, or don't play quickly enough.
    * `top_out 1`, `top_out 999999`: Player loses if they top out too many times. _(Default: top_out 3)_
    * `finish_on_lose`: If the player loses, the 'finish' screen is shown and it is not recorded as a loss. Used for sandbox modes. _(Default: false)_
  * **other:** Rules which are unique enough that it doesn't make sense to put them in their own groups.
    * `after_tutorial`: For levels which follow tutorial levels. Affects UI behavior. _(Default: false)_
    * `no_clear_on_finish`: When finishing the level, all lines are not automatically cleared. _(Default: clear_on_finish)_
    * `enhance_combo_fx`: Makes the combo visuals more noticable. Used in combo-centric tutorials so that the player can more easily tell when they need to maintain a combo. _(Default: false)_
    * `non_interactive`: For non-interactive tutotirla levels which don't let the player do anything. _(Default: false)_
    * `suppress_piece_rotation`: Prevents the player from rotating pieces. `none`, `rotation`, `rotation_and_signals`. `_(Default: rotation)_
    * `suppress_piece_initial_rotation`: Prevents the player from rotating pieces, or from performing initial rotation.  `none`, `rotation`, `rotation_and_signals`. _(Default: rotation)_
    * `start_level ultra_normal`: When the level is restarted, a different level is swapped in instead. Used for tutorials. _(Default: '')_
    * `tile_set veggie`: Affects the blocks' appearance (and sometimes behavior). `default`, `veggie`, `diagram`. _(Default: default)_
    * `tutorial`: For tutorial levels. Affects UI behavior. _(Default: false)_
  * **piece_types:** The selection of pieces provided to the player.
    * `ordered_start`: If true, the start pieces always appear in the same order instead of being shuffled. _(Default: false)_
    * `piece_j`: Pieces which show up during a level.  `piece_c`, `piece_d`, `piece_i`, `piece_j`, `piece_k`, `piece_l`, `piece_o`, `piece_p`, `piece_q`, `piece_s`, `piece_t`, `piece_u`, `piece_v`, `piece_z`. _(Default: [])_
    * `start_piece_j`: Pieces provided at the start of a level. If multiple pieces are specified, they're shuffled. `start_piece_c`, `start_piece_d`, `start_piece_i`, `start_piece_j`, `start_piece_k`, `start_piece_l`, `start_piece_o`, `start_piece_p`, `start_piece_q`, `start_piece_s`, `start_piece_t`, `start_piece_u`, `start_piece_v`, `start_piece_z`. _(Default: [])_
    * `no_suppress_o_piece`: Disables the behavior where the bag algorithm rerolls the extra piece once if it comes up as an O-Block. _(Default: suppress_o_piece)_
    * `no_suppress_repeat_piece`: Disables the behavior where the bag algorithm avoids repeat pieces. _(Default: suppress_repeat_piece)_
  * **rank:** Tweaks to rank calculation.
    * **rank.box_factor**: Multiplier for the expected box_score_per_line. '3.0' means the player needs 3x the usual box points per line to get a good rank. _(Default: 1.0)_
    * **rank.combo_factor**: Multiplier for the expected combo_score_per_line. '3.0' means the player needs 3x the usual combo box points per line to get a good rank. _(Default: 1.0)_
    * **rank.customer_combo**: Expected combo per customer. _(Default: 0)_
    * **rank.extra_seconds_per_piece**: Extra time it takes an expert to move the piece where it belongs. _(Default: 0)_
    * **rank.hide_boxes_rank**: Hide the player's rating for making boxes on the end-of-level results screen. Also available are `hide_boxes_rank`, `hide_combos_rank`, `hide_lines_rank`, `hide_pickups_rank`, `hide_pieces_rank`, `hide_speed_rank`
    * **rank.leftover_lines**: Expected leftover lines. _(Default: 0)_
    * **rank.master_pickup_score**: Expected bonus score for pickups. _(Default: 0)_
    * **rank.master_pickup_score_per_line**: Expected bonus score per line awarded for pickups. _(Default: 0)_
    * **rank.preplaced_pieces**: Extra time it takes an expert to move the piece where it belongs. _(Default: 0)_
    * **rank.show_pickups_rank**: Show the player's rating for collecting pickups on the end-of-level results screen. Also available are `show_boxes_rank`, `show_combos_rank`, `show_lines_rank`, `show_pickups_rank`, `show_pieces_rank`, `show_speed_rank`.
    * **rank.skip_results**: Skip the results screen. Used for tutorials. _(Default: false)_
    * **rank.success_bonus**: Bonus rank given if the player achieves the level's success condition. Useful when designing levels where achieving a score of 1,000 is an A grade, but failing with a score of 999 is also an A grade. This property gives the player a little bump in rank so achieving the target score will always result in a higher grade. _(Default: 0)_
    * **rank.unranked**: Player is not given a rank for this level. _(Default: false)_
  * **score:** Rules for scoring points.
    * **score.veg_points 5**: Bonus points awarded for clearing a row with no boxes. _(Default: 0)_
    * **score.snack_all 10**: Bonus points awarded for each snack box in a line clear. _(Default: 5)_
    * **score.cake_all 20**: Bonus points awarded for each cake box in a line clear. _(Default: 10)_
  * **speed_ups:** Requirements to speed up and make the game harder.
    * **speed_ups.type:** `customers`, `lines`, `none`, `pieces`, `score`, `time_over`, `time_under`. _(Default: none)_
    * **speed_ups.value:** `5`, `60`, `1000`. _(Default: 0)_
    * **speed_ups.speed:** `T`, `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `A0`, `A1`, `A2`, `A3`, `A4`, `A5`, `A6`, `A7`, `A8`, `A9`, `AA`, `AB`, `AC`, `AD`, `AE`, `AF`, `F0`, `F1`, `FA`, `FB`, `FC`, `FD`, `FE`, `FF`, `FFF`. _(Default: 0)_
  * **start_speed:** The speed the player starts on. `T`, `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `A0`, `A1`, `A2`, `A3`, `A4`, `A5`, `A6`, `A7`, `A8`, `A9`, `AA`, `AB`, `AC`, `AD`, `AE`, `AF`, `F0`, `F1`, `FA`, `FB`, `FC`, `FD`, `FE`, `FF`, `FFF`. _(Default: 0)_
  * **success_condition:** How the player succeeds. When the player succeeds, there's a big fanfare and celebration, it should be used for accomplishments such as surviving 10 minutes or getting 1,000 points.
    * **success_condition.type:** `customers`, `lines`, `none`, `pieces`, `score`, `time_over`, `time_under`. _(Default: none)_
    * **success_condition.value:** `5`, `60`, `1000`. _(Default: 0)_
    * **success_condition.lenient_value:** A marathon mode might end when the player clears 1,000 lines, but we only grade the player with the expectation of them getting 150 lines. That '150 lines' is the lenient value. `100`, `200`, `500`. _(Default: \<null\>)_
  * **tiles:** Sets of blocks which are shown initially, or appear during the game.
    * **tiles.start:** A set of blocks which is shown initially.
    * **tiles.0**, **tiles.1:** Alternate set of blocks appear during the game.
  * **timers:** Timers which cause strange things to happen during a level.
    * **timers.interval:** How frequently the timer should fire, measured in seconds. _(Default: 1.0)_
    * **timers.start:** How long the timer should wait to fire the first time, measured in seconds. _(Default: \<interval\>)_
  * **triggers:** Triggers which cause strange things to happen during a level.
    * **triggers.phase:** Event which makes the the trigger fire. `line_cleared`, `box_built cake`
    * **triggers.phase.after_piece_written:** Fires after the piece is written, and all boxes are made, and all lines are cleared.
    * **triggers.phase.before_start:** Fires when the game will start soon, including when the puzzle is first shown.
    * **triggers.phase.box_built:** Fires when a snack/cake box is built. `any`, `snack`, `cake`, `brown`, `pink`, `bread`, `white`, `cheese`, `cake_jjo`, `cake_jlo`, `cake_jtt`, `cake_llo`, `cake_ltt`, `cake_pqv`, `cake_puv`, `cake_quv`, `cake_cju`, `cake_clu`, `cake_ctu`. _(Default: any)_
    * **triggers.phase.combo_ended:** Fires when the player breaks their combo. The optional integer expression allows the trigger to be conditional based on the player's combo. `7...`, `3,6,9...`, `10-15` _(Default: \<all\>)_
    * **triggers.phase.initial_rotated_180:** Fires when the piece is flipped using initial DAS.
    * **triggers.phase.initial_rotated_ccw:** Fires when the piece is rotated counterclockwise using initial DAS.
    * **triggers.phase.initial_rotated_cw:** Fires when the piece is rotated clockwise using initial DAS.
    * **triggers.phase.line_cleared:** Fires after the line is erased for a line clear, but before the lines above are shifted. Optional parameters allow the trigger to be conditional based on different conditions, such as the player's score or how many lines were cleared simultaneously. `line_cleared score=260`, `line_cleared combo=7...`
    * **triggers.phase.line_cleared.combo:** Expression defining how many combos will fire this trigger. `7...`, `3,6,9...`, `10-15`. _(Default: \<any\>)_
    * **triggers.phase.line_cleared.n:** Expression defining how many line clears will fire this trigger. `7...`, `3,6,9...`, `10-15`. _(Default: \<any\>)_
    * **triggers.phase.line_cleared.score:** Expression defining which score milestones will fire this trigger. `7...`, `3,6,9...`, `10-15`. _(Default: \<any\>)_
    * **triggers.phase.line_cleared.y:** Expression defining which rows will fire this trigger. `7...`, `3,6,9...`, `10-15`. _(Default: \<any\>)_
    * **triggers.phase.pickup_collected:** Fires when a pickup is collected. `any`, `snack`, `cake`
    * **triggers.phase.piece_written:** Fires when the piece is written, but before any boxes are made or lines are cleared. Optional parameters allow the trigger to be conditional based on different conditions, such as the current combo or how many pieces have been placed. `piece_written combo=0,1,2`, `piece_written n=4,11,18...`
    * **triggers.phase.piece_written.combo:** Expression defining which combo values will fire the trigger. `7...`, `3,6,9...`, `10-15`. _(Default: \<any\>)_
    * **triggers.phase.piece_written.n:** Expression defining which pieces will fire the trigger. `7...`, `3,6,9...`, `10-15`. _(Default: \<any\>)_
    * **triggers.phase.rotated_180:** Fires when the piece is flipped.
    * **triggers.phase.rotated_ccw:** Fires when the piece is rotated counterclockwise.
    * **triggers.phase.rotated_cw:** Fires when the piece is rotated clockwise.
    * **triggers.phase.start:** Fires after the initial coundown finishes, when the player can start playing.
    * **triggers.phase.timer_0:** Fires when timer 0 times out. Also available are `timer_1`, `timer_2`, `timer_3`, `timer_4`, `timer_5`, `timer_6`, `timer_7`, `timer_8`, `timer_9`, 
    * **triggers.effect:** Effect caused by the trigger. `advance_spears`, `insert_line tiles_key=0`
    * **triggers.effect.add_carrots:** Adds one or more carrots to the playfield. `add_carrots count=2 size=large`
    * **triggers.effect.add_carrots.count:** How many carrots appear during a single 'add carrots' effect. _(Default: 1)_
    * **triggers.effect.add_carrots.duration:** Duration in seconds that the carrot remains onscreen. _(Default: 8)_
    * **triggers.effect.add_carrots.size:** Carrot size. `small`, `medium`, `large`, `xl`. _(Default: medium)_
    * **triggers.effect.add_carrots.smoke:** Size of the smoke cloud. `none`, `small`, `medium`, `large`. _(Default: small)_
    * **triggers.effect.add_carrots.x:** Restricts which columns the carrots appear on, where '0' is the leftmost column of the playfield. For large carrots, this corresponds to the leftmost column of the carrot. `3`, `2,4,6`, `3-5` _(Default: \<all\>)_
    * **triggers.effect.add_moles:** Adds one or more moles to the playfield. `add_moles count=2 reward=seed`
    * **triggers.effect.add_moles.count:** How many moles appear during a single 'add moles' effect. _(Default: 1)_
    * **triggers.effect.add_moles.home:** Restricts which types of tiles moles can appear: `any`, `veg`, `box`, `surface`, `cake` or `hole`. _(Default: any)_
    * **triggers.effect.add_moles.y:** Restricts which rows the moles appear on, where '0' is the bottom row of the playfield and '16' is the top. _(Default: \<any\>)_
    * **triggers.effect.add_moles.x:** Restricts which columns the moles appear on, where '0' is the leftmost column of the playfield. _(Default: \<any\>)_
    * **triggers.effect.add_moles.dig_duration:** How many turns/seconds/cycles the moles dig for. _(Default: 3)_
    * **triggers.effect.add_moles.reward:** Reward the moles dig up. `seed`, `star`. _(Default: `star`)_
    * **triggers.effect.add_onion:** Adds an onion to the playfield.  `add_onion dddennn.`
    * **triggers.effect.add_onion[0]:** String representing states the onion goes through, such as `..dddddennnn`. `.`: 'None' state. The onion is underground. `d`: 'Day' state. The onion is dancing ominously. `e`: 'Day End' state. The onion raises their arms in warning. `n`: 'Night' state. The onion is in the sky, and the puzzle is cast in darkness.
    * **triggers.effect.add_sharks:** Adds one or more sharks to the playfield. `add_sharks size=small count=3 patience=5`
    * **triggers.effect.add_sharks.count:** How many sharks appear during a single 'add sharks' effect. _(Default: 1)_
    * **triggers.effect.add_sharks.home:** Restricts which types of tiles sharks can appear: `any`, `veg`, `box`, `surface`, `cake` or `hole`. _(Default: any)_
    * **triggers.effect.add_sharks.y:** Restricts which rows the sharks appear on, where '0' is the bottom row of the playfield and '16' is the top. _(Default: \<any\>)_
    * **triggers.effect.add_sharks.x:** Restricts which columns the sharks appear on, where '0' is the leftmost column of the playfield. _(Default: \<any\>)_
    * **triggers.effect.add_sharks.patience:** How many turns/seconds/cycles the shark waits before disappearing. _(Default: \<forever\>)_
    * **triggers.effect.add_sharks.size:** Size (and appetite) of the shark. `small`, `medium`, `large`. _(Default: medium)_
    * **triggers.effect.add_spears:** Adds one or more spears to the playfield. `add_spears sizes=X6,l4r4 y=12-16`
    * **triggers.effect.add_spears.sizes:** List of String sizes, like 'x5', 'l3', 'l2r4' or 'R8'. The letters 'l' and 'r' refer to spears emerging from the left or right sides. Capital letters are used for wide spears. The number corresponds to the spear's length in cells. `x5`, `l3`, `l2r4`, R8`. _(Default: x4)_
    * **triggers.effect.add_spears.count:** How many spears appear during a single 'add spears' effect. _(Default: 1)_
    * **triggers.effect.add_spears.duration:** How long the spears wait before disappearing. _(Default: \<forever\>)_
    * **triggers.effect.add_spears.y:** Restricts which rows the spears appear on, where '0' is the bottom row of the playfield and '16' is the top. _(Default: \<any\>)_
    * **triggers.effect.advance_moles:** Advances all moles on the playfield, allowing them to dig up pickups.
    * **triggers.effect.advance_onion:** Advances the day/night cycle of any onions on the playfield.
    * **triggers.effect.advance_sharks:** Advances all sharks on the playfield, making them appear/disappear.
    * **triggers.effect.advance_spears:** Advances all spears on the playfield, making them appear/disappear.
    * **triggers.effect.clear_filled_lines:** Clears any filled lines on the playfield. This normally has no effect, as filled lines on the playfield are automatically cleared. But it can result in interesting behavior when combined with effects which prevent or delay these automatic line clears.
    * **triggers.effect.clear_filled_lines.force:** Line clears will ignore any 'blocks during' conditions such as 'filled_line_clear_delay' or 'filled_line_clear_max'. _(Default: false)_
    * **triggers.effect.insert_line:** Inserts a new line. `insert_line count=2 tiles_keys=0,1`
    * **triggers.effect.insert_line.count:** Number of lines to insert. _(Default: 1)_
    * **triggers.effect.insert_line.tiles_keys:** Keys corresponding to sets of tiles in LevelTiles for the tiles to insert. `0`, `1,2,3`. _(Default: [])_
    * **triggers.effect.remove_carrots:** Removes one or more carrots from the playfield. `remove_carrots 3`
    * **triggers.effect.remove_carrots[0]:** Number of carrots to remove. _(Default: 1)_
    * **triggers.effect.remove_onion:** Removes the onion from the playfield.
    * **triggers.effect.remove_spears:** Removes one or more spears from the playfield. `remove_spears 3`
    * **triggers.effect.remove_spears[0]:** The number of spears to remove. _(Default: 1)_
    * **triggers.effect.rotate_next_pieces:** Rotates one or more pieces in the piece queue. `rotate_next_pieces ccw 0 0`
    * **triggers.effect.rotate_next_pieces[0]:** Direction to rotate. `cw`, `ccw`, `180`, `none`. _(Default: none)_
    * **triggers.effect.rotate_next_pieces[1]:** First piece index in the queue to rotate. _(Default: 0)_
    * **triggers.effect.rotate_next_pieces[2]:** Last piece index in the queue to rotate. _(Default: 999999)_
## Ideas

  * **blocks_start:** `preset`
  * **lose_condition:** `block_grade 50`, `combo_grade 70`, `speed_grade 80`
  * **next_queue:** Behavior of the next queue. `untrust 10`, `untrust 50`, `double_l`, `nice_pair 80`
  * **piece_types:**
    * Vegetable pieces, `veg_j`, `veg_o`, `veg_p`
    * Trominos, `c`, `k`
