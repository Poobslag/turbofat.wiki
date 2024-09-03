Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* level-select-button.gd has an unnecessary `pass` after `push_warning` call. Maybe other gdscript code has unnecessary `pass` statements as well.
* Consolidate `project/assets/demo/puzzle/levels/career/retired`, `project/assets/demo/puzzle/levels/retired`. Ensure the release toolkit points to the correct path.
* Multiple places use `level-grade-labels.gd`, this could be extracted into a scene
* MusicPlayer and CareerMusic are slightly out of sync, using words like 'menu_music' versus 'chill_music', and 'puzzle_music' versus 'upbeat_music'. We should change 'chill/upbeat' to 'menu/puzzle' globally so they all use the same term.
----
* MusicPlayer and CareerMusic are slightly out of sync, using words like 'bgm_id' versus 'music_id', and sometimes 'song'. We should change 'bgm' and 'song' to 'music' globally so they all use the same term.
* The 'creature saved' signal is a little messy; it is currently only emitted by pressing the save button, and it should probably have a better name like 'creature_save_button_pressed'
* ReleaseToolkit would be nice if you could just hit one button and see the results, sort of like unit tests
----
* We could get rid of a lot of edge cases if "eye_rgb" wasn't a compound property, but instead just had "eye_rgb_0" and "eye_rgb_1"
* Can we get rid of 'SqueakButtonHelper' somehow? How does simplebox gui do it? https://azagaya.itch.io/simplebox-gui