# Data files / Data Packs 🗃️

Customize the mod's behavior with Data files / Data Packs, offering flexibility and personalization
for players and server owners.

## 📦 Item Classes

The mod introduces various item classes, each with unique characteristics and progression mechanics.
By default, the mod supports mapping item classes to specific items.
If you encounter items not supported, you can add them via data packs.

### Data files 📄

Find data files in the `data/dynamic_progression_and_difficulty/tags/items` directory.
Create a new file within your mod or resource pack to add items to existing item classes.

Example data file:

```json
{
  "replace": false,
  "values": [
    "minecraft:shield",
    {"id": "ageofweapons:shield_diamond", "required": false},
    {"id": "ageofweapons:shield_gold", "required": false},
    ...
  ]
}
```

Optional items are marked with `required: false` to prevent errors if the item is absent.
Useful for resource packs where item presence is uncertain.

For owned mods, add items like:

```json
{
  "replace": false,
  "values": [
    "minecraft:wooden_axe",
    "minecraft:stone_axe",
    ...
  ]
}
```

### Item Class files 📂

Overview of item classes and their data files:

| Item Class | Data File                                                                    |
|------------|------------------------------------------------------------------------------|
| Boots      | `data/dynamic_progression_and_difficulty/tags/items/armor/boots.json`        |
| Chestplate | `data/dynamic_progression_and_difficulty/tags/items/armor/chestplate.json`   |
| Helmet     | `data/dynamic_progression_and_difficulty/tags/items/armor/helmet.json`       |
| Leggings   | `data/dynamic_progression_and_difficulty/tags/items/armor/leggings.json`     |
| Axe        | `data/dynamic_progression_and_difficulty/tags/items/melee_weapon/axe.json`   |
| Bow        | `data/dynamic_progression_and_difficulty/tags/items/ranged_weapon/bow.json`  |
| Shield     | `data/dynamic_progression_and_difficulty/tags/items/shield/shield.json`      |
| Sword      | `data/dynamic_progression_and_difficulty/tags/items/melee_weapon/sword.json` |
| ...        | ...                                                                          |
