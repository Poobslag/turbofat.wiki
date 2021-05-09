Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Scrutinize code which iterates over all nodes in group; is there a faster way
- Revisit the relationship between SceneTransition and SceneTransitionCover. Should it seek out SceneTransitionCover when the scene changes? Does it make sense for SceneTransition to fire these events instead of SceneTransitionCover?
- ChattableManager shouldn't need to iterate over all nodes in group every frame; it could use a collision or a timer
- Revisit the relationship between SceneTransition and Breadcrumb. Does this make sense? People call SceneTransition explicitly? Listeners exist on both?
- ChatLibrary currently has 'forced_level_id' which is sort of a relic, can we redesign this?
