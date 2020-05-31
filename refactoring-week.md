Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

Significant refactorings get issues assigned to them (e.g [#110](https://github.com/Poobslag/turbofat/issues/110), [#60](https://github.com/Poobslag/turbofat/issues/60)) but smaller refactorings are important too. We don't generate issues for smaller refactorings but we collect them here where they can be reviewed during refactoring week. While the order isn't very important, especially fun/interesting/impactful refactorings should be at the top so they're worked first.

* 'sentence_label.gd' uses a crappy design with 5 different sized labels which alternate between visible/invisible. 'chat_choice.gd' uses a cool design with a label which changes its font dynamically. Change SentenceLabel to use a similar design to ChatChoice, with a single label.
* reorganize assets/src
  * move all materials into /assets or /src? they're current split into both folders. [GDQuest suggests](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/) /assets should have shared files like images, sounds, music, text produced outside Godot. /src should have all scenes and GDScript files which are all part of the source.
    * /src/main/... should have main code
    * /assets/main/... should have main assets
    * /assets/demo/... should have some stuff. you have demo assets now
    * these folders should be symmetric
  * customer tweaks:
    * split 'restaurant stuff' off of customer? chime sounds? Move customer out of 'restaurant' as well.
    * change "Customer" name to something more generic, as it applies to turbo as well
    * customer_left/customer_arrived signal names should be more generic?
  * Reorganize assets/source into more granular directories. There are a lot of chat assets in /src/ui and /assets/ui, which could have their own subfolders.
* Scenario settings should be used universally by puzzle, rank tracker, whatever. We should get rid of any sort of connecting logic between those two mechanisms; they should just be tied together.
  * Need to massively restructure Scenario/Puzzle and child classes. We need to think about what it means for these to be run independently and whether that provides any benefit. Merge them all into scenario and then pull them out again as it's helpful or necessary.
* Rethink `launched_scenario_name` kludge. Currently the tutorial involves transitioning through many scenarios in a row. To ensure the player's score gets recorded as `beginner-tutorial-0`, we store the original launched scenario in `launched_scenario_name`. Maybe there are cleaner ways to do this. If nothing else, this functionality of launching a scenario and assigning the launched_scenario_name could go in a utility method. But, I think we can probably do better.
* Multi-line arrays, dictionaries should have trailing comma. This makes it easier to append items.
* `PlayerData.scenario_history` should be its own class, `scenario-history.gd`
* Refactor ScenarioSettings string parsing logic to do something like, `if p.has_key(string, "veg-row"): veg_points = p.value_int()`
* turbo's physics should respect the global gravity variable instead of using an arbitrary constant
* Split 'Utils' from 'Global'. Utils can have utility methods.
* chat_choice has a text area with no contents for layout reasons...? It should just use a panel
* seat should be given a customer; shouldn't "own" a customer
* there shouldn't be a customer 0; customer 0 should be a marker for, "the feature is absent", like it is for horns
* Theme buttons/font with a UI theme, instead of individual fonts
* Refactor 'chat choice' logic using [groups](https://docs.godotengine.org/en/3.2/classes/class_scenetree.html#class-scenetree-method-call-group). Can we use this groups feature anywhere else?
* PuzzleScore has a lot of granular events, "Score changed", "Bonus score changed", "Lines changed", "Customer score changed" which are causing problems because of how they interact. It might be simpler just to have a single "Score changed" which combines all of these.
* Playfield.write_piece shouldn't return true; its caller should just query `remaining_line_clear_frames` or call a method like `is_clearing_lines` afterwards.
* PieceManager shouldn't use is_action_pressed in physics_process, as this circumvents the 'input event' mechanism. It should override _unhandled_input and process events there.
* push code out of Customer into child objects (mouth animation player, eye animation player)
  * mouthAnimationPlayer should react to facing signal to adjust animation
  * eyeAnimationPlayer should react to facing signal to adjust animation
  * bodySprite should react to 'property change' signal to update
* You can use stepify(angle, PI/2) to get the up/down/left/right instead of dot product
* PieceManager.StretchMap should use PieceTileMap
* southwest/northeast frame convention should be followed by mouths as well, to simplify parts of customer.gd. So instead of (1, 2, 3, 4, 5, 6) corresponding to forward, and (7, 8, 9, 10, 11, 12) corresponding to backwards, the forward mouths would be something like (1, 3, 4, 5, 6, 7) just so that a backward-facing mouth can go in slot 2.
* replace "cornermap" with a more traditional autotiled spritesheet
* PlayfieldFx uses 7 colored lights for its rainbow lights. It could just use 12 colored lights for all of the food items and rainbow lights, then it wouldn't need to modulate.
* Can you leverage 'node groups' anywhere? You've never used them.
* score, lines, time, etc could be pushed out of Scenario into 'goal type' objects. There could be a class whose entire responsibility is checking whether the player's met a goal. This would be similar in design to the new ComboTracker class.
* Use Vector.move_toward to control character movement, instead of manually adding/clamping vectors
* ChatUi has a 'ChatAppearance' which is populated using a 'accent_def', these terms should be more homogenous. Maybe something like 'ChatTheme' and 'chat_theme_def'.
* Turbo is slightly hunched forward when facing away from the camera; pull her head back? Or alternatively, maybe just don't let her face away from the camera unless she's moving?
* Playfield is pretty big. The idea of maintaining its tilemap and the 'boxint' stuff could be pushed down into its tilemap.
* Move $Turbo/Label into OverworldUi? Maybe just have a framework for toggleable labels?
* We use 'chat_started' and 'chat_ended' in some places, and 'pop_out_completed' in other places. This language should be consistent. We also alternate between 'chatter' and 'interactable' which are conceptually the same thing, maybe 'chatter' and 'chattable'?
* Can we use scene singletons so that we don't have to pass things like $OverworldUi and $Turbo around?
* 'line_cleared' signal should be 'lines_cleared'
* 'playfield' and 'score' should have a better relationship. There should probably be something like a 'ScoreDisplay' scene which displays the contents of a global score property which it listens to.
* Ensure our code uses consistent language for the idea of a sequence of chats versus a single chat line. maybe "dialog/chat_line", or "chat_sequence/chat_line", or "dialog_tree/dialog_item", something like that
* chat_json and customer_definition have similar concepts; looking up something for a specific person. They should share an underlying mechanism or pattern
* Customer.play_door_chime can throw errors if you enter/exit a puzzle too quickly. We could resolve this by using something like an AnimationPlayer to kick off these two timed events.
* EmoteAnims's transition tree seems a lot like an AnimationTree. Should it use one?
* When transitioning from an 'eye anim mood' to another 'eye anim mood', maybe it shouldn't worry about tweening the eyes. If we do this change, we might be able to get rid of the other custom transitions.
* AnimationPlayer reuses AudioPlayback players with different streams. Maybe we should follow this same pattern in other places, such as munch/combo sounds, or other places where we have 5 or more AudioStreamPlayers to avoid having so many.