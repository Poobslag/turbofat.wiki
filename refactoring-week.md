Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

* Extract a common .tscn for Fat Sensei's free roam "chase the player" logic
* `chat-narrator.chat` has an unusual structure, referencing `#narrator#` in the chat lines. Is this valid?
----
* There's no consistency with credits stuff being mixed in with normal stuff, being placed in the 'lava' directory or the 'credits' directory. We should try to make this more consistent.