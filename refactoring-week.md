Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* When running the exported Windows build, we see a 'Resources still in use at exit' error. Apparently this is related to `poof-sprite.gd`, or perhaps `string-utils.gd`, or it could just be a bug where scripts aren't unloaded. We should explore it.