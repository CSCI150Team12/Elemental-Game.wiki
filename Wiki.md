# Welcome to the Elemental-Game wiki!

[1. Description](#description)<br />
[2. Requirements](#requirements)<br />
&nbsp;&nbsp; [2.1 Network](#requirements-network)<br />
&nbsp;&nbsp; [2.2 Collection](#requirements-collection)<br />
&nbsp;&nbsp; [2.3 Stage Design](#requirements-stage-design)<br />
&nbsp;&nbsp; [2.4 Player](#requirements-player)<br />
&nbsp;&nbsp; [2.5 Elemental Combination](#requirements-elemental-combination)<br />
&nbsp;&nbsp; [2.6 Spells](#requirements-spells)<br />
[3. Elemental Combinations](#elemental-combinations)<br />
&nbsp;&nbsp; [3.1 Complexity 2](#elemental-combinations-complexity-2)<br />
&nbsp;&nbsp; [3.2 Complexity 3](#elemental-combinations-complexity-3)<br />
[4. Tools](#tools)<br />
   
## <a name="description"/>1. Description
### Perspective
* Isometric

### Game Genre
* Bullet Hell

### Mechanics
* Elemental Combination system
* Collect elements from environment
* Multiplayer
* Fast paced

## <a name="requirements"/>2. Requirements
### <a name="requirements-network"/>2.1 Network
* Player Synchronization
* Spell Synchronization
* Environment / Player / Spell Synchronization
* Host / Client
### <a name="requirements-collection"/>2.2 Collection
* Falling items - increases with time
* One at a time
* Consumables
* Modifiers
* Special Spells
### <a name="requirements-stage-design"/>2.3 Stage Design
* Dynamic / Shifts
* Blocky
* Low Poly
* Destructible
* Verticality
### <a name="requirements-player"/>2.4 Player
* WASD
* Player looks at mouse location
* Space Jump
* Input for spells
* Input for collectible use
* Has Physics
* Mouse scroll zooms
* When player takes damage, they are more effected by spells
* Double Jumps
* Dashes
### <a name="requirements-elemental-combination"/>2.5 Elemental Combination
* Queue for elements
* Data structure for how spells are combined
* Element Tiers for spell system
* Start with base 4
### <a name="requirements-spells"/>2.6 Spells
* Spell Tiers determine spell effectiveness
* Scalable
* Contributes to knocking opponent off the stage
* Assumption: Every complexity 2 or higher spell, will be composed of 2 spells (each of which can be a combination of other spells, including other complexity 2 or higher spells) 
* Assumption: 'Doubling' up on spells, will result in a modifier(ie. stat increase), not a new spell

## <a name="elemental-combinations"/>3. Elemental Combinations
### <a name="elemental-combinations-complexity-2"/>3.1 Complexity 2

| Reactants| Product |
|----------|---------|
| Air + Fire | Fireball; Lightning |
| Air + Water | Ice; Cloud |
| Air + Earth | Dust |
| Fire + Water | Steam; Vapor |
| Fire + Earth | Magma |
| Water + Earth | Mud |

### <a name="elemental-combinations-complexity-3"/>3.2 Complexity 3

| Reactants | Product |
|-----------|---------|
| Air + Fireball | Fireball |
| Air + Ice | Hail; Snow |
| Air + Dust | Dust Storm |
| Air + Steam | Fog; Cloud |
| Air + Magma | Stone; Obsidian |
| Air + Mud | Muddy Air  |
| Fire + Fireball | Fireball |
| Fire + Ice | Water |
| Fire + Dust | Ash |
| Fire + Steam | Air |
| Fire + Magma | Magma |
| Fire + Mud | Brick |
| Water + Fireball | Steam ball |
| Water + Ice | Glacier |
| Water + Dust | Mud |
| Water + Steam | Cloud |
| Water + Magma | Obsidian |
| Water + Mud | Mud |
| Earth + Fireball | Lava Ball |
| Earth + Ice | Tundra |
| Earth + Dust | Desert |
| Earth + Steam | Gypster |
| Earth + Magma | Volcano |
| Earth + Mud | Swamp |

## <a name="tools"/>4. Tools
* [Unity](https://unity3d.com/)