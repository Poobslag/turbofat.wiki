Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

  * CreatureVisuals/MouthAnims1, CreatureVisuals/MouthAnims2 should be a single node, somehow. Maybe it could be loaded/instanced, or maybe it could have a dictionary of anims.
    * Similarly, CreatureVisuals._mouth_animation_player shouldn't be needed. The animation player can listen for a signal.
    * And, the IdleTimer.start_idle_animation_signal should only need to be hooked up once; not three times
  * Push MusicPlayer's checkpoints down into the tracks themselves.
  * Change node groups from kebab-case to snake_case
  * Change other hyphens in custom json files; 'scenario-foo', "scenario-history", "start-level", "finish-condition", "success-condition"...
  * Refactor the AnimationPlayer so that it doesn't need to set the fatness attributes for 5-10 different nodes, which all just want their 'fatness' property set to a number 1-10. (HeadShadow, ArmShadow, etc)
  * Give '_before_creature_arrived', '_after_creature_arrived' signals better names. Maybe stuff like 'before_creature_loaded'
  * Pretty much everything in OverworldUI is related to processing chat messages. This should probably be its own thing. This might also be a good time to rethink ChatHistory/ChatLibrary/etc and think if there's a more intuitive convention for this.
  * Maybe Creature should have the idea of, "what dialog should i have with you right now?" ...Right now this stuff is in ChatLibrary, but it could be in Creature instead.
  * Organize tests into folders, similar to how demos are organized.
  * EyeZ0/EyeZ1/EmoteEyeZ0/EmoteEyeZ1 should have a common controller, maybe an "eyeManager" or "faceManager". This would make it so that animations could just have one track for "eyeManager.emote_eye_frame = 1" instead of needing four tracks for the four sprites. This also applies to NearArm/FarArm/EmoteArm.
  * Reorder methods in creature-visuals.gd, smooth-path.gd (private methods are intermingled)
  * 'CreatureBody 'should reuse the new 'BodyShadows' script, which has much simpler editor integration and avoids needing hard-coded fields.
  * CreatureEditor handles shadows in a better way than the other scenes, such as the restaurant and overworld. Change the restaurant and overworld to use this design.
    * Additionally, CreatureShadow could be rewritten to leverage RemoteTransform2D.
  * Pull 'BEGINNER_TUTORIAL_SCENARIO' constant somewhere common.
  * Level editor can reuse CreatureEditor's "dialog backdrop" node
  * 'before_creature_arrived' and 'creature_arrived' signals should have less ambiguous names, perhaps 'dna_unloaded' and 'dna_loaded'
  * Split nametag-panel.gd's "reposition next to a chat panel" logic out. It's only used for the chat window, but nametag-panel is used elsewhere.
  * The same "if not Breadcrumb.trail" logic is performed in multiple places, and could be refactored somewhere common.
  * CreatureLoader methods are out of order
  * Refactor repetitive 'remove_child', 'add_child' code in `creature-visuals.gd`.
  * Your instructor's config shouldn't be in puzzle.gd, but in its own creature.json file
  * Alphabetize long lists in creature-loader.gd and creature.gd; having them in 'scene order' is unmaintainable
  * Group up similar alleles: Cheek, Ear, Eye, Horn? Body_rgb, belly_rgb, cloth_rgb, hair_rgb? A lot of these are grouped in multiple places which results in repetitive changes every time we add a new one.
  * creature-loader.gd has some repetitive logic for making similar calls to 2, 3, 20 body parts. It could be streamlined into a loop.
  * Create a more extensible way of preferring 'good combos' for DNA stuff like nose/mouth. Currently it's just two if statements, but this could really grow out of hand.
  * CreatureEditor currently distinguishes between 'initialize' and 'mutate' but this is unnecessary. It should just launch with a high mutagen value (100%) where the creatures are different.
  * Can collar just follow the head programatically? That way we can remove it from all the animations. It would also allow the collar to bounce as the head moves making things look more organic.
  * Instead of hard-coding '0.4' in all of the CreatureShadow scales, it could pull this value from the CreatureOutline.
  * Split CreatureVisuals.tscn somehow; it's getting very big (~5,000 lines.) Maybe we could have a scene just for the animations, or just for idle animations, or something like that.
  * Split 'rolling backup' logic into its own class? It could maybe have a callback method (_load_rolling_save) which it invokes, but this logic could be encapsulated.
  * Push CreatureVisuals animations into 'CreatureAnimations' child node. This would keep them together in the scene tree and allow us to remove the 'move_child' calls. We could also push some of the code for managing these animations out of CreatureVisuals and into this new script.
  * 'BodyColors' could instead be something like 'Belly' or 'BellyColors', for consistency with the creature editor
  * 'movement_mode' is currently duplicated on FatPlayer, as well as on Creature. It shouldn't be in two places.
  * magic '0.4' number should be shared between `Creature/CreatureOutline/TextureRect` and `Creature/ChatIcon`
  * 'growing' and 'moving' should be states in a state machine for the creature to ensure they don't 'fight'. There's currently some logic in FatSpriteMover for preventing the animations from conflicting, but this logic is probably buggy and should be done a better way.
  * ChatIcon shouldn't assign parent to chattable node group; this should be flipped where anything in the chattable node group is assigned a ChatIcon
  * Use RemoteTransform for CreatureVisuals?