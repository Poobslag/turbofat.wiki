Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* When adding a CandyButton to a scene and saving, a lot of unnecessary GradientTexture2D and ShaderMaterial instances are added too. We can revert these with a manual editor step. Can we automate this or prevent it from happening?
----------------------------------------
* Some of our Autoload Singletons like "CreatureEditorLibrary" or "CareerLevelLibrary" could maybe be only loaded in specific scenes? Would this save on resources in some way?