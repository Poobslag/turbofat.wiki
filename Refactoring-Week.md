Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring Backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

* 'sentence_label.gd' uses a crappy design with 5 different sized labels which alternate between visible/invisible. 'chat_choice.gd' uses a cool design with a label which changes its font dynamically. Change SentenceLabel to use a similar design to ChatChoice, with a single label.
* move all materials into /assets or /src? they're current split into both folders. [GDQuest suggests](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/) /assets should have shared files like images, sounds, music, text produced outside Godot. /src should have all scenes and GDScript files which are all part of the source.
  * /src/main/... should have main code
  * /assets/main/... should have main assets
  * /assets/demo/... should have some stuff. you have demo assets now
  * these folders should be symmetric
* customer tweaks:
  * split 'restaurant stuff' off of customer? chime sounds? Move customer out of 'restaurant' as well.
  * change "Customer" name to something more generic, as it applies to turbo as well
  * customer_left/customer_arrived signal names should be more generic?
* 'Premult Alpha' seems to give us better visual quality than 'fix alpha border', we should be using this everywhere.
* seat should be given a customer; shouldn't "own" a customer
* Sprite sheets
  * should we be trimming sprite sheets? or have trimmed/untrimmed versions? they're very big (8,000x2,000) but could be very small (500x500).
  * Should sprite sheets be powers of two? If we avoid padding them, they could be 1024x2048 instead of weird numbers like 1026 x 2053. This [increases compatibility with older graphics cards](https://gamedev.stackexchange.com/questions/26187/why-are-textures-always-square-powers-of-two-what-if-they-arent) and may have performance benefits.
* there shouldn't be a customer 0; customer 0 should be a marker for, "the feature is absent", like it is for horns
* Theme buttons/font with a UI theme, instead of individual fonts
* Refactor 'chat choice' logic using [groups](https://docs.godotengine.org/en/3.2/classes/class_scenetree.html#class-scenetree-method-call-group). Can we use this groups feature anywhere else?
* PieceManager shouldn't use is_action_pressed in physics_process, as this circumvents the 'input event' mechanism. It should override _unhandled_input and process events there.
* push code out of Customer into child objects (mouth animation player, eye animation player)
  * mouthAnimationPlayer should react to facing signal to adjust animation
  * eyeAnimationPlayer should react to facing signal to adjust animation
  * bodySprite should react to 'property change' signal to update
* southwest/northeast frame convention should be followed by mouths as well, to simplify parts of customer.gd. So instead of (1, 2, 3, 4, 5, 6) corresponding to forward, and (7, 8, 9, 10, 11, 12) corresponding to backwards, the forward mouths would be something like (1, 3, 4, 5, 6, 7) just so that a backward-facing mouth can go in slot 2.
* replace "cornermap" with a more traditional autotiled spritesheet
* Use Vector.move_toward to control character movement, instead of manually adding/clamping vectors
* ChatUi has a 'ChatAppearance' which is populated using a 'accent_def', these terms should be more homogenous. Maybe something like 'ChatTheme' and 'chat_theme_def'.
* Reorganize assets/source into more granular directories. There are a lot of chat assets in /src/ui and /assets/ui, which could have their own subfolders.
* Turbo is slightly hunched forward when facing away from the camera; pull her head back? Or alternatively, maybe just don't let her face away from the camera unless she's moving?
* Move $Turbo/Label into OverworldUi? Maybe just have a framework for toggleable labels?
* We use 'chat_started' and 'chat_ended' in some places, and 'pop_out_completed' in other places. This language should be consistent. We also alternate between 'chatter' and 'interactable' which are conceptually the same thing, maybe 'chatter' and 'chattable'?
* Can we use scene singletons so that we don't have to pass things like $OverworldUi and $Turbo around?
* Ensure our code uses consistent language for the idea of a sequence of chats versus a single chat line. maybe "dialog/chat_line", or "chat_sequence/chat_line", or "dialog_tree/dialog_item", something like that
* chat_json and customer_definition have similar concepts; looking up something for a specific person. They should share an underlying mechanism or pattern
* EmoteAnims's transition tree seems a lot like an AnimationTree. Should it use one?
* When transitioning from an 'eye anim mood' to another 'eye anim mood', maybe it shouldn't worry about tweening the eyes. If we do this change, we might be able to get rid of the other custom transitions.
* AnimationPlayer reuses AudioPlayback players with different streams. Maybe we should follow this same pattern in other places, such as munch/combo sounds, or other places where we have 5 or more AudioStreamPlayers to avoid having so many.