Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- One piece of code (the rainbow logic?) still uses perlin noise; it should use OpenSimplexNoise
- PieceChunk and ActivePiece both have the idea of an "oriented piece" which could be pulled out
- Utility/vocabulary for 'replace underscore with hyphens' and vice versa
- FoodItems targeting logic currently runs a costly target point calculation once per-frame per-food. It would be better to cache this, or to distribute it to foods with a shared dictionary instead of a method call.
- editor-json and blocks-start-rules both have code for populating a tilemap from json
- RestaurantView tries to conditionally scroll to a new creature when a puzzle starts. However, this conflicts with Puzzle._start_puzzle() which resets everyone's DNA.
- Why is the ChatLibrary history key assigned separately from ChatscriptParser?
- Can we reuse more logic between chat-letters.gd 'where is my head' and food-items.gd 'where is my mouth'?
- Consider changing PuzzleScore's name or splitting it up. It does a lot more than track the score.

- ---------

- Scrutinize code which iterates over all nodes in group; is there a faster way
- Revisit the relationship between SceneTransition and SceneTransitionCover. Should it seek out SceneTransitionCover when the scene changes? Does it make sense for SceneTransition to fire these events instead of SceneTransitionCover?
- ChattableManager shouldn't need to iterate over all nodes in group every frame; it could use a collision or a timer
- Revisit the relationship between SceneTransition and Breadcrumb. Does this make sense? People call SceneTransition explicitly? Listeners exist on both?
- ChatLibrary currently has 'forced_level_id' which is sort of a relic, can we redesign this?
