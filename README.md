# Manual-SMG1
A manual Archipelago randomizer for Super Mario Galaxy 1.

## Overview
### What locations get shuffled?
All Power Star become locations to be checked. 1-Ups, Life Mushrooms, Lumalee Shops, ? Coins, and Purple Coins can also be optionally included as locations.

### Which items can be in another player's world?
Stars, letters, and Grand Stars which gate access to the different worlds are always in the item pool. Additionally, the ability to use Mario's movement, power-ups, and certain level mechanics can be randomized, as well as access to Prankster Comet missions, both by comet type and by galaxy-specific Comet Medal items.

### What is needed to play this?
A 121 star file is recommended. However, as long as the Grand Finale goal isn't chosen and the checks "The Star Festival" and "Grand Finale Purple Coins" are excluded, a 120 star file should work just fine. Because this is unmodded, either the Wii or the Switch version will work!

## Important Information
To allow for more flexibility with settings, there currently are no checks to make sure that item count is less than location count. Please, please, please check your settings in a solo generation before submitting them to a multiworld, especially if you plan to not use any of the additional sanities! Generally speaking, as long as you have one of ? coins or 1-ups enabled, you should be good, but please double check.

## Items
### Grand Stars
These lock access to the different domes of the game. One will be given as a starting item, and they do count as Power Stars.

### Movement
Seven of Mario's abilities can be randomized. These are:
 - Spin: Skating is included. Most other actions that involve shaking the remote aren't, but if you're not sure, feel free to ask!
 - Ground Pound
 - Backflip
 - Sideflip
 - Triple Jump: This includes Double Jump.
 - Wall Jump: Wall sliding is NOT included.
 - Long Jump
   
In addition, Spin and Triple Jump can be optionally split into two Progressive items. These are:
 - Progressive Spin: The first one allow for spinning on the ground and underwater as well as skating, while the second allows for spinning in the air.
 - Progressive Triple Jump: The first allows just Double Jumps, and the second allows Triple Jumps.

### Power-Ups
The randomized power-ups are:
 - Ice Flower
 - Fire Flower
 - Bee Mushroom
 - Boo Mushroom
 - Spring Mushroom
 - Rainbow Star
 - Red Star

Generally, any functionality a power-up has by shaking the remote is not tied to Spin, excluding skating with the Ice Flower.

### Mechanics
There are eleven randomized level mechanics. These are:
 - The Star Ball
 - Bubbles
 - Ray Surfing
 - Koopa Shells
 - Cannons
 - Pull Stars
 - Sling Pods
 - Bolts and Valves (under the item name "Screwdriver")
 - Tornadoes
 - Floaty Fluff
 - Bob-ombs (Specifically, Bob-ombs blowing up cages and trash piles)

### Comets
Depending on the setting, either all comets will be locked behind a single Prankster Comets item, all will be available from the start, or each type will be locked individually. Additionally, "Comet Medal" items can be added to further lock each galaxy's comets individually.

## Misc. Information
### Mario vs. Luigi
All logic for this randomizer is for Mario's jump height. As such, it is likely that playing as Luigi will let you break logic. If it is wanted, it is possible to randomize access to Luigi as well, but this doesn't affect logic either.

### Deathlink
A death is defined as when Mario or Luigi loses a life to any reason other than a received deathlink. When a deathlink is received, no checks can be collected until Mario or Luigi loses a life.

### Bugs/Improvements
If you encounter any bugs with logic, generation, or just want to give feedback on the implementation, please leave them in the Discord thread! I check it somewhat regularly, so I'll be sure to see it.

