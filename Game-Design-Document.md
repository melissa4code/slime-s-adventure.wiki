by: @melissa4code

# Overview
**Working title:** Slime's Adventure

**One-sentence pitch:** A slime adventures through a dungeon, growing stronger through fights with other monsters and adventurers.

# Core Design Elements
## Player Goal
The player's goal is to get as deep as possible into the dungeon without dying. A long-term goal is to escape the dungeon by reaching the deepest floor.

## Rules and Mechanics
* move around a tile based map
* use potions to heal and change forms (power up attack/defense/max health)\*

\* change forms is an additional feature

## Challenge/Obstacles
* dungeon floor layouts change randomly each visit - making it a challenge to locate the stairs to the next floor
* hostile monsters and humans target the player

## Feedback
* UI health bars to indicate player (and enemy?) health
* Slime's colour to indicate active potion buffs
* UI icons to indicate active (de)buffs
* Visual effects like animations to indicate taking damage and dealing damage

# Art and Visuals
## Inspiration & Concept Art

## Unifying Colours

# Future Features and Open Questions
## Additional Features
* use items found to power up abilities (medium)
* progression system: permanent upgrades to abilities that carries over between deaths (medium)
* change colour depending on potion consumed to also buff stats depending on colour (high)

## Issues or Questions
* should enemies always move towards the player/patrol a route or should enemies have a detection range for targeting the player?

# Additional Information
## Player Experience
### Core Loop
#### Explore Loop
move around the map -> pick up items -> fight enemies -> progress deeper -> repeat
#### On Death
die -> loose temporary power ups -> return to start -> explore loop

### Difficulty Curve
* enemies get stronger the further into the dungeon (every 10 floors)
* availability of healing items shrinks?

### Player Experience / Game Feel
* 

## Target Market
### Genre
* Roguelike

### Target Audience
* 

### Target Platform
* PC/Mac
* gamepad controls
* monitor screen size

### Monetization Notes
* "Premium" pay once for the entire game
  * session length depends on survival - longer the more powerful
* F2P
  * play add after death for opportunity to revive on spot?
  * add option for playing add for healing/powerup