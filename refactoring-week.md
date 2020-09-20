Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * A few places have similar 'if not Breadcrumb.trail' logic, can we pull this out?
  * Improve Piece Queue logic to precalculate valid piece arrangements. This would allow us to remove the "try 48 times and then give up" logic -- we could 1,000+ piece arrangements and cycle between them at runtime.
  * Our code alternates between 'level' and 'scenario' randomly, which is confusing. Maybe we could change 'level' to 'speed' or 'piece-speed', and 'scenario' to 'level'.
  * 'CreatureQueue' could be its own thing, instead of piggybacking on Global.
  * Push 'refresh_customer_name', 'refresh_player_name' in RestaurantView down into nametag nodes to keep the top-level scene script smaller
  * Reuse logic between CreatureEditor and CreatureLoader.random_def()
  * CreatureDef should store 'min_fatness', not 'fatness'. CreatureEditor should write 'min_fatness' too.