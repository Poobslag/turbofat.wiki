# Development milestones

These milestones represent big pieces I'd like to implement so this starts feeling more and more like a complete game. This doesn't include other improvements like animations, sound effects, music, joystick support, performance and framework upgrades. These other improvements can be done at any point during development so they're not a part of the road map. But, they're also very important, and we'll handle them gradually with an attempt to front-load the ones which pose the greatest risk.

Later milestones represent steps necessary to truly call the game "complete" and get to where we can distribute or sell it.

✅ **(v0.04) Block Dropping Vertical Slice, April 2020:** Vertical slice of the block-dropping portion of the game. Players can move/rotate pieces, clear lines, form boxes and score points. Players can experience and understand the mechanics of the game, and get a glimpse of the style we're going for.

✅ **(v0.06) Overworld Vertical Slice, June 2020:** Vertical slice of the overworld portion of the game. Players can walk around in an overworld environment and talk to people. Players can launch 3 different scenarios by talking to different customers and answering a "yes/no" type prompt. Completing scenarios earns money. Players can experience and understand the overall progression of the game.

✅ **(v0.07) Pre-porting to different platforms, July 2020:** Experimenting with HTML5 has altered my plans for the game. HTML5 support is 90% there but requires a different design, specifically it requires replacing the 3D overworld with something else. We should also test the game on mobile platforms to see if there are any other similar hurdles which will require a radical design change.

**(v0.09) Feature-complete characters, community development, September 2020:** Addition of remaining key aspects of characters: Multicolored characters, improved shadows, additional facial features, multiple tiers of dialog (chapter dialog, character dialog, filler), personality archetypes, vocal quirks. Players can interact with 3 different fully fleshed-out characters. Creation of a character editor and Discord server to encourage community involvement.

**(v0.11) Feature complete scenarios and HTML5 pre-alpha, November 2020:** Overworld is replaced with a series of levels featuring unique intro/outro dialog, cutscenes, and gameplay mechanics. Players can now experience all of the different pieces which will be in the final game. This includes the first implementation of a progression gate: earn enough money and unlock a new environment with different, harder customers. This also includes about 8 fully fleshed-out characters, and a 'tower of trials' where experienced players can climb in rank. An HTML5 pre-alpha (on itch.io, newgrounds) shows off all of this functionality, including a way to jump into the gameplay quickly (practice mode?). Development of other communities depending on v0.09's reception (Website? Mailing list? Subreddit? Facebook?)

**(v0.12) Solidify new-player experience, December 2020:** Design the first 30 minutes of the game: additional tutorials, first progression gate, dialog, story. This could be looked at as a demo. This would be a good time to show off the game to people who haven't played before to see if the tutorial stands on its own.

**(v0.53) First Alpha, March 2021:** Finish the remaining "main line" progression gates: opening a restaurant, hiring staff, opening additional restaurants, becoming the ultimate chef. Main game should be feature complete from tutorial to credits.

**(v0.75) First Beta, May 2021:** Implement alternate "expert" progression gates, and very hard levels. Add features for skipping the starting levels, skipping dialog, making the game more appealing for people who've played it before or mastered it. Post-game should be complete from tutorial to alternate ending, through both paths (the newgame+ path and the elite player path).

**(v0.77) Publishing, Hype, July 2021:** Porting to different platforms, app stores. Achievements, pricing, licensing. Bugfixes, refactoring, performance improvements, polish, improved assets, improved dialog, additional music. Developing gameplay trailers, building buzz. Building/interacting with community, adding requested 'nice to have' features.

**(v1.00) 1.0, September 2021:** Additional bugfixes, refactoring, performance improvements, polish, improved assets, improved dialog, additional music. Building/interacting with community, adding requested 'nice to have' features.

## Current Milestone (v0.09)

### July 1 - July 31

Improving creature appearance, creature behavior on the overworld

  - (M) #50 Creature's body shouldn't have so many shadows, especially when he grows
  - (M) #53 Some creatures should have different belly colors
  - (S) #326 Overworld should feature fat creatures, too
  - (S) #36 Minor enhancements to creature ambient appearance
  - (M) #52 Additional visual polish for fat creatures
  - (M) #424 Add some ambient creature animations

----

  - (S) #325 Overworld creatures should be able to walk around
  - (L) #327 Movement animations for fat overworld creatures

----

  - (S) Mobile controls should fill in the 'black borders' when resized 
  - (M) Add portrait mode for mobile (gameplay portion only)

These last few stories depend on how the month is progressing. If it's going well they would be fun to pick up.

  - (M) #257 Consider incorporating 'animalese' chat sounds
  - (L) #417 Additional creature types: imps (with noses, tails)

### August 1 - August 30

Adding the first 'fully fleshed out characters' with personalities and interesting/amusing dialog. Adding a creature editor where others can do the same.

  - (M) #275 Vertical slice of a more fun, engaging UI

----

  - (M) #420 Add conversation hierarchy logic (for one character)
  - (L) #407 Leverage tracery (or something similar) for generated dialog
  - (L) #421 Add one 'fully fleshed out character'

----

  - (L) #414 Player can edit creature appearance in an editor
  - (S) #415 Player can import new creatures into their overworld
  - (S) #416 Player can remove creatures from their overworld
  - (L) #422 A character's dialog can be fully authored in the creature editor
  - (L) #423 Create two more fully fleshed-out characters, authored in the creature editor

These last two stories depend on how the month is progressing. If it's going well, we can complete them early and maybe use these parts when creating new creatures. If it's going poorly, they could fall off.

  - (M) #418 Additional creature types: beaky bugs (with wings)
  - (M) #419 Additional creature types: rodents (tiny)

### Legend

  - (S): A productive morning
  - (M): A productive day
  - (L): A few busy days

# Community milestones

A community can't develop around a game that doesn't exist, so the first priority is getting the game to a playable state. But once that's established, we need to be proactive about getting people interested in the game.

## Feature-complete characters

After the character framework is complete, and characters can have meaningful conversations and personalities with varied appearances, we can start trying to form a community of people who want to make their mark in the game world.

1. Open up Subreddit
1. Open up Discord
1. Post message to fan communities, 'An open-source game needs an open-source universe, so I've released an editor where you can design and write your own monsters. They'll go in my game Turbo Fat when it gets released. Send me your cool creations!' (Discord, Twitter)
    * (Link to the discord)
1. If the editor is too limiting, let me know what you wanted to make. Maybe I can add it! And if you want to show off your creations, join the Turbo Fat subreddit or the Turbo Fat discord! (Discord, Twitter)

You probably be cautious about sharing this message with the general gaming public, because 1: your game won't be ready for casual play yet and 2: to skeptics it looks like you're trying to get other people to make your game for you. (Which you kind of are.) You don't want to poison the well.

## HTML5 pre-alpha

After the HTML5 pre-alpha is in place (itch.io, newgrounds, elsewhere), we can start soliciting feedback from the Tetris, Puyo, and PPL communities -- people who are passionate about puzzle games mechanically. We **shouldn't** start soliciting feedback from the general public yet as the game will still be in a state where it's not fun for casual play.

1. Post message to Tetris subreddits, 'I'm making a free open-source puzzle game, Turbo Fat! Here's a link to it. It isn't Tetris but I need Tetris pros to tell me if the game is too easy, too hard, or just not fun.'
1. Share game with Twitch Tetris streamers you're close to
1. Share game on Twitter, #tetris #gamedev #turbofat.

Be very up-front, the full game will be free and open-source, and the full game will be for sale on Steam.

## Porting to app stores

A few months prior to 1.0, we'll port the game to various app stores (Apple store, Play store, Steam) to solicit feedback and fix any portability bugs.

## Trailers

We'll hire some people on fiverr (or somewhere) to edit together some game trailers for us. Maybe a few different ones
  * An apologetic trailer where we talk about how mechanically, the game is just a mess
  * A cool trailer where we talk about how mechanically, the game is very unique
  * Both trailers will emphasize that the game is free, open source, made with Godot

## Twitch

We'll hire some streamers on Twitch to try out our game on stream and provide feedback. This will be very difficult for me to watch. I hope I don't watch it. But, I probably should.

## Other stuff to build a community

  - Website (turbo-fat.com? poobslag.com/turbofat? aporter.org/turbofat?)
  - Mailing list
  - Subreddit
  - Facebook
  - Twitter
  - Discord
  - Trailer (post on youtube, elsewhere? hire video editor from fiverr.com?)