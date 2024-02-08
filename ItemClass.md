# ⚔️ Item Classes

Welcome to the Item Classes page of Dynamic Player Progression and Difficulty!
In this section, we'll explore the various item classes supported by the mod, each offering unique
bonus stats such as additional Attack Damage and/or Durability based on their classification.

The item classes and stats will be presented in the player's inventory through the item tooltip.

![Item Class Stats](images/item_class_stats.png)

## Currently Supported Item Classes:

- 🪓 Axe Class
- 🏹 Bow Class
- ╽╽╽ Claw Class
- ⚔ Claymore Class
- 🏹 Crossbow Class
- 🗡 Dagger Class
- ╽ Fist Class
- ⚔ Great Sword Class
- ▝▜ Gun Class
- ╤ Hammer Class
- ╽ Hand to Hand Class
- ⁂ Magic Spell Book Class
- ↿ Hoe Class
- ⚔ Katana Class
- ⚷ Keyblade Class
- ╿ Mace Class
- ⚒ Paxel Class
- ⛏ Pickaxe Class
- 🔱 Polearm Class
- ⚳ Scythe Class
- 🛡 Shield Class
- ⚒ Shovel Class
- ╲ Spear Class
- ╲ Staff Class
- ⚔ Sword Class
- ⚔ Tachi Class
- ⚚ Wand Class

Most mod items should be supported out of the box.
If you encounter items that are not supported, you have the option to add them via
[data packs][data_packs].

## 🖩 Calculations

The current item level is calculated based on usage and the number of mobs/players killed with the
weapon.

```math
Item Class Experience = (Usage of all Items - Player Deathts) * Item Class Experience Factor 0.75
```

```math
Item Class Level = Item Class Level is based on Item Class Experience and Level Mapping
```

### Penalty

Each death is generally counted as a penalty and will be subtracted from the number of mobs/player
kills.
This ensures a fair balance among players, taking into account those with fewer deaths than others.

Feel free to explore the details of each item class, and enhance your gaming experience with the
dynamic progression provided by Dynamic Player Progression and Difficulty!

[data_packs]: DataPacks.md
