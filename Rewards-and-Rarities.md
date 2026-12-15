# Rewards and Rarities

## Reward formats

Every entry in `days`, `months`, `milestones` and `fill` is a reward in one of these formats:

| Reward | Example |
| --- | --- |
| Item | `"minecraft:diamond"`, `"diamond*3"` |
| Item with NBT (1.20.1) | `{"item": "diamond_sword", "nbt": "{Damage:10}"}` |
| Item with components (1.21.1+) | `{"item": "diamond_sword[minecraft:damage=10]"}` |
| Item with name and rarity | `{"item": "diamond", "count": 3, "name": "Shiny", "rarity": "rare"}` |
| Command | `{"command": "give %player% emerald 5", "icon": "emerald", "name": "5 Emeralds"}` |
| Several commands | `{"commands": ["...", "..."], "icon": "gold_ingot", "name": "Mining Kit"}` |
| Loot table | `{"loot_table": "minecraft:chests/simple_dungeon", "name": "Dungeon Loot"}` |
| Experience | `{"xp": 50}` |
| No reward on this day | `"skip_day"` |
| Several rewards on one day | `["gold_ingot*4", {"xp": 30}]` |

Without a namespace, `minecraft:` is used. The `name` is shown in the reward screen and is put on
the item the player receives.

The easiest way to get an item with exactly the right NBT is the track editor: hold the item in
your inventory, run `/dailyrewards editor`, pick the day and click the item.

### Item examples

Minecraft 1.20.1:

```json
[
  {"item": "potion", "nbt": "{Potion:\"minecraft:strong_healing\"}"},
  {"item": "crossbow", "nbt": "{Enchantments:[{id:\"quick_charge\",lvl:3s},{id:\"multishot\",lvl:1s}]}"},
  {"item": "enchanted_book", "nbt": "{StoredEnchantments:[{id:\"minecraft:mending\",lvl:1s}]}"},
  {"item": "leather_boots", "nbt": "{display:{color:11546150}}"},
  {"item": "red_bed", "nbt": "{display:{Lore:['{\"text\":\"Sleep tight!\",\"color\":\"gray\"}']}}"}
]
```

Minecraft 1.21.1:

```json
[
  {"item": "potion[minecraft:potion_contents={potion:\"minecraft:strong_healing\"}]"},
  {"item": "crossbow[minecraft:enchantments={levels:{\"minecraft:quick_charge\":3,\"minecraft:multishot\":1}}]"},
  {"item": "enchanted_book[minecraft:stored_enchantments={levels:{\"minecraft:mending\":1}}]"},
  {"item": "leather_boots[minecraft:dyed_color={rgb:11546150}]"},
  {"item": "red_bed[minecraft:lore=['{\"text\":\"Sleep tight!\",\"color\":\"gray\"}']]"}
]
```

Minecraft 1.21.11 and newer:

```json
[
  {"item": "potion[minecraft:potion_contents={potion:\"minecraft:strong_healing\"}]"},
  {"item": "crossbow[minecraft:enchantments={\"minecraft:quick_charge\":3,\"minecraft:multishot\":1}]"},
  {"item": "enchanted_book[minecraft:stored_enchantments={\"minecraft:mending\":1}]"},
  {"item": "leather_boots[minecraft:dyed_color=11546150]"},
  {"item": "red_bed[minecraft:lore=[{text:\"Sleep tight!\",color:\"gray\"}]]"}
]
```

Quotes inside the NBT or component text need a backslash, as in the examples.

### Commands

Commands run as the player with permission level 4, so `@s` and `~ ~ ~` refer to the player.
These placeholders are replaced: `%player%` (name), `%uuid%`, `%day%`, `%track%` (track id),
`%streak%` (days in a row) and `%total%` (all days of the track so far). Give command rewards an
`icon` and a `name`, otherwise players don't know what they get.

Rewards of items or loot tables that don't exist (e.g. a removed mod) are not lost, they stay
claimable and the player is asked to tell an admin.

## Rarities

Every reward has a rarity: `common` (default), `uncommon`, `rare`, `epic` or `legendary`. It is
shown as a colored gem on the day. In the door calendar, doors with a `rare` or better reward get
a small star, even while they are still closed.

## Random rewards

Days without an entry can be filled automatically with `fill`.

**Random items like Daily Rewards 5.x:**

```json
"fill": {
  "mode": "random",
  "normal": ["bread*8", "torch*16", "iron_ingot*4"],
  "rare": ["diamond", "golden_apple"],
  "rare_chance": 7
}
```

`rare_chance: 7` means that about one in seven filled days gets an item of the `rare` list. The
optional `loot_bag` list and `loot_bag_chance` work the same way.

**Repeat the list:** `"fill": {"mode": "repeat"}` repeats `days` until the month is full.

**Better rewards for loyal players:** with `"mode": "weighted"` every empty day rolls a rarity by
weight and takes an item from that pool. Better pools unlock after a number of played days in
this track:

```json
"fill": {
  "mode": "weighted",
  "pools": {
    "common": ["bread*16", "torch*32"],
    "uncommon": ["iron_ingot*8"],
    "rare": ["diamond*4"],
    "epic": ["netherite_scrap*2"],
    "legendary": ["enchanted_golden_apple"]
  },
  "weights": {"common": 40, "uncommon": 30, "rare": 15, "epic": 10, "legendary": 5},
  "unlock_days": {"rare": 30, "epic": 90, "legendary": 180}
}
```

`weights` and `unlock_days` are optional, the values above are the defaults. `common` and
`uncommon` are unlocked from the start. The `monthly` track of the `modern` preset uses this mode.

Days you set yourself (in the file or the editor) are never replaced by `fill`. Use `skip_day`
for a day that should stay empty.
