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
