# Screens
In this section we will list our used screens and give a small explanation to each one of them. We also want to display in those descriptions what interaction is possible on those screens.

 ## Main Menu
After starting the game the player ends up in the main menu (what a surprise!). The main menu is split into 3 sub menus.

![HomeMenu](https://user-images.githubusercontent.com/74707311/167311603-9d6a8ca2-892b-4415-9542-c9d3cca74767.jpg)

  ### Play
The first menu allows to player to either continue playing or start over.

![ContinueGame](https://user-images.githubusercontent.com/74707311/167311691-5645ac50-a3ac-40d9-8123-dd8f26863941.jpg)
![NewGame](https://user-images.githubusercontent.com/74707311/167311767-a332533f-f7ca-4ffd-be89-aac555e61910.jpg)

### Settings
In the settings menu the player can change the volume and graphics of the of the game.  Each of these option is selected from the tabs at the top of the screen.
While playing the game the player can open the pause menu, which can be used to exit a dungeon or save the game in the hub.

![PauseGame](https://user-images.githubusercontent.com/74707311/167311802-56e854e9-edc6-407f-8eae-dfa399e9b558.jpg)
![Settings](https://user-images.githubusercontent.com/74707311/167311824-8a48a36b-eb87-4494-9bd4-f7aac965c93f.jpg)

###   Credits
This option rolls the credits and displays a fancy animation.

![Credits](https://user-images.githubusercontent.com/74707311/167311832-4bcb23c7-f810-48ea-8657-eedb1599740f.jpg)

## Overworld
In the Overworld-Screen the player moves around in a no-fighting area. It can be seen as a save zone. There he can interact with NPCs, recieves small pieces of the story and can buy items such as armor and consumeables. How ever weapons cannot be baught in this area.

![Overworld](https://user-images.githubusercontent.com/74707311/167311883-aa992dec-6332-400b-a1ce-725c89006153.jpg)

This is what an interaction with a NPC might look like

![ConversationNPC](https://user-images.githubusercontent.com/74707311/167311921-442325d4-1330-4b9f-bd97-792a4b326315.jpg)

## Dungeon
The Dungeon-Screen is one of the two main interaction screens. There a player moves through a generated dungeon which consist out of multiple connected rooms, restricted by boarders. In those rooms the player can loot items and enter battles. Which means, he encounters other characters (enemies). A battle starts when the player model collides with one of the enemies.

![Dungeon](https://user-images.githubusercontent.com/74707311/167311952-a4bdccdd-e322-4201-92f4-5d50ed00cea5.jpg)

## Inventory
In the Inventory-Screen consists out of two seperate screens.

### Items
First the Item-Screen. There the player gets information about all items that they are currently carrying with them including their amount. In the Overworld a player can only find information about these items how ever in the dungeon the player can also consume items to boost his stats or heal themsleves and with that prepare themselves for an upcoming battle

![Items](https://user-images.githubusercontent.com/74707311/167312045-f61c9b65-2273-402d-8d9e-05eb41bf8816.jpg)

### Equipment
The other screen is the Equipment-Screen. There the player can merely gather information about his current euqipment. There is no interaction planned in this screen.

![Equipment](https://user-images.githubusercontent.com/74707311/167312064-8faf34e8-fc98-4544-849b-d9eb88e45f32.jpg)

## Battle Screen
At first this is what the transition between the dungeon screen and the battle screen might look like

![engage](https://user-images.githubusercontent.com/74707311/167312351-d866734c-d246-40c1-948f-955b26924521.gif)

### Start of own turn
At the beginning of each turn the player can choose between four different actions.

![StartTurn](https://user-images.githubusercontent.com/74707311/167312082-ad2f8ce0-7027-4f2e-b49c-2e5e965c9bf6.jpg)

### Attack
If the player decides to attack his enemy he can choose one of his equipped weapons to attack the enemy. This will cost the player a certain amount of action points. As long as a player has hit points they can continue to chain one move (attack or block) to another. However every weapon can be used once per turn (or with potential cooldowns)

![Attack](https://user-images.githubusercontent.com/74707311/167312099-9b939f09-bf2c-4630-af5b-2106167bf40e.jpg)

### Choose target
After a player chose their weapon they want to attack with, they will now have to choose a body part of the enemy they want to attack.

![ChooseTarget](https://user-images.githubusercontent.com/74707311/167312121-06bb626d-4ad3-4b4e-939a-73c93b7798b0.jpg)

As stated before the player can continue to perform actions as long as he still has action points. He can also start the attack phase by confirming their current attack queue. Therefore the player will now be sent back to the Start of turn screen.

### Defend
If a player wishes to defend one of his body parts he can spend hitpoints to do so. Up above you can how this screen will work.

![Defend](https://user-images.githubusercontent.com/74707311/167312161-de37f2dd-82ae-41a2-b61c-970dec8f8b87.jpg)

### Action Confirmation
This screen will be used, when a player confirm their chain of actions.There is no interaction. It is just grafical output

![ActionConfirmation](https://user-images.githubusercontent.com/74707311/167312202-915ccbb7-2977-4979-bcfe-6d0c135c2526.jpg)

### Use Item
In this screen a player can use items. Their effects will benefit the player in the battle. For example he can heal himself but also his body parts.

![UseItem](https://user-images.githubusercontent.com/74707311/167312221-7fd3bf07-eae1-419e-8ac5-7afc0e5b7986.jpg)

### Enemy turn
For the enemy attack screen the player will just get a visual output of the damage dealt to theirself and their body parts.

![EnemyTurn](https://user-images.githubusercontent.com/74707311/167312246-58c812e1-2bbd-46a0-8f07-9b5cc11340eb.jpg)

### Looting Screen
This screen is used after winning a battle. There a player must choose one of the displayed weapons and swap it with one of their current weapons. They get information about both current and new weapons.

![LootScreen1](https://user-images.githubusercontent.com/74707311/167312262-efbe48b3-ebe4-40d7-8ff6-cab2960ceaaa.jpg)
![LootScreen2](https://user-images.githubusercontent.com/74707311/167312273-3f5ac0f2-117d-448b-9fd3-0742637840e7.jpg)

## Game Over Screen
If a player looses a battle he will be sent to our Game-Over Screen. There they can choose if they want to continue playing or exit the game.

![GameOver](https://user-images.githubusercontent.com/74707311/167312292-a24bc9e6-a63a-4088-8966-65ee29ad15f8.jpg)

# UI
In this section we will explain how the player interacts with the game via our smooth and comprehensible interface.
For that we will again list our different screens and highlight how the interactions take place.

## Overworld
The Overworld offers a pretty simple interface. There you can only see the player in the middle of the screen and buttom prompts to the upper right corner of the screen. They tell the player how they can interact with models in the game but also enter other screens like the inventory.

![Overworld](https://user-images.githubusercontent.com/74707311/167311883-aa992dec-6332-400b-a1ce-725c89006153.jpg)

## Dungeon
The Dungeon UI is pretty much the same as in the Overworld. However it has two more information that
are displayed on the screen. The health bar and our Action Points bar. Both of them are located on the bottom right of the screen.



## Battle
Our Battle Screen UI is our other main UI. There the player can interact with the game to proceed in battle. For this we split our screen into two halfs. A "display-section" and a "interaction-section". The display-section has only one purpose. To display the graphics according to the interactions taken by the users input. It is located on the upper half of the screen.
Below that is the interaciton-section. There the player can plan their attacks and defences by using the displayed buttons.

![NewBattleScreen](https://user-images.githubusercontent.com/74707311/167312625-d6d0ed1a-b51e-4ec8-a302-96fb3e0a7625.jpg)

## Inventory
The inventory consist out of two screens. The item-screen and the equipment-screen. The item screen is splitted vertically. On the left a player can go through their items and gets information such as name and amount. They can also choose to consume an item by interacting with the button showed below. The right half is just used as a display of information.

![Items](https://user-images.githubusercontent.com/74707311/167312045-f61c9b65-2273-402d-8d9e-05eb41bf8816.jpg)

The equipment-screen however is just an information output with no interaction.

![Equipment](https://user-images.githubusercontent.com/74707311/167312064-8faf34e8-fc98-4544-849b-d9eb88e45f32.jpg)

# Art Style

Before discussing the Art Style in the following paragraph we are giving a short sum up of our setting.
Our game takes place in a fictional toy imperial capital in a late medieval style. All inhabitants of said city are toys.

