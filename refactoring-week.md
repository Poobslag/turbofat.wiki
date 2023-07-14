Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * Creature throws errors when tool scripts are on, it would be nice if it was silent
  * `Shark.eat()` is messy; it has about four other prerequisite methods. Some must be called beforehand, and some must be called afterwards. Some consistency would be nice here.
  * Initial hard drop/soft drop DAS doesn't appear to emit rocket drop/squish move signals reliably. This was most notable in 6a008bad before the 'only emit squish signals if necessary' bug fix -- these squish signals weren't being emitted by initial DAS. This doesn't appear to cause any bugs that I can tell, but it's still surprising/confusing behavior.