# Network system
* Player Syncronization
* Spell Synchronization
* Environment / Player / Spell Syncronization
* Host / Client
# Element collection system
* Collect from environment
* Start with base 4
# Stage design
* Blocky
* Can be broken into voxel
# Player controller
* WASD
* Player looks at mouse location
* Space Jump
* Input for spells
* Has Physics
* Mouse scroll zooms
* When player takes damage, they are more effected by spells
* Double Jumps
* Dashes
# Elemental combination system
* Queue for elements
* Data structure for how spells are combined
* Element Tiers for spell system
# Spell system
* Spell Tiers determine spell effectiveness
* Scalable
* Contributes to knocking opponent off the stage
* Assumption: Every complexity 2 or higher spell, will be composed of 2 spells (each of which can be a combination of other spells, including other complexity 2 or higher spells) 
* Assumption: 'Doubling' up on spells, will result in a modifier(ie stat increase), not a new spell
