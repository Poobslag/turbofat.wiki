Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- Career mode's level select buttons should mirror LevelSelectPanel's buttons, where it starts with an empty container and adds them one at a time.

----------

- Consolidate 'Suppress SFX' mechanisms. There's currently no way to suppress mood noises, and there's a few mechanisms for 'suppress walking noises', 'suppress one kind of noise just for one frame', but these should all be the same
- The circles in career mode's chalkboard map could just be another landmark type. This would prevent some edge cases which currently have to do special things for the first landmark.
- Push line logic into child of ChalkboardMapRow
- Push map logic into child of CareerWin
