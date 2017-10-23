**Getting Started and General Information**
To get started with this project, please make sure you have an updated version of Unity installed on your machine (https://unity3d.com/get-unity/download). On our master branch you should see a "2D Roguelike Project v0.3.0.zip" file. This is the only file you will need to get our source code and project working in Unity (NOTE: it may be quite useless to clone the entire repo to your machine. Everything you need will be in the .zip file and many of the other files in the repo are simply copies of what is already within the .zip). Simply unzip this file into one of your commonly used directories (desktop recommended) and open Unity. In the top right corner click the open command, browse through your computer and select the folder you just unzipped. You should now be into the project. Somewhere in the IDE you should see a "Project" section where you can see all of our files (organized) in the game. Depending on what issue you will be tackling, you can enter into any of our scripts, prefabs, animations and beyond. Press the play button in the upper-middle of the screen to run the game within the IDE. Feel free to use a branch that coincides with your assigned issue. For example: if assigned to create a new enemy type, feel free to commit to combat_branch. For any pull requests, please assign the original group member responsible for your assigned issue as a reviewer. Feel free to use any tags you feel are necessary, however we recommend using the "enhancement" tag.

Any code you are editing to complete tasks in our project will likely be in the "Assets" folder of our root directory. Assets contains several sub folders: Combat, Map Generation, Tiled2Unity, and UI. The Combat folder contains code pertaining to player character behavior and enemy behavior. The Map Generation folder contains code pertaining to how a random level is generated. The Tiled2Unity folder contains code pertaining to the characteristics of all the individual rooms able to be generated in the game. The UI folder contains code pertaining to the user interface elements of our game such as the main menu and the pause menu.

**Additional Information for Issue #62 (Edit "spawnEnemies" method to have the option of spawning more difficult enemies)**
To solve this issue you should only need to edit the BoardManager.cs script file. It can be found in:
Assets > Map Generation > Scripts > BoardManager.cs
You should do your development on the "EnemyDifficulty" branch.
When making a pull request, merge the EnemyDifficulty branch into the develop branch tagging it with Issue #62 and assigning Chris Elman (ceelman) as the code reviewer.

The bulk of your work will be spent editing the spawnEnemies() method to spawn more difficult enemies based on some condition. I am envisioning the condition will be an argument the method takes that will either tell the method to spawn regular difficulty enemies or more difficult enemies. There is a switch statement in the method that instantiates different enemy configurations depending on the roomID. You will be adding a new (more difficult) option of enemy configurations for rooms that are supposed to be spawning enemies. To test your work, run the game in Unity a few times and see if the edits you made to the method create different enemy configurations within the same room.

**Additional Information for Issue #60(trap enemy type)**
Creating an additional enemy type will help to add variety to the game. This issue entails making a new script to be attached to an enemy that will control the enemies, health, speed, movement, etc. (see existing "EnemyScript.cs" file in Assets>Combat>Script for an example of what this will entail). I recommend creating a fresh project and importing the current player/enemy prefabs and then working in there for this issue(that's what i've had to do). This enemy should be designed such that it remains stationary until the player passes its x or y perpindicular lines/direction(kind of like a trip mine). Then the enemy should move along that line quickly to try and inflict damage to the player.

**Additional Information for Issue #59(adding sound effects)**
Looking for someone to help add sound effects to the game. Specifically, when the player attacks, shoots, gets hit or successfully hits an enemy. The files you will be working on can all be located within the Assets>Combat>Script directory within our project.

**Additional Information for Issue #61 (Design some new kinds of enemies)**
This issue is for designing new kinds of enemies and a strong one to be the Big Boss for first level.
I may need enemies' outlook and action under different conditions. That should be nice if someone can help me thinking about some interesting kinds of enemies for the game.
One kind of new enemies is something like bats that can not be attacked in darkness but player can attack it after getting a specify prop (a flash light).
Once we confirm a kind of enemy we can do some pixel art for it and maybe some coding to test whether it can act like we expecting.
I also want to optimize existing enemies attack animation( add more keyframe to attack fluency, this is not urgency).

**Additional Information for Issue #66 (Develop new rooms for the room pool)**
This issue is related to room design and basic collision with the obstacles therein.

In the issue, I mention a utility called Tiled I have been using. You can download it here:
http://www.mapeditor.org/

I also reference Tiled2Unity, a **very** useful way to export .tmx files into Unity prefabs. It's here:
http://www.seanba.com/tiled2unity

There's an excellent doc on mapeditor.org that goes over all of the ways you can use Tiled to make rooms. Please feel free to contact me if you have any troubles.