Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * Split 'rolling backup' logic into its own class? It could maybe have a callback method (_load_rolling_save) which it invokes, but this logic could be encapsulated.
  * 'growing' and 'moving' should be states in a state machine for the creature to ensure they don't 'fight'. There's currently some logic in FatSpriteMover for preventing the animations from conflicting, but this logic is probably buggy and should be done a better way.
  * Maybe Creature should have the idea of, "what dialog should i have with you right now?" ...Right now this stuff is in ChatLibrary, but it could be in Creature instead.
--------------------------------------------------------------------------------
  * ChatIcon shouldn't assign parent to chattable node group; this should be flipped where anything in the chattable node group is assigned a ChatIcon
  * Rewrite CreatureShadow to leverage RemoteTransform2D.
  * ~~Can collar just follow the head programatically? That way we can remove it from all the animations. It would also allow the collar to bounce as the head moves making things look more organic.~~ (this could work sometimes when facing forward, but not when facing backwards.)
  * ~~Pretty much everything in OverworldUI is related to processing chat messages. This should probably be its own thing. This might also be a good time to rethink ChatHistory/ChatLibrary/etc and think if there's a more intuitive convention for this.~~ (there's already a ChatUi. I could extract an OverworldChatManager or something similar, but many places listen for events like chat_started which would either need to be relayed, or they'd need to dig into the guts of OverworldUI to listen to different nodes. I think I actually like the current design better than the ideas I have for refactoring it.)
