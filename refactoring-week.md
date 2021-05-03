Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- restaurant-view.gd has a lot of get_node calls. These should be cached in onready fields.
- _piece_dict is in two places -- a mapping from strings to piece types. This could be moved into PieceTypes.
- Change match(foo) and match (foo) to match foo. The parentheses were a holdover from java syntax, but you don't need them.
- Add a script which empties the /export folder
- Creature's ChatIconHook and CollisionShape2D have a creature_visuals_path which might not be the best design anymore. Can they listen for something like Creature.creature_visuals being assigned? Or can they just be assigned a creature_visuals directly?
- Now that all pieces have four rotation states, we may be able to simplify some of our logic which expects pieces to have more or fewer than four.
- test-backwards-compatibility.gd has some copy/paste going on for its load_data functions.

- ---------

- Replace 'dialog' chat_selector item with 'chat'
- Centralize 'sensei doesn't gain weight' logic in one place. It could perhaps extend the metabolism logic.
- Exported creature shouldn't have empty chat_selectors
- Creatures should fade in during scene transitions; currently they start out opaque and there are visual artifacts as their body parts become opaque.
- One piece of code (the rainbow logic?) still uses perlin noise; it should use OpenSimplexNoise
- PieceChunk and ActivePiece both have the idea of an "oriented piece" which could be pulled out
- Utility/vocabulary for 'replace underscore with hyphens' and vice versa
- FoodItems targeting logic currently runs a costly target point calculation once per-frame per-food. It would be better to cache this, or to distribute it to foods with a shared dictionary instead of a method call.
- editor-json and blocks-start-rules both have code for populating a tilemap from json
- RestaurantView tries to conditionally scroll to a new creature when a puzzle starts. However, this conflicts with Puzzle._start_puzzle() which resets everyone's DNA.
- Why is the ChatLibrary history key assigned separately from ChatscriptParser?
- Can we reuse more logic between chat-letters.gd 'where is my head' and food-items.gd 'where is my mouth'?
- Puzzle.tscn has some special 'don't load resources' thing going on; is it necessary? Can we remove it?
- The main menu and splash screen both have logic for launching the tutorial. Is this redundant? Can we reuse the logic?
- Consider changing PuzzleScore's name or splitting it up. It does a lot more than track the score.

- ---------

- Scrutinize code which iterates over all nodes in group; is there a faster way
- Revisit the relationship between SceneTransition and SceneTransitionCover. Should it seek out SceneTransitionCover when the scene changes? Does it make sense for SceneTransition to fire these events instead of SceneTransitionCover?
- ChattableManager shouldn't need to iterate over all nodes in group every frame; it could use a collision or a timer
- Revisit the relationship between SceneTransition and Breadcrumb. Does this make sense? People call SceneTransition explicitly? Listeners exist on both?
- ChatLibrary currently has 'forced_level_id' which is sort of a relic, can we redesign this?
