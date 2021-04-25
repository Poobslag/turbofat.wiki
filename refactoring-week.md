Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- ChatLibrary currently has 'forced_level_id' which is sort of a relic, can we redesign this?
- Utility/vocabulary for 'replace underscore with hyphens' and vice versa
- ChattableManager shouldn't need to iterate over all nodes in group every frame; it could use a collision or a timer
- Scrutinize code which iterates over all nodes in group; is there a faster way
- PieceChunk and ActivePiece both have the idea of an "oriented piece" which could be pulled out
- editor-json and blocks-start-rules both have code for populating a tilemap from json
- One piece of code (the rainbow logic?) still uses perlin noise; it should use OpenSimplexNoise
- Add a script which empties the /export folder
- SceneTransition could use something more ambiguous than fading, like 'transitioning'. This is slightly more future proof since the transition won't always be a simple fade.
- Creatures should fade in during scene transitions; currently they start out opaque and there are visual artifacts as their body parts become opaque.
- Revisit the relationship between SceneTransition and Breadcrumb. Does this make sense? People call SceneTransition explicitly? Listeners exist on both?
- Revisit the relationship between SceneTransition and SceneTransitionCover. Should it seek out SceneTransitionCover when the scene changes? Does it make sense for SceneTransition to fire these events instead of SceneTransitionCover?
- The main menu and splash screen both have logic for launching the tutorial. Is this redundant? Can we reuse the logic?
- Creature's ChatIconHook and CollisionShape2D have a creature_visuals_path which might not be the best design anymore. Can they listen for something like Creature.creature_visuals being assigned? Or can they just be assigned a creature_visuals directly?
- Creature/chat icon elevation should be a float, not an int
- RestaurantView tries to conditionally scroll to a new creature when a puzzle starts. However, this conflicts with Puzzle._start_puzzle() which resets everyone's DNA.
- FoodItems targeting logic currently runs a costly target point calculation once per-frame per-food. It would be better to cache this, or to distribute it to foods with a shared dictionary instead of a method call.
- restaurant-view.gd has a lot of get_node calls. These should be cached in onready fields.
- Can we reuse more logic between chat-letters.gd 'where is my head' and food-items.gd 'where is my mouth'?
- Puzzle.tscn has some special 'don't load resources' thing going on; is it necessary? Can we remove it?
- Replace 'dialog' chat_selector item with 'chat'
- Exported creature shouldn't have empty chat_selectors
- Centralize 'sensei doesn't gain weight' logic in one place. It could perhaps extend the metabolism logic.
- Why is the ChatLibrary history key assigned separately from ChatscriptParser?
- Change `match(foo)` and `match (foo)` to `match foo`. The parentheses were a holdover from java syntax, but you don't need them.
- Now that all pieces have four rotation states, we may be able to simplify some of our logic which expects pieces to have more or fewer than four.
- Our code inconsistently uses "rotate right", "rotate left", "rotate cw", "rotate ccw", "rotate flip", "rotate twice". Let's adhere to "rotate cw", "rotate ccw" and "rotate 180" everywhere we can.
- Consider changing PuzzleScore's name or splitting it up. It does a lot more than track the score.
- `test-backwards-compatibility.gd` has some copy/paste going on for its load_data functions.
- `_piece_dict` is in two places -- a mapping from strings to piece types. This could be moved into PieceTypes.