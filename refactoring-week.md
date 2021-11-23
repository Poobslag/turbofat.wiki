Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- `puzzle-messages.gd` should store nodes in onready fields
- Career mode's level select buttons should mirror `LevelSelectPanel`'s buttons, where it starts with an empty container and adds them one at a time.
- step meter should reuse rank milestones from puzzle.gd