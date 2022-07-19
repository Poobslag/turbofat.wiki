Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * The `level_started` signal for the PracticeMenu's level select panel is a poor choice of names. It needs to differentiate between clicking the level once to select it, and clicking it twice to "select it select it" -- but maybe words like `highlighted` and `chosen`, or `selected` and `picked` or something like that
  * Instead of RegionSelectMenu tracking the last region button added
  * Combine `LevelSelectButton.level_coluimn_width` and `LevelSelectButton.rect_min_size.x`. They do the same thing.
  * Region buttons have `name text` but level buttons have `level title`. These are the same thing and should have similar names.
  * Move `level-lock`/`level-library`/others out of UI folder. They are not UI related.
  * Rename `OtherRegions` and `LevelLibrary` to be in sync with each other
  * There is a copy/pasted `speed_matrix` in two places. This could be moved to PieceSpeeds.
  * Scrutinize usage of `user` in comments. Do we mean player in some of these places?
  * Scrutinize `## key:` entries to ensure they have type hints
  * Instead of hard-coding the rank mode's button colors in code, levels could have an optional button color property
  * Maybe a centralized place for grade colors. Right now the green and yellow grade colors are copy/pasted
  * Extract a method in LevelHistory for 'is_level_successful', we already do it in RegionInfoPanel and PagedRegionButtons
  * Extract a common node for Tutorial's level panel and PracticeMenu's level panel