Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * ProgressBoardSpots calls `remove_child()` without calling `queue_free()` which probably causes some orphans. We should check other `remove_child()` calls in other scripts as well.