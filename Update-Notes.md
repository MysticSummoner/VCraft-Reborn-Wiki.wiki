# **1.2.0**
## _The Survival Alpha_
### Changes
* Chokers now Snap when prey escapes like they were supposed to
* Temporarily disabled releasing mobs on death.
* Wither Skeletons no longer drop bones and bone bits.
### New Common Items
* Unremarkable Ring
  * Used as a basic crafting material for now
### New Rare/Special Digestion Drops
* Piglin Trinket
  * 10% Chance from Piglins
* Necrotic Bone
  * 7% Chance from Wither Skeletons
* Eye of Undying
  * Guaranteed drop from Evokers
### New Crafting Recipes
I don't have enough time to take screenshots of all of these and upload them to imgur to add here, so all recipes are automatically added to the player's recipe book when they first log in (for those of you that don't use JEI)
* Choker
* Piglin Choker
* Shulker Choker
* Acid Ring [Common]
* Acid Ring [Rare]
* Photosynthetic Ring
* Wither Pendant
* Necromancing Table
* Totem of Undying (Uses Eye of Undying)
### Obtainable from Villagers:
The tiers in parenthesis are what level you have to get the villager to in order to have a chance to find the listed trade.
* Armorer
  * Paladin's Buckler (Master)
* Toolsmith
  * Unremarkable Ring (Novice)
  * Ease Pendant (Expert)
* Cleric
  * Acid Ring [Epic] (Journeyman)
  * Acid Ring [Legendary] (Master)
* Wandering Trader
  * Shadowfall
### Bugfixes
* Tattered pet collars weren't saving their associated entity's data like they were supposed to.

***

# **1.1.0**
### Necromancing Table
* [Necromancing Table](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Necromancing-Table)
* A Special table that allows specific types of mobs to be revived after being digested, the applicable mob types are:
  * Villagers
    * Villager Skull
  * Tamed Mobs
    * Tattered Collar
### Swallowing Speed
* Swallowing Speed now follows an exponential curve function, meaning you are punished more for not looking as far up but get more rewarded for looking upwards.
* Decreased minimum Swallowing Speed from 20% -> 15%
### Overwhelmed
* Overwhelmed now decreases speed of Swallowing, Digesting, and Absorbing depending on how high it is
  * Swallowing Speed decreases by 2% per Overwhelmed, up until 50 where swallowing is completely disabled.
  * Digestion Speed begins decreasing at 25 Overwhelmed and scales linearly up to -40% at 100 Overwhelmed
  * Absorption Speed begins decreasing at 40 Overwhelmed and scales linearly up to -60% at 100 Overwhelmed
* Overwhelmed gain now increases depending on missing player health, increasing by 3% per missing player health.
* The calculation for deciding how quickly overwhelmed drains now takes into account swallow amount.
### Prey Escape Chances
* Prey Escape chance now increases by 1.2% per missing player HP
* Prey Escape chance gets a 1.3x multiplier for 4.5 seconds after the player sprints and 1.75 seconds after the player jumps.
### removeMaxSize Gamerule
* Replaces Expansion Ring's function
### Expansion Ring
* Has been removed from the mod due to the removeMaxSize Gamerule replacing it
### Stats Display Changes
* Absorption Now Displays Special Effects of Current Absorption Type
### New Curio Items
* [Choker](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Choker)
* [Piglin Choker](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Piglin-Choker)
* [Shulker Choker](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Shulker-Choker)
* [Ease Pendant](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Ease-Pendant)
* [Photosynthetic Ring](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Photosynthetic-Ring)
* [Shadowfall](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Shadowfall)
* [Paladin's Buckler](https://github.com/MysticSummoner/VCraft-Reborn-Wiki/wiki/Paladin's-Buckler)
### Ring Recalculations
* Due to changes in how rings are applied, rings can no longer be stacked
### Maxima Ring
* Due to it no longer being able to stack with itself, its effect has been increased from 1200% -> 2000%
### Wiki Changes
* Added to Special Entity Cases:
  * Special Struggle Effects
  * Special Absorption Effects