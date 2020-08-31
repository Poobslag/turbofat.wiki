Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * Reorder methods in creature-visuals.gd, smooth-path.gd (private methods are intermingled)
  * creature-loader.gd has some repetitive logic for making similar calls to 2, 3, 20 body parts. It could be streamlined into a loop.
  * 'before_creature_arrived' and 'creature_arrived' signals should have less ambiguous names, perhaps 'dna_unloaded' and 'dna_loaded'
  * Pull 'BEGINNER_TUTORIAL_SCENARIO' constant somewhere common.
  * Refactor repetitive 'remove_child', 'add_child' code in `creature-visuals.gd`.
  * Change node groups from kebab-case to snake_case
  * Push MusicPlayer's checkpoints down into the tracks themselves.
  * Organize tests into folders, similar to how demos are organized.
  * CreatureLoader methods are out of order
  * 'BodyColors' could instead be something like 'Belly' or 'BellyColors', for consistency with the creature editor
  * Group up similar alleles: Cheek, Ear, Eye, Horn? Body_rgb, belly_rgb, cloth_rgb, hair_rgb? A lot of these are grouped in multiple places which results in repetitive changes every time we add a new one.
--------------------------------------------------------------------------------
  * Can collar just follow the head programatically? That way we can remove it from all the animations. It would also allow the collar to bounce as the head moves making things look more organic.
  * Create a more extensible way of preferring 'good combos' for DNA stuff like nose/mouth. Currently it's just two if statements, but this could really grow out of hand.
  * EyeZ0/EyeZ1/EmoteEyeZ0/EmoteEyeZ1 should have a common controller, maybe an "eyeManager" or "faceManager". This would make it so that animations could just have one track for "eyeManager.emote_eye_frame = 1" instead of needing four tracks for the four sprites. This also applies to NearArm/FarArm/EmoteArm.
  * Pretty much everything in OverworldUI is related to processing chat messages. This should probably be its own thing. This might also be a good time to rethink ChatHistory/ChatLibrary/etc and think if there's a more intuitive convention for this.
  * CreatureEditor handles shadows in a better way than the other scenes, such as the restaurant and overworld. Change the restaurant and overworld to use this design.
    * Additionally, CreatureShadow could be rewritten to leverage RemoteTransform2D.
  * Split nametag-panel.gd's "reposition next to a chat panel" logic out. It's only used for the chat window, but nametag-panel is used elsewhere.
  * Your instructor's config shouldn't be in puzzle.gd, but in its own creature.json file
--------------------------------------------------------------------------------
  * Refactor the AnimationPlayer so that it doesn't need to set the fatness attributes for 5-10 different nodes, which all just want their 'fatness' property set to a number 1-10. (HeadShadow, ArmShadow, etc)
  * Split 'rolling backup' logic into its own class? It could maybe have a callback method (_load_rolling_save) which it invokes, but this logic could be encapsulated.
  * Change other hyphens in custom json files; 'scenario-foo', "scenario-history", "start-level", "finish-condition", "success-condition"...
  * The same "if not Breadcrumb.trail" logic is performed in multiple places, and could be refactored somewhere common.
  * 'growing' and 'moving' should be states in a state machine for the creature to ensure they don't 'fight'. There's currently some logic in FatSpriteMover for preventing the animations from conflicting, but this logic is probably buggy and should be done a better way.
  * Instead of hard-coding '0.4' in all of the CreatureShadow scales, it could pull this value from the CreatureOutline. (magic '0.4' number should be shared between `Creature/CreatureOutline/TextureRect` and `Creature/ChatIcon`)
  * Level editor can reuse CreatureEditor's "dialog backdrop" node
  * Maybe Creature should have the idea of, "what dialog should i have with you right now?" ...Right now this stuff is in ChatLibrary, but it could be in Creature instead.
--------------------------------------------------------------------------------
  * CreatureEditor currently distinguishes between 'initialize' and 'mutate' but this is unnecessary. It should just launch with a high mutagen value (100%) where the creatures are different.
  * Push CreatureVisuals animations into 'CreatureAnimations' child node. This would keep them together in the scene tree and allow us to remove the 'move_child' calls. We could also push some of the code for managing these animations out of CreatureVisuals and into this new script.
  * ChatIcon shouldn't assign parent to chattable node group; this should be flipped where anything in the chattable node group is assigned a ChatIcon