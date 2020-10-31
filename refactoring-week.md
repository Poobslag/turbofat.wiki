Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * A few places have similar 'if not Breadcrumb.trail' logic, can we pull this out?
  * Improve Piece Queue logic to precalculate valid piece arrangements. This would allow us to remove the "try 48 times and then give up" logic -- we could 1,000+ piece arrangements and cycle between them at runtime.
  * 'CreatureQueue' could be its own thing, instead of piggybacking on Global.
  * Push 'refresh_customer_name', 'refresh_player_name' in RestaurantView down into nametag nodes to keep the top-level scene script smaller
  * Maybe all 'after_piece_written' signals could go through PuzzleScore? They're currently in two places. Maybe that makes sense but maybe not.
  * The 'LoseCondition' logic could use a milestone, perhaps -- that way you could have levels with strange criteria like "Earn $500 in fewer than 50 pieces." Those kinds of levels might not be interesting, since they're functionally identical to "Earn as much money as you can in fewer than 50 pieces," just with an arbitrary rank cutoff. So maybe not.
  * Reuse logic between CreatureEditor and CreatureLoader.random_def()
  * CreatureDef should store 'min_fatness', not 'fatness'. CreatureEditor should write 'min_fatness' too.
  * Remove redundant 'how to render hard locked worlds' logic. These used to be selectable in the level select menu, but they're not selectable anymore.
  * OtherRules field order could be more predictable; maybe alphabetical (as well as other rules scripts)
  * Tutorials should reset combo on section clear; then we can remove the 'combo clearing' property of the levels.
  * DnaLoader is emitting a signal on CreatureVisuals which is unusual.
  * .ogg file names and node names should reflect song titles. They don't have to be one-to-one but it should at least be similar (247-beats.ogg)
  * ComboTracker.combo is redundant with PuzzleScore. We shouldn't store this in two places.