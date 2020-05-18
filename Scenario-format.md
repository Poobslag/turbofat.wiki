Scenarios are stored in json files which define things how you win, how you lose, what types of pieces you're given, special scoring criteria and other obstacles.

This wiki page documents the JSON format.

  * **win-condition:** How the player wins. When the player wins, there's a big fanfare and celebration, it should be used for accomplishments such as surviving 10 minutes or getting 1,000 points.
    * **win-condition.type:** `customers`, `lines`, `pieces`, `score`, `time`
    * **win-condition.value:** `5`, `60`, `1000`
  * **finish-condition:** How the player finishes. When the player finishes, they can't play anymore, and the level just ends. It should be used for limits such as serving 5 customers or clearing 10 lines.
    * **finish-condition.type:** `customers`, `lines`, `pieces`, `score`, `time`
    * **finish-condition.value:** `5`, `60`, `1000`
  * **start-level:** The speed level the player starts on. `0`, `A5`, `FA`
  * **level-ups:** Conditions where the speed level changes. For example, a level might require the player to get 200 lines, but after clearing 50 lines it gets much faster.
    * **level-ups.type:** `customers`, `lines`, `pieces`, `score`, `time`
    * **level-ups.value:** `5`, `60`, `1000`
    * **level-ups.level:** `1`, `A6`, `FB`
