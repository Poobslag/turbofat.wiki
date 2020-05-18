Scenarios are stored in json files which define things how you win, how you lose, what types of pieces you're given, special scoring criteria and other obstacles.

This wiki page documents the JSON format.

# Current implementation

  * **win-condition:** How the player wins. When the player wins, there's a big fanfare and celebration, it should be used for accomplishments such as surviving 10 minutes or getting 1,000 points.
    * **win-condition.type:** `customers`, `lines`, `pieces`, `score`, `time`
    * **win-condition.value:** `5`, `60`, `1000`
    * **win-condition.lenient-value:** A marathon mode might end when the player clears 1,000 lines, but we only grade the player with the expectation of them getting 150 lines. That '150 lines' is the lenient value. `100`, `200`, `500`
  * **start-level:** The speed level the player starts on. `0`, `A5`, `FA`
  * **level-ups:** Conditions where the speed level changes. For example, a level might require the player to get 200 lines, but after clearing 50 lines it gets much faster.
    * **level-ups.type:** `customers`, `lines`, `pieces`, `score`, `time`
    * **level-ups.value:** `5`, `60`, `1000`
    * **level-ups.level:** `1`, `A6`, `FB`

# Ideas

  * **finish-condition:** How the player finishes. When the player finishes, they can't play anymore, and the level just ends. It should be used for limits such as serving 5 customers or clearing 10 lines.
    * **finish-condition.type:** `customers`, `lines`, `pieces`, `score`, `time`
    * **finish-condition.value:** `5`, `60`, `1000`
    * **finish-condition.lenient-value:** A marathon mode might end when the player clears 1,000 lines, but we only grade the player with the expectation of them getting 150 lines. That '150 lines' is the lenient value. `100`, `200`, `500`
  * **lose-condition:** How the player loses. For some scenarios, the player might lose in the middle of a level if they don't make enough blocks, or don't play quickly enough. `block-grade-50`, `combo-grade-70`, `speed-grade-80`
  * **blocks-start:** Any blocks/boxes which begin on the playfield. `first-two-boxes`
  * **blocks-during:** Any blocks/boxes which appear while the game is going on. `fill-columns-sss000sss`, `fill-columns-000sss000`, `dig-rows-8`
  * **piece-types:** The selection of pieces provided to the player.
    * Normal Turbo Fat pieces, `piece-j`, `piece-l`, `piece-o`, `piece-p`, `piece-q`, `piece-s`, `piece-t`, `piece-u`
    * Other quadrominos, `piece-i`, `piece-s`, `piece-z`
    * Vegetable pieces, `veg-j`, `veg-o`, `veg-p`
    * Tiny pieces, `tri-i`, `tri-l`, `di-i`
  * **next-queue:** Behavior of the next queue. `untrust-10`, `untrust-50`, `double-l`, `nice-pair-80`
  * **combo-break:** How combos are broken. `veg-row`, `snack-row`, `cake-row`, `pieces-1`, `pieces-0`, `pieces-999999`
  * **score:** Rules for scoring points. `veg-row-5`, `veg-row-15`, `snack-all-0`, `snack-all-1`, `cake-all-2`, `cake-jlo-50`
  * **other:** Rules which are unique enough that it doesn't make sense to put them in their own groups. `combo-start-10`, `blocks-visible-after-making-box`, `zwee-rotate-only`