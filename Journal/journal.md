# 25/09/2026

## Meeting
We are going to use Markdown for documents. Tomas created a guide with Markdown shortcuts and spoke about it.
Our collective progress will be written under the Progress heading of the Journal.

## Progress
Created basic template for the game using Thomas is Late code by removing existing features such as two player and split screen elements just leaving basic template for testing our main character. Came up with a concept for the playable character its weapon, clothes where main inspiration came from the movie WolfWalkers. Attempt was madded to create animation to simulate character movement. Concluded some additional research about most used device screen resolution in recent games, that showed us more than 70% of steam environment player base utilize two major resolutions 1080p and 1440p. What we will do with that information its on the next session agenda.



# 29/09/2026 

## Meeting
We chatted about the previous session. We looked at what we did during the previous session. We talked about the concept Clo designed for the playable character, decided on our approach to doing meeting minutes and recording our progress since the last meeting, and decided what tasks each of us would need to do the next day. Tomas will look into template menus. Patrick will look at Packman AI and see what can be adapted into our game.

## Progress
During this stage we mainly focused on cleaning up and preparing existing template for our game, and review what needed to be changed before moving forward with creation of our game. We also made improvements to the characters look and how behaves utilizing sprite sheet. Additional research was done including player movement mechanics and allowed us to explore different approaches like player slide changing directions or slowing down before stop. 


# 02/10/2026

## Meeting
This meeting was most important we focused on creating concrete plan for upcoming weeks and we split tasks to achieve player movement, enemies, level environment, and character visual look. We separate some features between need to be done, must have, and maybe we implement if we have additional time for development.

## Progress
This week, we continued working on the game and made progress with its overall design. We looked into how to implement sprites and how sprite sheets work, which helped us better understand how to use them in our game. We also updated the .gitignore file to prevent unnecessary files and folders from being included in the project. As a group, we explored different enemy designs, each with its own interesting features. We also fixed the background and started planning the level layout.


# 06/10/2026

## Meeting
We talk about assets and focused what size we can use with minimal code changes and how much can reuse of them before we need to make art ourselves. Decision was made that character has to have special ability and some enemies has to feed that ability to make character stronger for upcoming stronger enemies. We had discussion about level manager and his effect on our game environment.

## Progress
This week, we started implementing the sprite sheet into the game and researched ways to make the player move and stop more naturally. We added velocity, acceleration, and deceleration variables to the player character, allowing the player to speed up gradually and slide to a stop. We also worked on the camera so it follows the player horizontally while keeping them centred vertically. After some adjustments, we managed to get it working as intended. Alongside this, we created several enemies that can benefit the player and help improve their abilities.


# 09/10/2026

## Meeting
Have discussion how about we extend game levels, their length and difficulty. Overview some aspects related to character animations reusing sprite sheet, get agreement for the enemies required to the game. At the moment there will be 4  enemies and their types as a static  which is ready for combat but not benefit player, second enemy has feature to increase player ability charge bar, third enemy wil gives player some point that later can upgrade characters ability, and last one will be a boss with some features.

## Progress
This week, we continued working on the sprite sheet code to make sure the character animations works correctly in gameplay. We also started planning how to expand the game by adding more levels once the first level is complete. This involved looking at how the code could be updated to support additional levels in the future.

We also worked on defining the four enemy types and their roles in the game. The first enemy will be a standard enemy designed for combat, while the second will help increase the player's ability charge bar. The third enemy will reward the player with points that can later be used to upgrade their abilities. Finally, we planned a boss enemy with its own special features.


# 13/10/2026

## Meeting
Had small discussion about progress we done, review some features that we able to finish in time, and excluded some of them from future implementation. Had a chat how enemies should behave inside the level, how they should behave if character approach them, and how tey move if obstacles in their path.

## Progress
Fixed some issues with the template, including changes to the character which now has health, created new class entity which responsible for enemies creation and started plan for creation additional class for enemies behavior inside level environment. Additional progress whit drawings how we perceive visually levels and obstacles inside them.


# 20/10/2026

## Meeting
Chat about creating documents community plan and project management plan, we start research about templates for those documents. Starting discussing about character main ability, trying describe our vision how would look like, what effect will have on character or the enemies including visual look of environment of the level


## Progress
Multiple fix including code which makes transition between animations and different states of the player, additionally health bar was missing after merging between branches inside git hub so fix was done to review code and find missing parts. 


# 23/10/2026

## Meeting
Review our plan for next what has to be done, so to speak bear minimum we have to have character health and strength for attack also start building special ability, enemies and their behavior, some progression  to make character stronger, need some work for the level itself because at the moment is very plain.  

## Progress
This week, our group worked on both project documentation and game development. We researched suitable templates for the communication plan and selected an appropriate structure. A blank document was created with the necessary headings and saved in the Documents folder, providing a foundation for completing the communication plan.

Alongside the documentation, we continued developing the game's enemy system. We worked on designing the class structure for different enemy types, their behaviors, and how they interact with the game environment and player.


# 27/10/2026

## Meeting
This week, our group discussed ideas for player progression, elemental powers, and weapon upgrades. We considered adding hidden collectibles, such as magical orbs, throughout the levels to reward exploration and allow players to upgrade their elemental abilities.

We also proposed a three-stage sword upgrade system, where the weapon becomes stronger and changes appearance as the player progresses. The sword would feature thorns or barbs to match the forest guardian theme.

Additionally, we discussed introducing a power compass inspired by Celeste. It would appear after unlocking the first elemental power, display the currently selected ability, and allow players to switch between unlocked powers. When the power meter is full, the selected element would determine the activated special ability.

## Progress
We implemented a partially functional main menu using online resources and code examples, testing different approaches before removing unnecessary code and keeping the parts required for the menu to work. The menu still needs further testing and improvements, and we will need to check that the changes work correctly across the group.

We also made progress in addressing the character's bouncing glitch. Although the issue was partially resolved, the changes introduced a problem with the jumping mechanic, which requires further investigation and testing.

In addition, we developed Levels 2 and 3 to a basic, workable state. Both levels still require adjustments, bug fixes, and further development before they are ready for completion. Our next steps are to improve the menu, resolve the jumping issue, and continue refining the levels to ensure the game functions as intended.


# 03/11/2026

## Meeting
Discussed enemy AI behavior and how enemies should interact with the level environment. Initial plans included using patrol boundaries, with the intention of replacing them with obstacle detection so enemies can change direction naturally.

## Progress
Updated the Enemy class to include player detection while keeping changes isolated to avoid interfering with other team members' code. Implemented configurable enemy spawn positions along the X-axis and adjustable player detection range. Added console output for testing and debugging. Updated player detection to calculate the distance between the centres of the player and enemy, allowing enemies to detect the player when within the configured range.


# 05/11/2026

## Meeting
Discussed enemy visual design and animation. Decided to use Aseprite to create and manipulate enemy sprites, develop animations, and generate sprite sheets. Agreed on a nature-inspired enemy theme to match the game's visual style.

## Progress
Extended the enemy AI using the existing player detection system to support chasing behavior. Implemented restrictions to prevent enemies from moving beyond platforms or obstacles while chasing the player, avoiding unrealistic movement when the player jumps away. Added a stopping distance so enemies do not overlap the player when approaching from any direction. Created three nature-themed enemy designs inspired by vegetables, including evil-looking variations. Selected a sprite resolution of 50 × 100 pixels to match the existing game assets.


# 10/11/2026

##  Meeting
Discussed the overall progress of the game, reviewed the remaining features that needed to be completed, and identified issues requiring further testing and improvements.

## Progress
Reviewed and tested existing C++ code to ensure game functionality. Investigated a player sprite jittering issue and tested a workaround, but it negatively affected jumping mechanics, so further improvements were needed. Implemented game states and created the base Screen class. Developed the HUD, leaderboard, game completion timing system, and victory screen functionality.


# 17/11/2026

## Meeting
Discussed level design improvements and reviewed the Earth level layout. Consulted with Patrick and Nick about possible solutions to the player sprite jittering issue. Discussed introducing an isOnGround variable to help manage gravity and player movement.

## Progress
Edited and tested the Earth level map. Investigated and successfully fixed the player sprite jittering issue. Added the Game Over screen, Sound Manager, and Particle System. Created reusable Button and Bar classes and implemented the power meter. Added configurable player controls and a Restore Defaults button. Fixed several UI issues and created a template function for formatting game completion times.


# 24/11/2026

## Meeting
Discussed the remaining player movement jittering issue and reviewed possible causes. Collaborated on investigating the movement code and testing potential fixes. Patrick eventually identified the issue as being related to the 60 FPS cap.

## Progress
Implemented the Level Complete screen, including a Next Level button. Adjusted the positioning and sizing of HUD elements to improve the UI layout. Worked on the player's new sprite sheet, ensuring the sprites had the correct dimensions and matched the game's requirements. Reviewed, modified and tested player movement code while investigating the jittering issue.


# 27/11/2026

## Meeting
Discussed the remaining tasks, final improvements and enemy combat mechanics. Reviewed the collision system and identified issues during testing, including repeated enemy damage and incorrect player gravity behavior after defeating an enemy.

## Progress
Updated the pause menu and merged a pull request. Completed the player sprite sheet, ensuring all sprites had consistent dimensions, replaced the temporary sprites, and updated the code accordingly. Improved the enemy collision system by implementing head-stomp attacks, allowing players to damage enemies by landing on their heads while taking damage when colliding with other parts of their bodies. Added a stomp registration variable to prevent repeated damage from a single attack. Fixed gravity and falling behavior by introducing additional methods to manage jumping, landing and platform movement correctly. Also implemented the Level Complete screen and refined HUD positioning and sizing.