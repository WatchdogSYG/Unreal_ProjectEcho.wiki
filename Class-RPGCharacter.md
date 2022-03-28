`class PROJECTECHO_API ARPGCharacter : public ACharacter`
******
## Summary
The `RPGCharacter` is the base `ACharacter` class that parents all _combat-able_ entities in the game. This includes:
- Playable characters and party members (`PartyCharacter` extends `RPGCharacter`)
- NPCs (not hostile and will not fight, but have behaviours on the receiving side of combat)
- Enemies (`NPCharacter` extends `RPGCharacter`)
- Bosses (`BossCharacter` extends `RPGCharacter`)

The `RPGCharacter` does not encompass the following since they only require health and death functionality.
- Idle creatures
- Damageable Objects and Barriers (runic circle, destructable portals)
- Destructable attacks and projectiles.

******
## Members
### Resources
1. Health  
The primary resource used in the game.  
Starts with full health and must implement a death function.
Must implement a function that allows healing and damage.

1. Mana
The secondary resource used in the game. Used to perform actions.  
Starts with full mana.  
Must implement a function which allows healing and damage of mana.

1. Stun
A resource that determines when an `RPGCharacter` gets stuned.  
Starts at 0. When it reaches the threshhold it resets to zero and a stun is applied.

### Functionality
1. +- Health
2. +- Mana
3. +- Stun, Stun framework
4. Apply and manage buffs

#### Controls & Combat
A possessed `RPGCharacter` may implement behaviour based off the following inputs.

1. Movement
### Interface and Animations
#### UI
1. Nameplate  
This includes a health bar, name (if any), AI/Difficulty Level, Stun bar if neccesary. The nameplate will float in the world above the `RPGCharacter`'s model.
2. Viewport HUD  
- Health, mana, stun display
- Crosshair and targeting UI
- Subtitles and dialogue

#### Animations
1. Idle
2. Stun
3. Walking
