## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
In this multiplayer .io-style game game, the player controls an alien-like creature and tries to grow as large as possible by eating small energy orbs, eating smaller players, or destroying other players with poisenous goop mines.

#### Gameplay Mechanics
The gameplay revolves around a skill-based risk-reward system. The player should be able to begin the game growing safely by mainly eating energy orbs . But as they grow bigger, the benefit of only eating energy orbs will be less and less noticeable. There will also be a passive loss body mass that increases with size (done to create a cap size). A veteran player might also simply want to grow really fast the moment they begin a game. As a result, the player will to be aggressive and grow at other player’s expense. The common scenarios will all be risky, be satisfying to pull off, and addicting enough so that the player will continue to attempt them and ultimately fail, then try again.

***Important*** A crucial mechanic to the game will be the ability for any player to leave a glob of poisonous goop as a means of killing another player, regardless of size (the big can eat the small). Players will need to use their slime weapon carefully as it will cost a chunk of flesh to use and cause a short speed de-buff, leaving the player slightly vulnerable. When a player takes down another, the winner will feel get a punch of dopamine (especially if they took down a larger player). In addition to being defensive or offensive, goop mines can act as means of quick propulsion or distraction.

Here is a list of gameplay scenarios I expect to be common, most if not all of them based around risks and rewards.

1) Anyone can kill anyone using slime. The slime after a few seconds will evaporate and become energy orbs, the same amount of energy orbs that composed the chunk of flesh the player gave up to make the slime; slime that doesn't kill anyone will end up being a waste of flesh for the player who left it.

2) Small player is being chased by a large player. Since smaller players will always be able to move a little bit faster than the large players, the small player CAN simply try running away. OR the smaller player can try leaving a poisonous slime blob in their trail in the hopes that the larger player won't notice it in time, run into it, and die. If that happens, the smaller player will get to feast on the remains! If, however, the larger player notices the blob in time or the smaller player didn't place it well enough, the larger player will be able to get closer, if not catch the smaller player, who is suffering from the temporary speed-debuff. Or at the very least, the larger player will be able to eat the energy orbs left behind after the smaller player’s goop evaporates, the smaller player will have just lost a chunk of flesh.

A concern for this type of scenarios might be an encounter between players with such intense size difference, that the larger player can see neither the player nor the poisonous goop blob. To prevent this, there will be a passive loss in body mass that will be unnoticeable to small players but more noticeable and concerning to large players nearing the size cap; simply maintaining size will become a part of the compulsion loop when the player is very large.



3) When a large player is killed via slime, their body turns into a vast and rich field of energy orbs which all nearby players will feel compelled to feast on. It is here in this moment where there are a variety of options for players near the orb field.
  a) Players can focus just on eating, while avoiding the other players.
  b) Players can use their boost ability to cover a larger area and eat more orbs. They just need to be careful about running into a larger player or a poisenous goop blob.
  c) Players can focus on leaving slime to kill players too distracted and excited by all the energy orbs, but they might not get enough energy orbs if they don't do it well.
  d) Larger players can try to eat smaller players which are in close proximity at the risk that someone will notice and kill them with slime
  e) Players can wait for the blood-bath to end and try being the last to feed on the orbs with the risk that they might miss out.



#### Level Design
The map will be huge, flat, and, simple. Maybe a repeating geometric background. Small energy orbs will spawn almost everywhere. Small, mindless snack-creatures (SMSN’s) can also spawn when players are nearby. While not part of the MVP, the SMSN’s would give players starting out something easy to prey on.

[Back to top ^](#)

---

### Technical

#### Scenes
One large map. See level design.

#### Controls/Input
Swipe to move.
Press and hold the bottom-right corner of the screen to boost.
Tap the top-right corner of the screen to leave a blob of goop

#### Classes/SKS
* Classes
  * MainScene.swift
  * TutorialScene.swift
  * GameScene.swift
  * Creature.swift
  * PlayerCreature.swift
  * AICreature.swift
  * EnergyOrb.swift
  * GoopMine.swift
  * BoostButton.swift
  * MineButton.swift
  * BoundByCircle.swift
* SKS
  * MainScene.sks
  * TutorialScene.sks
  * GameScene.sks

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]
-Make moveable main character
-Make map and spawn orbs simple energy orbs
-Allow player to eat orbs and grow
-Allow boosting
-Add other characters. Other player AI (No machine learning involved)
-Goop feature.
-Spawn orbs upon player dying by goop
-Give the game a multi-player mode using firebase

-Respawn
-Main menu
-Tutorial and on boarding

-Polishing

#### Week 1
_planing your game_
* Paper prototype 
* Finalize design

#### Week 2
_finishing a playable build_
* Make moveable main character. Test with people to get some essential numbers right.
* Energy orbs that spawn and can be eaten by players
* Goop feature
* Spawn orbs upon player death

#### Week 3
* Multi-Player (I will need to first complete the Sushi-Neko firebase tutorial)
* AI Players
* Leaderboard graphic on play screen
* Adjust constants while user testing to make things fun. Some things that will need to be perfected include the player’s normal speed in relation to size, player's boosting speed in relation to normal speed, player’s turning radius, impulse force after leaving goop and deceleration back to regular speed, speed debuff, amount of time in which the speed debuff is active, radius of goop blob in relation to player size, time a goop blob takes to evaporate to energy orbs after being spawned, growth value of a single orb, radius of an orb field spawned after player death in relation to the player's radius.

#### Week 4
* Adjust constants
* Respawn screen
* Main Menu
* Tutorial and on-boarding

#### Week 5
_starting the polish_
* Adjust constants
* Animate and add effects to just about everything

#### Week 6
_submitting to the App Store_
* Adjust constants
* Continue to animate and add effects to just about everything
* continue to tweak the constants to make things fun. Focus on getting a flawless-feeling app.

[Back to top ^](#)