
1.      Title Page

1.1. Game Name – Perhaps also add a subtitle or high concept sentence.

***

1.      Game Overview

 2.1 Game Concept

 2.2 Genre

 2.3 Target Audience

 2.4 Game Flow Summary – How does the player move through the game. Both through framing interface and the game itself.

 2.5 Look and Feel – What is the basic look and feel of the game? What is the visual style?

***

3.      Gameplay and Mechanics

 3.1 Gameplay

 3.1.1 Game Progression

 3.1.2 Mission/Challenge Structure

 3.1.3 Puzzle Structure

 3.1.4 Objectives – What are the objectives of the game?

 3.1.5 Play Flow – How does the game flow for the game player

 3.2. Mechanics – What are the rules to the game, both implicit and explicit. This is the model of the universe that the game works under. Think of it as a simulation of a world, how do all the pieces interact? This actually can be a very large section.

 3.2.1 Physics – How does the physical universe work?

 3.2.2 Movement in the game

 3.2.3 Objects – how to pick them up and move them

 3.2.4 Actions including whatever switches and buttons are used, interacting with objects, and what means of communication are used

 3.2.5 Combat – If there is combat or even conflict, how is this specifically modeled?

 3.2.6 Economy – What is the economy of the game? How does it work?

 3.2.7 Screen Flow — A graphical description of how each screen is related to every other and a description of the purpose of each  screen.

 3.3 Game Options – What are the options and how do they affect game play and mechanics?

 3.4 Replaying and Saving

 3.5 Cheats and Easter Eggs

***

4. Story, Setting and Character

 4.1  Story and Narrative – Includes back story, plot elements, game progression, and Cutscenes. Cutscenes descriptions include the actors, the setting, and the storyboard or script.

 4.2 Game World

 4.2.1 General look and feel of world

 4.2.2 Areas, including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas)

 4.3 Characters. Each character should include the back story, personality, appearance,
animations, abilities, relevance to the story and relationship to other characters

***

5. Levels

 5.1 Levels. Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level. Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.

 5.2 Training Level

***

6. Interface

 6.1 Visual System. If you have a HUD, what is on it? What menus are you displaying? What is the camera model?

 6.2 Control System. How does the game player control the game? What are the specific Commands?

 6.3 Audio, music, sound effects

 6.4 Help System

***

7. Artificial Intelligence

 7.1 Opponent and Enemy AI – The active opponent that plays against the game player and therefore requires strategic decision making

 7.2 Non – combat and Friendly Characters

 7.3 Support AI — Player and Collision Detection, Pathfinding

***

8. Technical

 8.1 Target Hardware

 8.2 Development hardware and software, including Game Engine

 8.3 Network requirements

***

9. Game Art – Key assets, how they are being developed. Intended style.
 
***
# Welcome to Assemblia (Game Design Document)

Welcome to our Game Design Document of our little game called Assemblia. In here we will display all the features, know-abouts and background information about our game. But before we head inot the detail let's take a look at what kind of game we are dealing with

## Game Overview

Assemblia is a conflictual, turnbased 2D-roleplay dungeon crawler game à la Dragon Quest with the targeting- and lootingsystem from The Surge.

Our goal was it to create a unique RPG fighting system combined with an interesting story. A very important aspect of the game is to make it accesible for everyone. We also wanted to build a framework that lets future developers easily add/remove content to/from the existing game. 

Quick Story explanation

Assemblia is a toy city where its residents are all toys. The city is supressed by the mean and evil toy-emperor and his cruel ministers. Our main character gets caught up in the circumstances and tries to change the world and overthrow the current regime. 

Target audience

We wanted to create a very broad target audience. However we define our target audience as those kind of people that like games that were an inspiration during the process of creating our game. So everyone that likes games like Dragon Quest, Pokemon and Pokemon Mystery Dungeon, <insert more games> or just Dungeon Crawlers in general. As we also have an interesting story we might also tried to get story game lovers among our audience. However we do not inted to keep up with story based games and rather try to focus on an intersting battle system. 
But as our setting is toys in a toy world with a serious story we mainly count teenagers up to young adults to our target audience. 

Look and feel

Our style and feeling goes into a sweet but also bouncy and crazy fantasy direction. We have living toys in a sorta medieval town where everything is quite colorful and playful. However the story gives our game a rather serious aspect and our battle system implements a strategic aspect. 
 
## Milestone Prototype

Here are the features that we want to implement in our first prototype:

Protoype is just gonna be the main dungeon level and battle screen. Later on, lets add menus, the hub etc.

* 1 test level
* 1 enemy (with 2 weapons to test out the battle mechanics) and if possible one boss
* 1 test loadout for the player (first balancing experiments)

Overworld screen

* Player Controller with basic movement (WASD, Interact)
* Player Controller with Point n Click movement (Mouse to Move)
* Tiled implementation

Battle screen

* Turn-based Event system
* Targetting System (Refer to Battle Screen Aufbau)
* Health Bars: Hidden HP Bars for enemy weapons


Now with that being said let's jump into detailed information.

# Accessibility
The entire game is playable with one hand. The game uses contrast and clear shape language to communicate the action to the player. Its important that the visual style, the UX and the general gameplay are readable for people with color blindness.

# Gameplay and Mechanics

# Mechanics

# Story, Setting and Characters

# Levels

# Interfaces

At first we will take a look at the used screens in our game

## Screens
In this section we will list our used screens and give a small explanation to each one of them.

### Main Menu

After starting the game the player ends up in the main menu (what a surprise!). The main menu is split into 3 sub menus.

![HomeMenu](https://user-images.githubusercontent.com/74707311/167311603-9d6a8ca2-892b-4415-9542-c9d3cca74767.jpg)

Play
The first menu allows to player to either continue playing or start over.

![ContinueGame](https://user-images.githubusercontent.com/74707311/167311691-5645ac50-a3ac-40d9-8123-dd8f26863941.jpg)
![NewGame](https://user-images.githubusercontent.com/74707311/167311767-a332533f-f7ca-4ffd-be89-aac555e61910.jpg)

Settings
In the settings menu the player can change the volume and graphics of the of the game.  Each of these option is selected from the tabs at the top of the screen.
While playing the game the player can open the pause menu, which can be used to exit a dungeon or save the game in the hub.

![PauseGame](https://user-images.githubusercontent.com/74707311/167311802-56e854e9-edc6-407f-8eae-dfa399e9b558.jpg)
![Settings](https://user-images.githubusercontent.com/74707311/167311824-8a48a36b-eb87-4494-9bd4-f7aac965c93f.jpg)

Credits
This option rolls the credits and displays a fancy animation.

![Credits](https://user-images.githubusercontent.com/74707311/167311832-4bcb23c7-f810-48ea-8657-eedb1599740f.jpg)

### Overworld

In the Overworld-Screen the player moves around in a no-fighting area. It can be seen as a save zone. There he can interact with NPCs, recieves small pieces of the story and can buy items such as armor and consumeables. How ever weapons cannot be baught in this area.

![Dungeon](https://user-images.githubusercontent.com/74707311/167311952-a4bdccdd-e322-4201-92f4-5d50ed00cea5.jpg)

This is what an interaction with a NPC might look like

![ConversationNPC](https://user-images.githubusercontent.com/74707311/167311921-442325d4-1330-4b9f-bd97-792a4b326315.jpg)
<Pls insert the Dialogue window we already created>

### Dungeon

The Dungeon-Screen is one of the two main interaction screens. There a player moves through a generated dungeon which consist out of multiple connected rooms, restricted by boarders. In those rooms the player can loot items and enter battles. Which means, he encounters other characters (enemies). A battle starts when the player model collides with one of the enemies.

![Dungeon](https://user-images.githubusercontent.com/74707311/167311952-a4bdccdd-e322-4201-92f4-5d50ed00cea5.jpg)

### Inventory

In the Inventory-Screen consists out of two seperate screens.

Items
First the Item-Screen. There the player gets information about all items that they are currently carrying with them including their amount. In the Overworld a player can only find information about these items how ever in the dungeon the player can also consume items to boost his stats or heal themsleves and with that prepare themselves for an upcoming battle

<pls insert the new pic>
![Items](https://user-images.githubusercontent.com/74707311/167312045-f61c9b65-2273-402d-8d9e-05eb41bf8816.jpg)

Equipment
The other screen is the Equipment-Screen. There the player can merely gather information about his current euqipment. There is no interaction planned in this screen.

![Equipment](https://user-images.githubusercontent.com/74707311/167312064-8faf34e8-fc98-4544-849b-d9eb88e45f32.jpg)

### Battle Screen

At first this is what the transition between the dungeon screen and the battle screen might look like

![engage](https://user-images.githubusercontent.com/74707311/167312351-d866734c-d246-40c1-948f-955b26924521.gif)

Start of own turn
At the beginning of each turn the player can choose between four different actions.

![StartTurn](https://user-images.githubusercontent.com/74707311/167312082-ad2f8ce0-7027-4f2e-b49c-2e5e965c9bf6.jpg)

Attack
If the player decides to attack his enemy he can choose one of his equipped weapons to attack the enemy. This will cost the player a certain amount of action points. As long as a player has hit points they can continue to chain one move (attack or block) to another. However every weapon can be used once per turn (or with potential cooldowns)

![Attack](https://user-images.githubusercontent.com/74707311/167312099-9b939f09-bf2c-4630-af5b-2106167bf40e.jpg)

Choose target
After a player chose their weapon they want to attack with, they will now have to choose a body part of the enemy they want to attack.

![ChooseTarget](https://user-images.githubusercontent.com/74707311/167312121-06bb626d-4ad3-4b4e-939a-73c93b7798b0.jpg)

As stated before the player can continue to perform actions as long as he still has action points. He can also start the attack phase by confirming their current attack queue. Therefore the player will now be sent back to the Start of turn screen.

Defend
If a player wishes to defend one of his body parts he can spend hitpoints to do so. Up above you can how this screen will work.

![Defend](https://user-images.githubusercontent.com/74707311/167312161-de37f2dd-82ae-41a2-b61c-970dec8f8b87.jpg)

Action Confirmation
This screen will be used, when a player confirm their chain of actions.There is no interaction. It is just grafical output

![ActionConfirmation](https://user-images.githubusercontent.com/74707311/167312202-915ccbb7-2977-4979-bcfe-6d0c135c2526.jpg)

Use Item
In this screen a player can use items. Their effects will benefit the player in the battle. For example he can heal himself but also his body parts.

![UseItem](https://user-images.githubusercontent.com/74707311/167312221-7fd3bf07-eae1-419e-8ac5-7afc0e5b7986.jpg)

Enemy turn
For the enemy attack screen the player will just get a visual output of the damage dealt to theirself and their body parts.

![EnemyTurn](https://user-images.githubusercontent.com/74707311/167312246-58c812e1-2bbd-46a0-8f07-9b5cc11340eb.jpg)

### Looting Screen
This screen is used after winning a battle. There a player must choose one of the displayed weapons and swap it with one of their current weapons. They get information about both current and new weapons.

![LootScreen1](https://user-images.githubusercontent.com/74707311/167312262-efbe48b3-ebe4-40d7-8ff6-cab2960ceaaa.jpg)
![LootScreen2](https://user-images.githubusercontent.com/74707311/167312273-3f5ac0f2-117d-448b-9fd3-0742637840e7.jpg)

### Game Over Screen
If a player looses a battle he will be sent to our Game-Over Screen. There they can choose if they want to continue playing or exit the game.

![GameOver](https://user-images.githubusercontent.com/74707311/167312292-a24bc9e6-a63a-4088-8966-65ee29ad15f8.jpg)

## UI

Now after getting a look into all our different kind of screens that will be shown in our game we will take a closer look at how our UI is set up.
In this section we will explain how the player interacts with the game via our smooth and comprehensible interface.
For that we will again list our different screens and highlight how the interactions take place.

### Overworld
The Overworld offers a pretty simple interface. There you can only see the player in the middle of the screen and buttom prompts to the upper right corner of the screen. They tell the player how they can interact with models in the game but also enter other screens like the inventory.

![Overworld](https://user-images.githubusercontent.com/74707311/167311883-aa992dec-6332-400b-a1ce-725c89006153.jpg)

### Dungeon
The Dungeon UI is pretty much the same as in the Overworld. However it has two more information that
are displayed on the screen. The health bar and our Action Points bar. Both of them are located on the bottom right of the screen.



### Battle
Our Battle Screen UI is our other main UI. There the player can interact with the game to proceed in battle. For this we split our screen into two halfs. A "display-section" and a "interaction-section". The display-section has only one purpose. To display the graphics according to the interactions taken by the users input. It is located on the upper half of the screen.
Below that is the interaciton-section. There the player can plan their attacks and defences by using the displayed buttons.

![NewBattleScreen](https://user-images.githubusercontent.com/74707311/167312625-d6d0ed1a-b51e-4ec8-a302-96fb3e0a7625.jpg)

### Inventory
The inventory consist out of two screens. The item-screen and the equipment-screen. The item screen is splitted vertically. On the left a player can go through their items and gets information such as name and amount. They can also choose to consume an item by interacting with the button showed below. The right half is just used as a display of information.

![Items](https://user-images.githubusercontent.com/74707311/167312045-f61c9b65-2273-402d-8d9e-05eb41bf8816.jpg)

The equipment-screen however is just an information output with no interaction.

![Equipment](https://user-images.githubusercontent.com/74707311/167312064-8faf34e8-fc98-4544-849b-d9eb88e45f32.jpg)

## Controls and player movement

Here we will take a look at how the player interacts with the game and the different UIs

### Controls
The entire game can be played with a controller, mouse and keyboard or just a keyboard.

![controllerLayout1](https://user-images.githubusercontent.com/61063944/167401184-6367beaa-bea3-4fe2-9034-a777713b97f5.png)
![controllerLayout2](https://user-images.githubusercontent.com/61063944/167401187-0857604a-a8f9-4026-9059-8d7bf829a262.png)

When using the second control scheme, players will navigate menus by clicking on the on-screen buttons.

### Movement
The player character is controlled with eiter WASD or the arrow keys. Alternatively clicking can also be used. 

### Interaction with menus
The player interacts with menus either by pressing hotkeys or by clicking on buttons. Hotkeys for menus are always displayed in the GUI. The appearance of clicked buttons changes to give the player visual feedback. In the settings the Player can select one of two cursors.

![My First Board - Frame 21](https://user-images.githubusercontent.com/100327335/167393784-5869357d-f4f5-4e85-98e2-a137456f7b9a.jpg)


# Enemy Intelligence

# Technical Informations

# Art Style

Before discussing the art style in the following paragraph we are giving a short summary of our setting.

Our game takes place in a fictional, imperial toy capital, late medieval style. All inhabitants of the world are toys.

The entire game's pixel art style is generally informed by Earthbound, Pokemon Mystery Dungeon and Dragon Quest, while the overall leitmotiv of "toys come to life" is inspired by the biproduct toys you'd get in Happy Meals and random kids' magazines in the late 90s to early 2010s.

While interactibles and characters are vibrantly coloured and of defined silhouette, the backgrounds are generally more pastel-colored and washed out. By just making sure there is enough contrast between fore- and background elements (boundaries) we can hopefully minimize readability issues for people with colour blindness.

## Characters
To clarify: The guidelines in the following paragraph also apply to weapon and item design.

The focus of the enemy design is on clearly communicating to the player which body parts are attackable and which aren't. Therefore, enemies, friendlies and bosses alike may be drawn with "Spaghetti Limbs", or no limbs at all.

Every character has a distinct, thick outline around them. On the overworld, the player character has a black outline to make them stand out from the background. In battle, enemies have thick, white outlines to underline their silhouette even more. Conversely, we try to use as little single pixel line art as possible within the boundaries of a characters silhouette.

Both characters and other entities may only utilize four colours (less colours is also possible). Ideally, these colours are either complementary and are used to communicate the different landmarks on a character's body or of similar hue but different contrast.

Example: "The Fastest Rat of Assemblia" [WIP] features three main features: The sombrero, the knoife and the tiki head shield. Only the latter two of those features are interactible. To hopefully communicate this better, the rat's sombrero and poncho share a colour scheme while the knoife and shield share a colour scheme. Its supposed to tell the player that these items are related (as in they're the "body parts" to be broken off)

![upscaledratto](https://user-images.githubusercontent.com/61063944/167319895-95c705ef-2234-4fb6-8a54-02128827d43c.png)

Animations are supposed to be bouncy and easily readable. For simplicity sake, the enemies stay in the same position throughout the entire fight and only slightly move by shifting around, swaying side to side or bouncing up and down.

![GUNBIRDanimationexample](https://user-images.githubusercontent.com/61063944/167319980-50dc7cbe-9277-4322-b826-aedaba1be3c2.png)

## Environments
Despite the large, detail-inviting resolution of 32x32px per tile, environments should be kept simple. Contrast is again of importance as we separate the different elements of a scene into certain value ranges, with unpassable sections of the level being of darker value.

![mockupofgamehud2](https://user-images.githubusercontent.com/61063944/167319909-7a63daca-631f-4f6f-a838-13065e4d403e.png)

## GUI
Graphical User Interface elements are separated, both stylistically and logically into two groups: Interactable and non-interactable.

Interactable elements are designed to look like clickable, physical toy-esque buttons. (menu elements, button prompts, cursors)


Non-interactable elements are designed to carry a lot of visual flare with clear, readable shapes. (Screen transitions, fight animations, emotes*)

![engage mockup frame9](https://user-images.githubusercontent.com/61063944/167320108-a43f8bc3-af2e-45cd-906c-d7e3c52b84b0.png)

The GUI needs to be navigatable with either a mouse or a controller (keyboard or conventional controller). A mouse cursor can navigate to wherever it needs to be, whereas the controller layout will work with a snap-on cursor that snaps to the different on-screen buttons for selection, instead. Because of this, menus need to be designed in a grid structure, which is more easily accessible to the snap-on style. (And also the standard in the games we mentioned as inspiration)

![buttons](https://user-images.githubusercontent.com/61063944/167320404-b4aba2b1-2bcd-443d-b3b7-e9b5979d8f82.png)

*yet to be prioritized and implemented

## Palette
A modified version of the AAP Splendor128 [Origin] color palette is used. The colours were modified to be more saturated. As to how specifically the colours are used for characters or environments, refer to the corresponding chapter.

Rubberhose -> Better Readibility of Characters

Here you can find a look up table for our color palette. 
[Color Lookup Table](https://docs.google.com/document/d/1wY1GjclqYhZaZcqu69zcIJZfitqz8W-zKyoPHPTZrH4/edit?usp=sharing)