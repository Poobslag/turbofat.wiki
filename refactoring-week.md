Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* settings-keybinds-control.gd has some big long ugly `$PresetScrollContainer/CenterContainer/VBoxContainer/HardDrop` paths which spill across multiple lines. Can we find a more sensible design here, to get rid of these long lines?
* Gut tests print a few messages we should investigate: `<test-career-rewinder.gd> [Orphans]: 1 new orphan...` `<test-player-save-upgrader.gd> Warn: Float/Int comparison...` `<test-piece-type.gd> [WARNING]: Warn: Float/Int comparison...` `<test-line-clearer.gd> [Orphans]: 1 new orphan in script.`
* When adding a CandyButton to a scene and saving, a lot of unnecessary GradientTexture2D and ShaderMaterial instances are added too. We can revert these with a manual editor step. Can we automate this or prevent it from happening?
----------------------------------------
* Some of our Autoload Singletons like "CreatureEditorLibrary" or "CareerLevelLibrary" could maybe be only loaded in specific scenes? Would this save on resources in some way?