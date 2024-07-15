Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* MoneyLabel has a signal method `func on_...` which should be `func _on_...`
* Alphabetize "extract_localizables_from" stuff in `extract-localizables-button.gd`
* Comment tweaks:
  * `chatscript-table-demo.gd` documents a dictionary key as `(Creatures.Mood)` in contrast with other places which say `(int) Enum from Creature.Mood`
  * `pinup-scrollers.gd` mentions `an enum from` instead of just `enum from` ... there are probably other small deviations from our comment conventions elsewhere as well
  * wallpaper-border.shader's header comment is below `shader_type` where most shader's header comments are above `shader_type`.
  * Some of our code documents keys/arrays as `(Array)` instead of a more specific `(Array, int)` or other types.
* A lot of tweens like `ProgressBoardPlayer` and `ProgressBoardClock` are onready variables, when I don't think they need to be
* CandyButtons 'ButtonShape' and 'ButtonColor' are kind of wordy. How about 'Pattern' and 'Hue'?
* PracticeMenu's VBoxContainer should be within 'Panel'. Panel should be called 'DropPanel'.
* SfxDeconflicter has some redundant code specifying `not player is AudioStreamPlayer2D and not player is AudioStreamPlayer2D`
----------------------------------------
* "HoverSound" is in about 8 different places, which means if we want to change something like its volume it's very hard to do. Can we extract this somehow?
* We have multiple 'assign_default_dialog_dir' methods floating around which is confusing, especially since one is a reusable utility method which is never reused.
* A few places like `landmark.gd` and `chalkboard-title.gd` could preload values in constants. Would this be better for performance or memory?
* The level editor wiki page should specify defaults. For some options like `blocks_during.shuffle_filled_lines: bag, none, slice`, it's unclear what the default value would be, and tracking it down involves going through a lot of code.
* Extract common enums from CandyButtonH3, CandyButtonH4
----------------------------------------
* The level editor saves levels in a slightly different order than most of them are currently stored, resulting in churn if we open a level file and then save it. We should re-save all files with the level editor order.
* Can we reuse LayoutContainer in more places? I remember trying to keep things manually centered for some reason, and it was difficult.
* Different sizes of candy buttons have a lot of copy/paste code for things like "make us blue if we're hovered" which could probably be cleverly extracted into helper child nodes
----------------------------------------
* settings-keybinds-control.gd has some big long ugly `$PresetScrollContainer/CenterContainer/VBoxContainer/HardDrop` paths which spill across multiple lines. Can we find a more sensible design here, to get rid of these long lines?
* Gut tests print a few messages we should investigate: `<test-career-rewinder.gd> [Orphans]: 1 new orphan...` `<test-player-save-upgrader.gd> Warn: Float/Int comparison...` `<test-piece-type.gd> [WARNING]: Warn: Float/Int comparison...` `<test-line-clearer.gd> [Orphans]: 1 new orphan in script.`
* When adding a CandyButton to a scene and saving, a lot of unnecessary GradientTexture2D and ShaderMaterial instances are added too. We can revert these with a manual editor step. Can we automate this or prevent it from happening?
----------------------------------------
* Some of our Autoload Singletons like "CreatureEditorLibrary" or "CareerLevelLibrary" could maybe be only loaded in specific scenes? Would this save on resources in some way?