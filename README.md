# WoW Leveling Guides

Step-by-step leveling guides for World of Warcraft Forever.

**Open the guides: https://fridgeboyai.github.io/WoW-Leveling-Guides/**

## Guides

Choose a race, a class and a specialisation on the start page. There are 23 builds for all nine classes:

| Class | Builds |
|---|---|
| Warrior | Spirit (Horde), Arms, Fury, Protection |
| Paladin | Retribution, Protection |
| Hunter | Beast Mastery, Marksmanship, Survival |
| Rogue | Combat, Subtlety, Assassination |
| Priest | Shadow, Discipline |
| Shaman | Enhancement, Elemental |
| Mage | Frost, Frost for groups of enemies, Arcane |
| Warlock | Affliction, Demonology |
| Druid | Feral, Balance |

Every build has a talent tree that fills up with your level, spells, weapons, armour for every slot, enchants, class quests and tips by level. The Spirit Warrior also has a [full planner](https://fridgeboyai.github.io/WoW-Leveling-Guides/spirit-warrior/planner.html).

Each race has the route of its own starting zone, followed by one shared route for the Horde or the Alliance. Every route comes in four versions: alone or in a group of three, with or without dungeons. Progress, level and the items you ticked are saved in your own browser, separately for each character.

You can link to one guide directly, for example `guide/#undead-mage-frost`.

## Good to know

- Levels and hours are estimates. Quests that need kills are planned for when the quest and its enemies are at most 2 levels above you (4 for normal enemies in a group).
- Auction House prices are from December 2026, for EU PvP Horde.
- Found a mistake? Open an issue with the quest or item name and what you saw in the game.

## Run it yourself

It is a plain website without a build step. Serve the folder and open it:

```bash
python3 -m http.server 8000
```

- `guide/list.js`: races, classes and builds
- `guide/builds/`: one file per build
- `guide/armour/`: weapons and armour per slot, for each build and route
- `guide/talents/`: the talent trees of each class
- `guide/routes/`: eight routes, with the race or class on the steps that need one
- `maps/`: map pictures by the game's map number

## Credits

- Quest data (names, levels, places): [QuestieDB](https://github.com/Questie/QuestieDB) and [Questie](https://github.com/Questie/Questie), made by many contributors. See their [licensing page](https://github.com/Questie/QuestieDB/blob/master/LICENSE.md) before you reuse the route files elsewhere.
- Item and talent data: [wowsims/forever](https://github.com/wowsims/forever), MIT licence.
- Gear and talent advice: the guides named in the planner, next to each item.
- Prices: [WarcraftMaps](https://warcraftmaps.com) and [Forever Goldcraft](https://forevergoldcraft.com/enchants).

World of Warcraft, its map images and its icons belong to Blizzard Entertainment, Inc. This is a fan project, not made or endorsed by Blizzard.
