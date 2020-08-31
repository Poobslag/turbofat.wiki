# Level editor

The level editor can be accessed from the main menu, or by launching the `LevelEditor` scene directly. This editor is still very unstable and omits some very basic UI features. Bad things will happen if you type invalid json. You can lose all of your data if you forget to save; it will not prompt you. Hopefully I'll improve it some day, but my first priority is finishing the game and making it fun.

![Level editor screenshot](https://raw.githubusercontent.com/wiki/Poobslag/turbofat/images/level-editor.png)

## Left panel: Palette

The left panel provides a palette of pieces which can be dragged to the playfield to the right. The **Rot** button rotates the pieces, while the **Chg** button changes the snack/vegetable blocks into other varieties.

## Center panel: Playfield

The playfield can be edited by dragging pieces from the palette on the left.

Pieces can be erased from the playfield with the right mouse button.

## Right panel: Save and load

The top text field is the scenario name. This should be `kebab-case` and should match the scenario filename. It's never displayed to the user, but is used when storing save data.

The **Open File** button loads a scenario from the file system. The **Open Resource** button loads a scenario from the game's resource files. The **Save** button saves a scenario to the file system.

The **Test** button will let you try out the scenario. When you're in test mode, clicking "Back" will bring you back to the level editor.

## Bottom panel: Json file

All scenario data is stored in json. This text area shows you what will be written to disk. You can manually edit this.

## Exit

The exit button is in the bottom-right corner. Make sure to save your changes first.

# File format

Scenarios are stored in json files which define things how you win, how you lose, what types of pieces you're given, special scoring criteria and other obstacles.

## Current implementation

  * **blocks-start:** Blocks/boxes which begin on the playfield. `tiles`
  * **blocks-during:** Blocks/boxes which appear or disappear while the game is going on. `clear-on-top-out`
  * **combo-break:** Things that disrupt the player's combo. `veg-row`
    * `pieces 0`, `pieces 1`, `pieces 999999`: Combo breaks if you drop this many pieces without continuing your combo. A value of '0' means you can't build combos. _(Default: pieces 2)_
  * **finish-condition:** How the player finishes. When the player finishes, they can't play anymore, and the level just ends. It should be used for limits such as serving 5 customers or clearing 10 lines.
    * **finish-condition.type:** `customers`, `lines`, `pieces`, `score`, `time-over`
    * **finish-condition.value:** `5`, `60`, `1000`
  * **level-ups:** Requirements to level up and make the game harder.
    * **level-ups.type:** `lines`, `time-over`
    * **level-ups.value:** `5`, `60`, `1000`
    * **level-ups.level:** `1`, `A6`, `FB`
  * **lose-condition:** How the player loses. For some scenarios, the player might lose in the middle of a level if they don't make enough blocks, or don't play quickly enough.
    * `top-out 1`, `top-out 999999`: Player loses if they top out too many times. _(Default: top-out 3)_
    * `finish-on-lose`: If the player loses, the 'finish' screen is shown and it is not recorded as a loss. Used for sandbox modes.
  * **other:** Rules which are unique enough that it doesn't make sense to put them in their own groups.
    * `tutorial`, `after-tutorial`
    * `start-scenario ultra-normal`: When the scenario is started, a different scenario is swapped in instead. Used for tutorials.
    * `no-clear-on-finish`: When finishing the level, don't do the usual final all-clear animation.
  * **piece-types:** The selection of pieces provided to the player.
    * `piece-j`, `piece-l`, `piece-o`: Pieces which provided during a scenario.
    * `start-piece-j`, `start-piece-l`, `start-piece-o`: Pieces provided at the start of a scenario. If multiple pieces are specified, they're shuffled.
  * **rank:** Tweaks to rank calculation. `box-factor`, `combo-factor`, `top-out-penalty`, `hide-results`, `success-bonus`, `unranked`
  * **score:** Rules for scoring points. `veg-row 5`, `veg-row 15`, `snack-all 0`, `snack-all 1`, `cake-all 2`
  * **start-level:** The speed level the player starts on. `0`, `A5`, `FA`
the player with the expectation of them getting 150 lines. That '150 lines' is the lenient value. `100`, `200`, `500`
  * **success-condition:** How the player succeeds. When the player succeeds, there's a big fanfare and celebration, it should be used for accomplishments such as surviving 10 minutes or getting 1,000 points.
    * **success-condition.type:** `customers`, `lines`, `pieces`, `score`, `time-under`
    * **success-condition.value:** `5`, `60`, `1000`
    * **success-condition.lenient-value:** A marathon mode might end when the player clears 1,000 lines, but we only grade 
## Ideas

  * **blocks-start:** `preset`
  * **blocks-during:** Blocks/boxes which appear or disappear while the game is going on. ...stuff which fills empty rows from the top, or from the bottom. `fill-columns-sss000sss`, `fill-columns-000sss000`, `dig-rows 8`, `clear-on-combo-break`
  * **combo-break:** `snack-row`, `cake-row`, `seconds 60`
  * **level-ups:** Requirements to level up and make the game harder.
    * **level-ups.type:** `customers`, `pieces`, `score`
  * **lose-condition:** `block-grade 50`, `combo-grade 70`, `speed-grade 80`
  * **next-queue:** Behavior of the next queue. `untrust 10`, `untrust 50`, `double-l`, `nice-pair 80`
  * **other:** `combo-start 10`, `blocks-visible-after-making-box`, `zwee-rotate-only`
  * **piece-types:**
    * Other quadrominos, `piece-i`, `piece-s`, `piece-z`
    * Vegetable pieces, `veg-j`, `veg-o`, `veg-p`
    * Tiny pieces, `tri-i`, `tri-l`, `di-i`
  * **score:** `cake-jlo 50`
