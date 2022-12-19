# APIs

Most MI APIs can be found under the `game` global object, while `window` contains mostly static data, such as
`AmmoTypeID` or more global / general statistics, such as `FiremakingStats`.

## Player

Counter-intuitively perhaps, there is no `game.player` object. The game treats the concept of `player` as mostly combat-related
and this data is stored in `game.combat.player`.

As for all of the other "player data", the game breaks it down into multiple APIs / classes / objects. 
Below you can find a General API overview and some API breakdowns.

## API Overview

Each of the following APIs exist under the `game` object (as `game.bank`, `game.items`, ... experiment a little).

- Player Skill APIs (within `game.<skillname>` objects)
- Skills (`game.skills`, skill data)
- Bank API
- Spells (`ancientSpells`, `archaicSpells`, `auroraSpells`, `curseSpells`, `standardSpells`)
- Character Name (`game.characterName`)
- Combat Areas
- Completion Log
- Current Game Mode
- Dungeons
- Golbin Raid
- GP (Money)
- Items
- Lore
- Maximum Offline Ticks
- Minibar
- Monster Areas
- Monsters
- Normal Attack
- Pets
- Potions
- Prayers
- Settings
- Shop
- Slayer Areas
- Stats (statistics)
- Steam Achievements
- Player Combat Level

## Skill APIs

APIs relating to different skills are mostly located directly under the `game` object, so
for example, `game.agility` object contains properties and methods relating to the Agility skill.

**Usage Example - Setting Skill XP:**

`game.agility.setXP(<value>)`

## Bank
## Spells
## Combat Areas
## Completion Log
## Current Game Mode
## Dungeons
## Golbin Raid
## GP (Money)
## Items
## Lore
## Minibar
## Monster Areas
## Monsters

**Usage Example - Finding monster object by ID:**

`game.monsters.getObjectByID("melvorD:HillGiant")`

**Usage Example - Printing out Giant Crab loot table:**

```js
const crab = game.monsters.getObjectByID("melvorD:GiantCrab");

const drops = crab.lootTable.drops
.map(drop => ({ 
    name: drop.item.name, 
    minQnt: drop.minQuantity, 
    maxQnt: drop.maxQuantity 
}));

console.table(drops);
```

Will print out:

| name              | minQnt        | maxQnt        |
| ----------------- | ------------- | ------------- |
| "Raw Crab"        | 1             | 2             |
| "Treasure Chest"  | 1             | 2             |

## Normal Attack
## Pets
## Potions
## Prayers
## Settings
## Shop
## Slayer Areas
## Slayer

When it comes to the Slayer skill, `game.slayer` contains very little slayer related data or functionality. Consider checking `game.combat.player` and `game.combat.player.manager` objects instead.

For example, information about slayer task completion status can be found in `game.combat.player.manager.slayerTask.completion`. This is an array of slayer task completion amounts from easy to mythical.

## Stats (statistics)
## Steam Achievements