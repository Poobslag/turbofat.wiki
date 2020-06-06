Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

* PieceManager.StretchMap should use PieceTileMap
* Can you leverage 'node groups' anywhere? You've never used them.
* Move res://src/main/default_env.tres into /src/main/world
* EmoteAnims's transition tree seems a lot like an AnimationTree. Should it use one?
* When transitioning from an 'eye anim mood' to another 'eye anim mood', maybe it shouldn't worry about tweening the eyes. If we do this change, we might be able to get rid of the other custom transitions.
