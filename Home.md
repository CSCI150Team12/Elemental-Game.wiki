# Welcome to the Elemental-Game wiki!

[1. Intro](#intro)<br />
&nbsp;&nbsp; [1.1 Purpose](#intro-purpose)<br />
&nbsp;&nbsp; [1.2 Overview](#intro-overview)<br />
[2. Description](#description)<br />
&nbsp;&nbsp; [2.1 Combination](#description-combination)<br />
&nbsp;&nbsp; [2.2 Gameplay](#description-gameplay)<br />
&nbsp;&nbsp; [2.3 Audio and Visuals](#description-AV)<br />
&nbsp;&nbsp; [2.4 Multiplayer](#description-network)<br />
[3. Requirements](#requirements)<br />
&nbsp;[3.1 Functional Requirements](#functionalrequirements)<br />
&nbsp;&nbsp; [3.1.1 Player](#requirements-player)<br />
&nbsp;&nbsp; [3.1.2 Multiplayer](#requirements-Multiplayer)<br />
&nbsp;&nbsp; [3.1.3 Collection](#requirements-Collectibles)<br />
&nbsp;&nbsp; [3.1.4 Stage Design](#requirements-stage-design)<br />
&nbsp;&nbsp; [3.1.5 Elemental Combination](#requirements-elemental-combination)<br />
&nbsp;&nbsp; [3.1.6 Spells](#requirements-spells)<br />
&nbsp;&nbsp; [3.1.7 Main menu](#requirements-mainmenu)<br />
&nbsp;&nbsp; [3.1.8 Options menu](#requirements-options)<br />
&nbsp;&nbsp; [3.1.9 Pause menu](#requirements-pausemenu)<br />
&nbsp;[3.2 Non-Functional Requirements](#nonfunctionalrequirements)<br />
&nbsp;&nbsp; [3.2.1 Game Performance](#requirements-gameperformance)<br />
&nbsp;&nbsp; [3.2.2 Controller Mastery](#requirements-controllermastery)<br />
&nbsp;&nbsp; [3.2.3 Platform Compatibility](#requirements-platformcompatibility)<br />

[4. Elemental Combinations](#elemental-combinations)<br />
&nbsp;&nbsp; [4.1 Complexity 2](#elemental-combinations-complexity-2)<br />
&nbsp;&nbsp; [4.2 Complexity 3](#elemental-combinations-complexity-3)<br />
&nbsp;&nbsp; [4.3 Specials](#elemental-combinations-specials)<br />
[5. Diagrams](#diagrams)<br />
[6. Tools](#tools)<br />
[7. Downloads](#downloads)<br />

## <a name="intro"/>1. Intro
### <a name="intro-purpose"/>1.1 Purpose

The purpose of this PC game is to create a battle arena, where players can creatively defeat their opponent by experimenting with the combination of elements.  The following wiki serves as a detailed blueprint for the development of this software.  

The Elemental PC game was envisioned and designed to allow the user to explore the possibilities that can come from the numerous spells, created from many different possible combinations of just a few elements.  Using these newly created spells, the user must defeat the opponent who shares the same goal.  The arena shrinks as it deteriorates over time, and new twists are continuously added with the spawn of random elements and power ups.

### <a name="intro-overview"/>1.2 Overview

The remainder of this document includes 5 chapters. The second chapter explains the functionality of the 
game. This includes the perspective of the game, the genre, the mechanics, visuals, and multiplayer.

The third chapter provides the requirements specification and detailed descriptions of those specifications.

The fourth chapter provides the different combinations available to the player depending on the complexity of the spells. This chapter also explains specialty items that are available to the player and what they are.

The fifth chapter provides diagrams that detail the menu and UI systems for the game.

The sixth chapter details the tools used to build the game, from sounds to visuals to scripting.

## <a name="description"/>2. Description

### <a name="description-combination"/>2.1 Combination
The spell system involves the combinations of up to three unique elements/spells and one optional collectible item. The three element(s) combination will combine two elements at a time, this will create a spell which will be available for one element combination.If the two elements are the same, a modifier will be applied to the current element and it will be available to be combined with other elements.

### <a name="description-gameplay"/>2.2 Gameplay

Each player will combine elements to create spells. They will cast the spells against each other to push them off the stage.

To create new twists to the game, special items drop down from the sky which are available to any player to pick up. These items may be new elements that can be individually or combined with the base elements to create new spells, or modifiers that affect the players stats directly.

### <a name="description-AV"/>2.3 Audio and Visuals

The game will have complete audio including music. Each spell cast will have a unique sound effect associated with it that will play when cast. When a player character is hit, there will also be an audio cue heard. The game will have original music written for it as well. Music will play throughout matches. Volume levels will be able to be controlled for both sound effects and music from options menu or turned off altogether.

The user interface will consist of simple menus with buttons and sliders for hosting, joining a match, or changing various settings such as volume. In game, the user interface will consist of a simple heads-up display that shows the player's remaining health and the queue of elements/spells available to the player. Control of the player character will be done though a combination of keyboard and mouse. The player character will face the direction the mouse is moved and will move forward when the W key is pressed, backwards when the S key is pressed, left when the A key is pressed, and right when the D key is pressed. Player character will jump when the space key is pressed and double jump when space key is pressed twice in succession. Player character will also sprint when the left shift key is pressed and dodge when the C key is pressed. Spells will be cast when the left mouse button is pressed.

The players will be humans with wizard hats and robes. It will be rigged and animated as the player moves. They will be holding a staff or wand to cast the spells.

### <a name="description-Multiplayer"/>2.4 Multiplayer
Early testing for the multiplayer can be performed with one of the players on a local computer using game controllers. A second player was added, in which the multiplayer system remained on the local system, in which the players played on a shared screen.  

Future implementations may allow for gameplay over a network. The server may be setup and hosted by our team, or it may be hosted through UNITY, for a monthly fee.The server would need to be able to host multiple games at a time, and have enough bandwidth to support the real time game play.  

## <a name="requirements"/>3. Requirements

## <a name="functionalrequirements"/>3.1 Functional Requirements
### <a name="requirements-player"/>3.1.1 Player
**ID:FR1**<br />
TITLE: Player<br />
DESC:
* Movement through WASD and game pad
* Spacebar will cause Jump
* Input for spells
* Input for collectible use
* Has Physics
* Mouse scroll zooms
* When player takes damage, they are more effected by spells
* Double Jumps
* Animated
* Low Poly style wizards
* Dashes<br />
RAT: In order for user to have ability to control character in game.<br />
DEP: None.

### <a name="requirements-Multiplayer"/>3.1.2 Multiplayer
**ID:FR2**<br />
TITLE: Multiplayer<br />
DESC: Elementalists will be a local multiplayer game, where the two players share the same screen, with each player being able to see exactly what the other player is able to see. The players will be able to control their character through controllers connected to the system.  <br />
RAT: In order for two people to play against each other.<br />
DEP: FR1

### <a name="requirements-Collectibles"/>3.1.3 Collectibles
**ID:FR3**<br />
TITLE: Collectibles<br />
DESC: The collectibles will fall from the sky. The rate of collectibles falling will increase with time. The user may have as many Special Elements as their queue allows. There is no limit to the amount of Modifier Collectables the user may pick up, since the stats are applied immediately to the users stats. The types of collectibles are the following:
* Modifier Collectables 
* Special Collectable Spells<br />
RAT: In order for players to have collectibles to use in game.<br />
DEP: None.

### <a name="requirements-stage-design"/>3.1.4 Stage Design
**ID:FR4**<br />
TITLE: Stage design<br />
DESC: 
* Dynamic / Shifts
* Blocky
* Low Poly
* Destructible
* Verticality<br />
RAT: In order to have a map or stage for players to play on.<br />
DEP: None.

### <a name="requirements-elemental-combination"/>3.1.5 Elemental Combination
**ID:FR5**<br />
TITLE: Elemental combination<br />
DESC:
* Queue for elements
* Data structure for how spells are combined
* Element Tiers for spell system (now called complexity)
* Start with base 4<br />
RAT: In order for players to be able to combine elements to cast spells.<br />
DEP: None.

### <a name="requirements-spells"/>3.1.6 Spells
**ID:FR6**<br />
TITLE: Spells<br />
DESC: Spells are the main offensive method of winning the game. They are ranked in tiers (called complexity) which detail the number of elements required to make this spell possible. The spells are ‘scalable’ as tiers (complexity) stack up to three. There is a bonus complexity, which results from a complexity three spell combined with an in-game collectible. 
* Contributes to knocking opponent off the stage
* Assumption: Every complexity 2 or higher spell, will be composed of 2 spells (each of which can be a combination of other spells, including other complexity 2 or higher spells) 
* Assumption: 'Doubling' up on spells, will result in a modifier(ie. stat increase), not a new spell<br />
RAT: In order for players to have different spells with different stats.<br />
DEP: FR5

### <a name="requirements-mainmenu"/>3.1.7 Main Menu
**ID:FR7**<br />
TITLE: Main menu<br />
DESC: Menu containing various buttons allowing players to start playing game, adjust settings, and quit the game.<br />
RAT: In order for players to be able to have a central starting point from where to access all the game's core functions.<br />
DEP: None.

### <a name="requirements-options"/>3.1.8 Options Menu
**ID:FR8**<br />
TITLE: Options menu<br />
DESC: Menu containing various settings for adjusting volume and graphics settings.<br />
RAT: In order for players to be able to adjust how the game looks, performs, and sounds on their computers.<br />
DEP: FR7

### <a name="requirements-pausemenu"/>3.1.9 Pause Menu
**ID:FR9**<br />
TITLE: Pause menu<br />
DESC: Menu accessible during gameplay allowing various functions such as restarting level, adjusting settings, and going to main menu.<br />
RAT: In order for players to be able to adjust settings mid-game, restart level, and go go to main menu.<br />
DEP: FR7, FR8

## <a name="nonfunctionalrequirements"/>3.2 Non-Functional Requirements
### <a name="requirements-gameperformance"/>3.2.1 Game Performance
**ID: NFR1**<br />
TITLE: Game Performance<br />
DESC: The game shall run on a computer with at least 8 GB ram at 30 fps.<br />
RAT: In order for the user to run the game smoothly. <br />
DEP: None. 
### <a name="requirements-controllermastery"/>3.2.2 Controller Mastery
**ID: NFR2**<br />
TITLE: Controller Mastery<br />
DESC: A new player will be able to understand the controls within 5 minutes of gameplay.<br />
RAT: In order for the user to play the game without frustration. <br />
DEP: None. 
### <a name="requirements-platformcompatibility"/>3.2.3 Platform Compatibility
**ID: NFR3**<br />
TITLE: Platform Compatibility<br />
DESC: Game shall run on Microsoft Windows and Mac OS X.<br />
RAT: In order for the game to run on two common platforms. <br />
DEP: None.

## <a name="elemental-combinations"/>4. Elemental Combinations
The spell system involves the combinations of up to three unique elements/spells and one optional collectible item. The three element(s) combination will combine two elements at a time, this will create a spell which will be available for one element combination.If the two elements are the same, a modifier will be applied to the current element and it will be available to be combined with other elements. This modifier bonus will stack up to three times, keep in mind that because elemental combination is sequential you can only apply modifiers to elements and not spells (you can however use a modified element in your spell). Examples have been provided below to demonstrate how two elements combine to make a spell and this spell can then be used with an element to create another spell. To avoid confusion, the term complexity has been introduced which describes how many elements are required to realize the spell. Since we are limiting the spell combination to three unique element/spell the example only goes up to complexity three. Diagrams of higher order combinations are provided only to demonstrate how quickly the spell counter increase. 
![Complexity 2](https://i.imgur.com/5N7dVv2.jpg)
![Complexity 3](https://i.imgur.com/HQi9xCM.jpg)
![Complexity 4](https://i.imgur.com/zfs45Nf.jpg)
![Complexity 5](https://i.imgur.com/YmRN9q5.jpg)

### <a name="elemental-combinations-complexity-2"/>4.1 Complexity 2

| Reactants| Product | Description |
|----------|---------|---------|
| Air + Fire | **Fireball** | Player shoots out a fireball that sets opponents on fire. |
| Air + Water | **Ice** | Player expels a stream of cold air that freezes opponents into a block of ice. |
| Air + Earth | **Sand** | Player expels a stream of sand that pushes and damages opponents. |
| Fire + Water | **Steam** | Player expels a area effect of steam that pushes and damages opponents. |
| Fire + Earth | **Magma** | Player expels a stream of magma that sticks to opponents and sets them on fire. |
| Water + Earth | **Mud** | Player expels a stream of mud that sticks to opponents and slows them down. |

### <a name="elemental-combinations-complexity-3"/>4.2 Complexity 3

| Reactants | Product | Description|
|-----------|---------|---------|
| Air + Fireball | **2 Fireballs** | Player shoots out 2 fireballs that spin and set opponents on fire. |
| Air + Ice | Snow |
| Air + Sand | Tornado |
| Air + Steam | Fog |
| Air + Magma | **Stone** | Player shoots out a large bolder that pushes opponents and damages them. |
| Air + Mud | Dirt |
| Fire + Fireball | Bigger Fireball | Player shoots out a large fireball that sets opponents on fire. |
| Fire + Ice | Water |
| Fire + Sand | **Glass** |
| Fire + Steam | Air |
| Fire + Magma | Plasma |
| Fire + Mud | Brick |
| Water + Fireball | **Steam ball** | Player shoots out a ball of steam that damages and pushes opponents in an area effect. |
| Water + Ice | Glacier |
| Water + Sand | **Quicksand** | A tile in front of the player turns into a quicksand tile. The tile will slowly pull opponents down. |
| Water + Steam | Cloud |
| Water + Magma | Obsidian |
| Water + Mud | Mud |
| Earth + Fireball | **Magma Ball** | Player shoots out a ball of magma that sticks to opponents and sets them on fire |
| Earth + Ice | Tundra |
| Earth + Sand | Desert |
| Earth + Steam | Geyser |
| Earth + Magma | Volcano |
| Earth + Mud | Swamp |

### <a name="elemental-combinations-specials"/>4.3 Collection Items
Collection Items will randomly spawn in the arena during the battle, which can be classified into two subcategories, special elements, and modifiers.  The special elements may be combined with other elements to create new-fresh spells, or used by themselves. While Modifiers will affect the users stats directly, which may be applied upon pickup. Below is a list of some of the Collection items that may be introduced into the game.  

| Special Elements | Description |
|----------|---------|
| **Dark** | Make it difficult for the players to find each other for a short duration. Would still be able to illuminate the map with certain spells including Fire. |
| **Light** | Blinds the characters for a short duration, making it difficult to see. Would not be able to illuminate the map. |
| **Death** | Damage the characters that remain in the area of effect spell. |
| **Life** | Reduced the damage percentage on that player. |
| **Black Hole** | Player shoots out a black hole that slows down and stops at a certain point. Players, spells, and objects are pulled toward the black hole. After a duration of time, the black hole explodes and expels everything that it pulled in. |
| **Tesseract** | Changes the perspective of the map for a short duration. |
| **Invisibility** | Makes the player nearly invisible for a short duration. |
| Worm Hole | Creates two portals on the map, allowing the characters to enter either and come out of the other portal. |
| **Possess**| When cast on the opponent, the caster gains control of their character for a short duration. |
| **Polymorph**| Transforms the target into a turtle for a short duration.


| Modifiers | Description |
|----------|---------|
| **Small Health Potion** | Cures 20 damage from user when picked up. |
| **Health Potion**| Cures 50 damage from user when picked up. |
| **Speed Boost**| Doubles the characters moving speed for a short duration. |

## <a name="diagrams"/>5. Diagrams
### 5.1 Class Diagrams
![Combo Diagram](https://www.lucidchart.com/publicSegments/view/6266863c-9148-44ba-927d-bc92ee8aed50/image.png)
### 5.2 Use Case Diagram
![Use Case](https://www.lucidchart.com/publicSegments/view/df962749-e84c-400a-b98a-617f38d39553/image.png)
### 5.3 Wireframe Diagrams
![Main Menu](https://imgur.com/nsmS3bN.png)
![Host Screen](https://imgur.com/KkfM51C.png)
![Join Screen](https://imgur.com/f8WLv5b.png)
![Options](https://imgur.com/XwJ44kz.png)
![Pause Menu](https://imgur.com/OqtANo3.png)
![Spell Queue](https://imgur.com/PkhAHWc.png)

## <a name="tools"/>6. Tools
* [Unity](https://unity3d.com/)
* [FL Studio](https://www.image-line.com/flstudio/)
* [Komplete](https://www.native-instruments.com/en/products/komplete/)
* [Blender](https://www.blender.org/)
* [Visual Studio](https://visualstudio.microsoft.com/vs/)
* [Mixamo](https://www.mixamo.com)
* [Discord](https://discordapp.com)
* [GitHub Desktop](https://desktop.github.com)

## <a name="downloads"/>7. Downloads
* [Windows x86_64](https://drive.google.com/file/d/1w9gY_zVMc988rtB5GklR5YmAIFiGVejb/view?usp=sharing)
* [Mac OS X](https://drive.google.com/file/d/1jVPAr-w76mo8UOQKUIGG1iXR-ZqYRYIt/view?usp=sharing)