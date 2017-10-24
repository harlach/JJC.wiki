Story Still Being Crafted with game development, Game being built Act to Act, Quest to Quest, building the game along with how the user would progress through the game. The more of the game is made, the faster it will be developed

![](https://user-images.githubusercontent.com/31423720/31857129-183fe4ba-b69b-11e7-8857-e18a9fe1747d.png)

Main Menu Screen- 1st thing players will see upon launching game.

a. New Game Button - will start the player off in the tutorial level.

b. Load Game Button - loads a game previously saved by player. (Possible Autosave Feature when loading into new Scenes.)

c. Exit Button - closes the game application.

d. Menu Extras - menu will have a background image(with the Game Logo) and appropriate music. (To be chosen at a later date.)

![](https://user-images.githubusercontent.com/31423720/31857175-8a3349ee-b69c-11e7-87cc-0dee0580f4e9.png)

Escape Key Menu - menu appears when player presses the Esc key on keyboard. (Undecided whether menu will pause game.)

a. Save Game Button - saves current progress when player selects.

b. Load Game Button - loads previous saves when player selects.

c. Exit Game Button - closes the game application.

![](https://user-images.githubusercontent.com/31423720/31857253-130f1aa2-b69f-11e7-80ea-57a2c30852b3.png)

In-Game UI - will display during gameplay.

a. Health Indication Area (top-left corner) - displays the current health of the player.

b. Objective Area (top-right) - displays the current game objective for player. (1 active quest allowed.)

c. Inventory Bar Area (bottom-center) - displays player quick-slot items. (Number of slots to be chosen later.)

![](https://user-images.githubusercontent.com/31423720/31857352-267c21a4-b6a2-11e7-8971-bc9ed1983f6b.png)

Game Structure - Player begins in the Tutorial Area and progresses through Acts 1-3 (Each Act being a separate).
Within each Act, the player must complete all of the main quests to progress onto the next. There will also be side quests in each Act, but they are optional and need not be completed to progress the story. After Acts 1-3 are completed, a final boss must be confronted by the player in a final, unique area(Act areas: Forrest area, castle final boss area, desert area, mountain area).

![](https://user-images.githubusercontent.com/31423720/31857585-b902219a-b6a7-11e7-86c6-2f0b3b48e61a.png)

Shop System - displays when player wishes to buy items.

a. Each Act will have a separate shop.

b. Displays player coin amount to the right of buy window.

c. Player highlights items for purchase in Shop Item window (ListBox).

d. Player clicks Buy Button to purchase a single quantity of the selected ListBox item.

e. Player can only hold a predetermined quantity of each item at any given time.

![](https://user-images.githubusercontent.com/31423720/31857721-15991708-b6ab-11e7-8288-9f03453ee07e.png)

Possible Game Items - Found/bought throughout game.

a. Coin - Enemies will randomly drop Coins, which can be used to purchase items from the shop.

b. Possible Health Items - Restore player health on use (Potency varies among items).

c. Buff Items (Being Debated) - For a limited time, these items will buff player health, damage, or damage-resistance.

![](https://user-images.githubusercontent.com/31423720/31857635-d86dbbba-b6a8-11e7-9bb5-f9be2c18c4b5.png)

Player Controls - Used by player to move/interact with the game world. (inventory bar will use number keys 1-9)

a. Player Movement Keys(WASD) - Moves player model around the game world.

b. E-Keyboard Key - Allows player character to interact with the game world.

c. Left-Mouse Button - Allows player character to attack when clicked.

![](https://user-images.githubusercontent.com/31423720/31857778-37093e58-b6ac-11e7-9037-4002d4bf7af8.png)

Possible Enemies - Player character will encounter these throughout game.

a. Tutorial - contains test cow for player character to practice against. (Duke Sir-Loin of House T-Bone)

b. Act-1(1st Quest) - Rats will be encountered in a basement.

c. Additional Acts(Acts 1-3)(yet to be determined) - Evil Knights, King LI, Wolves, Orcs, Goblins, Bandits.

![](https://user-images.githubusercontent.com/31423720/31857827-0afa4356-b6ad-11e7-8992-25ff04a7d723.png)

Quest Implementation - How the game quests could be structured.

a. Receiving Quests - NPC's will have a marker above their head to indicate available quests.

b. Quest Completion - Player character should enter a separate area, navigate a predetermined area, complete objectives(defeat enemies, collect items, etc).

c. End of Quests - Player character returns to the NPC who gave them the quest and receives a possible reward along with dialog to complete quest. 