Welcome to our CSE 442 project!


Minimum Viable Product (MVP)-
A controllable character that moves on screen and can move from room to room with several enemies (potentially several instances of the same enemy) and a way to damage these enemies. The game will have a finite end, meaning the player will be able to complete a “run” of the game. A menu to pause, quit, or restart a “run” of the game will also be present. 
Players will move in a series of top-down maps connected randomly by a procedural generator to find an exit to the overall level. On their way to the end, players will collect some resource to advance their character’s effectiveness (ie: equippable items and/or experience points). At the end room of the level, a boss enemy will challenge the player, testing a mix of the player’s skill and their character’s progression. 
Along with a controllable character that can attack with a melee and ranged weapon, the minimum viable product will also be able to display several enemies on screen, with enough enemy variety to make the game interesting. These enemies will move and attack in various patterns to make gameplay engaging.
While the game will generally begin too difficult to complete on the first attempt, on every loss the game will reward exploration with some persistent resource that carries over into future runs of the game. This will make the player more likely to advance further on each subsequent attempt, until eventually the player is able to complete the game.
To make the game unique in its genre, each level has two versions of every room which create a pair of level themes. The player can move from one theme to the other in real time, and use this ability to fight enemies more effectively, solve puzzles, and navigate the maze of each procedurally-generated map.

Add-On Features-
Additional levels-
Develop additional levels to increase variety throughout the game. The difficulty of the game will progressively increase across the procedurally generated levels until the player completes the game. Levels will differ from one another by gradually introducing new gameplay mechanics/enemies/items/etc. Levels should also be distinct from one another with aesthetic differences (some combination of different backgrounds, artwork, enemy sprites, etc.).

Survival Mode-
Survival mode would be a new way to play the game indefinitely until the player loses. Unlike the default game mode which has a finite conclusion after beating 1-5 levels, the survival mode would continue as long as the player’s skill will allow. This would involve altering the level generation algorithm to accommodate this difference in gameplay style.

Music Correspondence-
Music Correspondence to specific enemy types/level scenarios
Add music that will dynamically change depending the situation the player is in. Some in-game examples of events that may trigger a change in music include moving to a new level, beginning a boss fight, entering a certain area, etc.

Story-
The least essential feature to include would be a narrative in the game to provide context for the player’s actions. The narrative may be conveyed through the use of some combination of text and animated scenes.

(*Music correspondence and story are less important stretch goals we would attempt to implement if time allowed after successfully completing additional levels and a survival mode).

User Stories
MVP- “I am controlling my character and traversing through several rooms. I see enemy units and am able to fight back against them. After I defeat the enemies in a room, I can advance to the next. After getting through several rooms, I ultimately reach an exit and complete a run of the game” (Most clearly outlined in MVP above)

Additional Levels- “After going through several rooms and fighting many enemies, I have completed the first world/level of the game and have advanced to another level.”

Survival mode- “I am on an endless level with increasing difficulty and increasingly stronger waves of enemies. I am being timed” 

Music Correspondence- “When I entered the final room, the music perceptively changed a little bit.”

Story- “Cutscenes and/or non playable characters describe a story throughout the game”

Team Roles
Front End Design (animation, scene, camera controller)- Yichen Wang
Front End Design will be focused on drawing characters (the player character and enemies), animation key frame, splice them and add animation controller to make sure they will present different in different situations. Create important objects for the game and add collider to make sure it will trigger events after collision. There will be two different camera perspectives depending on the scenario. One is static and encompasses the whole screen and one follows the player character in order to walk through different scenes.

Room Design- Dean Dixon
Room design is focused on creating a pool of possible room layouts which the map layout designer draws from with the procedural algorithm. This means the room designer creates the immediate screen-to-screen environments in each level which enemies, items, and exits spawn in. The room designer also oversees the creation of puzzles for some rooms, which take advantage of the ability to move from one version of a room to the other.

Movement/Combat Mechanics- Mike Fortin/Yichen Wang(will help when possible)
Movement/Combat mechanics will be focused on the player/enemy movements in the levels and the way they initiate and engage in combat. Movement and combat will very likely occur in real time.

Menu and Persistent Elements - Clinton Oka
User Interface development. Linking/ frame transitioning with various buttons and commands. Will design and implement game items and their mechanics, properties, and characteristics in game. Will create game economy system for introducing persistent player progression across different “runs” of the game. For example, the player may collect a certain currency during each run which can then be spent to unlock permanent upgrades to the player’s statistics which will be present during each following run of the game.



Map Layout - Chris Elman
Map layout design consists of developing a procedural generation algorithm that will combine individual rooms together in order to form a complete level. This means that depending on how the algorithm joins rooms together, the level will be different each time the game is played. It is essential that this algorithm connects the individual rooms in such a manner that it is possible for the player character to traverse the level from the start to the finish while overcoming any puzzles or obstacles in the way. It is also important that the algorithm generates levels that force the player character to interact with the intended challenges of each level. For example, a poor implementation of the map layout algorithm might create a level in which the player character can immediately reach the exit without completing any puzzles or facing any enemies. This means that ideally the procedural generation algorithm for the map layout will create semi-random levels that are fun to play through.

Artwork - Yichen Wang, Dean Dixon
Artwork encompasses the on-screen visual representation of the player character, enemies, items, etc. Work will also include adding opening animation and transition animation to give the player a clean and polished visual experience. Artwork will also be needed for the game’s interface.

Music - Dean Dixon, Clinton Oka, Mike Fortin
At least one of us will contribute to the music/soundtrack of the game. It is very likely we will all work on this aspect of the game. 
