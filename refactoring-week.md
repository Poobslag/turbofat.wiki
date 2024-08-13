Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* We could get rid of a lot of edge cases if "eye_rgb" wasn't a compound property, but instead just had "eye_rgb_0" and "eye_rgb_1"
* Multiple places use `level-grade-labels.gd`, this could be extracted into a scene