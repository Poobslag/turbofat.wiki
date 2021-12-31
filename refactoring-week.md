Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- `puzzle-messages.gd` should store nodes in onready fields
- Career mode's level select buttons should mirror `LevelSelectPanel`'s buttons, where it starts with an empty container and adds them one at a time.
- step meter should reuse rank milestones from puzzle.gd
- Move moods into Creatures.Mood or Moods.Mood or somewhere else. They're not specifically for chat events, sometimes characters just emote
- Consolidate 'Suppress SFX' mechanisms. There's currently no way to suppress mood noises, and there's a few mechanisms for 'suppress walking noises', 'suppress one kind of noise just for one frame', but these should all be the same
- Money icon should have a control with a nested sprite to avoid UI issues with scaled controls
- ObstacleManager could have an 'add_obstacle' method, or ways of interacting with the _obstacles node
- `settings-menu.gd` references some long paths for things like `$Window/UiArea/Bottom/HBoxContainer/VBoxContainer3/Spacer`. These should be handled by the child component (`Bottom`?) and initialized in an `onready` variable.
- delint script should check gut 'tests' string (this was merged by mistake with a bad value)
- A few places use `## Key:` in comments, which is inconsistent
- The name `AfterLinesClearedPhaseCondition` should be singular; it's incongruent with the json `after_line_cleared` config string
- `project/src/main/puzzle/level/phase-conditions.gd` has some returns in the middle of long methods, for error/warning conditions.
- CareerWin could push some logic into children -- specifically to avoid absurd node paths like `$Chalkboard/VBoxContainer/ServedStepsRow/HBoxContainer/Served/HBoxContainer/Control/TextureRect`
- ScrewportTexRect should be its own scene, so configuration like "Mouse.Filter -> Ignore" can be specified in one place instead of three places
- Reimplement menu-world-mover.gd using a Camera2D
- Prefer Vector2.ZERO where possible, instead of Vector2(0, 0)
- The circles in career mode's chalkboard map could just be another landmark type. This would prevent some edge cases which currently have to do special things for the first landmark.
- Map data shouldn't be hard-coded in the chalkboard map. It should be parsed from the career json.