# Example Tracks

Save an example as `config/daily_rewards/tracks/<id>.json`, adjust the rewards and run
`/dailyrewards import <id>`. The new track shows up as its own tab.

## 7 day login streak

Starts again after a missed day. Long streaks get a bonus.

```json
{
  "title": "Login Streak",
  "icon": "minecraft:blaze_powder",
  "type": "streak",
  "missed_days": "reset",
  "online_minutes": 10,
  "days": [
    "bread*8",
    "iron_ingot*4",
    ["gold_ingot*4", {"xp": 30}],
    "experience_bottle*8",
    "emerald*3",
    "golden_carrot*8",
    {"item": "diamond", "count": 2, "rarity": "rare"}
  ],
  "milestones": {
    "30": [{"item": "enchanted_golden_apple", "rarity": "epic"}],
    "100": [{"item": "netherite_scrap", "count": 2, "rarity": "epic"}]
  }
}
```

## Long streak with milestones

A 7 day round for loyal players, with bonuses after 7, 14, 30, 60 and 100 days in a row. With
`keep` a missed day costs no daily reward, the next played day continues the round. The milestones
count days in a row, so after a missed day they count from 1 again.

```json
{
  "title": "Loyalty Streak",
  "icon": "minecraft:emerald",
  "type": "streak",
  "missed_days": "keep",
  "days": ["bread*8", "iron_ingot*4", "coal*16", "gold_ingot*4", "emerald*3", "golden_carrot*8", "diamond"],
  "milestones": {
    "7": ["diamond*2"],
    "14": [{"item": "golden_apple", "count": 2, "rarity": "uncommon"}],
    "30": [{"item": "enchanted_golden_apple", "rarity": "rare"}],
    "60": [{"item": "netherite_scrap", "count": 2, "rarity": "epic"}],
    "100": [{"item": "netherite_ingot", "rarity": "legendary"}]
  }
}
```

## Monthly rewards with random fill

Every played day of the month gives a reward. The first days are fixed, the rest is filled at
random, now and then with something rare.

```json
{
  "title": "Daily Rewards",
  "icon": "minecraft:chest",
  "type": "monthly",
  "days": ["bread*8", "torch*16", "iron_ingot*4"],
  "fill": {
    "mode": "random",
    "normal": ["bread*8", "cooked_beef*8", "oak_log*16", "coal*12", "arrow*16"],
    "rare": ["diamond", "golden_apple", "name_tag"],
    "rare_chance": 7
  }
}
```

## Weekly rewards

Starts again every Monday. Good for small rewards that players can collect every week.

```json
{
  "title": "Weekly Rewards",
  "icon": "minecraft:clock",
  "type": "weekly",
  "online_minutes": 15,
  "days": [
    "bread*16",
    "torch*32",
    "iron_ingot*8",
    {"xp": 100},
    "gold_ingot*8",
    "emerald*5",
    {"item": "diamond", "count": 2, "rarity": "rare"}
  ]
}
```

## Reward after one hour of playtime

The reward of the day is ready after 60 minutes online on that day. `/dailyrewards` shows the
minutes left. For all tracks at once, set `rewardTimePerDay` in `daily_rewards.cfg` instead.

```json
{
  "title": "Playtime Reward",
  "icon": "minecraft:clock",
  "type": "monthly",
  "online_minutes": 60,
  "fill": {"mode": "repeat"},
  "days": ["iron_ingot*8", "gold_ingot*4", {"item": "diamond", "rarity": "rare"}]
}
```

## Welcome package

Seven rewards for new players, one per played day. Players who joined before the track was added
get it as well. The tab disappears after the last reward was claimed.

Minecraft 1.20.1:

```json
{
  "title": "Welcome Package",
  "icon": "minecraft:barrel",
  "type": "once",
  "order": -1,
  "online_minutes": 0,
  "days": [
    {"item": "wooden_pickaxe", "name": "Starter Pickaxe", "nbt": "{Enchantments:[{id:\"efficiency\",lvl:1s}]}"},
    "bread*16",
    "iron_ingot*8",
    "red_bed",
    {"item": "iron_sword", "rarity": "uncommon"},
    {"item": "diamond", "count": 2, "rarity": "uncommon"},
    {"item": "enchanted_book", "rarity": "rare", "nbt": "{StoredEnchantments:[{id:\"fortune\",lvl:2s}]}"}
  ]
}
```

Minecraft 1.21.1:

```json
{
  "title": "Welcome Package",
  "icon": "minecraft:barrel",
  "type": "once",
  "order": -1,
  "online_minutes": 0,
  "days": [
    {"item": "wooden_pickaxe[minecraft:enchantments={levels:{\"minecraft:efficiency\":1}}]", "name": "Starter Pickaxe"},
    "bread*16",
    "iron_ingot*8",
    "red_bed",
    {"item": "iron_sword", "rarity": "uncommon"},
    {"item": "diamond", "count": 2, "rarity": "uncommon"},
    {"item": "enchanted_book[minecraft:stored_enchantments={levels:{\"minecraft:fortune\":2}}]", "rarity": "rare"}
  ]
}
```

Minecraft 1.21.11 and newer:

```json
{
  "title": "Welcome Package",
  "icon": "minecraft:barrel",
  "type": "once",
  "order": -1,
  "online_minutes": 0,
  "days": [
    {"item": "wooden_pickaxe[minecraft:enchantments={\"minecraft:efficiency\":1}]", "name": "Starter Pickaxe"},
    "bread*16",
    "iron_ingot*8",
    "red_bed",
    {"item": "iron_sword", "rarity": "uncommon"},
    {"item": "diamond", "count": 2, "rarity": "uncommon"},
    {"item": "enchanted_book[minecraft:stored_enchantments={\"minecraft:fortune\":2}]", "rarity": "rare"}
  ]
}
```

## Rewards for supporters

Only listed players get this track (names or UUIDs). Saved as `supporter.json`, more players can
be added in game with `/dailyrewards access supporter add <player>`. An empty list means that all
players get the track.

```json
{
  "title": "Supporter Rewards",
  "icon": "minecraft:nether_star",
  "type": "monthly",
  "players": ["Steve", "Alex"],
  "fill": {"mode": "repeat"},
  "days": [
    "diamond",
    "emerald*8",
    {"item": "golden_apple", "count": 2, "rarity": "rare"}
  ]
}
```

For a track only for operators or staff, use `"permission_level": 2` instead of `players`.

## Command rewards

Commands can give anything other mods or plugins offer, e.g. server money, ranks or effects. This
example only uses vanilla commands.

```json
{
  "title": "Daily Boost",
  "icon": "minecraft:potion",
  "type": "monthly",
  "fill": {"mode": "repeat"},
  "days": [
    {"command": "effect give @s minecraft:haste 600 1", "icon": "golden_pickaxe", "name": "10 min Haste"},
    {"command": "effect give @s minecraft:luck 600", "icon": "rabbit_foot", "name": "10 min Luck"},
    {"loot_table": "minecraft:chests/simple_dungeon", "name": "Dungeon Loot"}
  ]
}
```

## Server money, crate keys and ranks

Money every day, a crate key on day 7 and a rank after 30 days in a row. `%player%` is replaced by
the player's name. The commands below are examples, use the ones of your economy, crate and
permission mod. Commands run when the player claims the reward, `"auto_claim": true` runs them
right away.

```json
{
  "title": "Server Rewards",
  "icon": "minecraft:gold_ingot",
  "type": "streak",
  "missed_days": "keep",
  "days": [
    {"command": "eco give %player% 100", "icon": "gold_nugget", "name": "100 Coins"},
    {"command": "eco give %player% 150", "icon": "gold_nugget", "name": "150 Coins"},
    {"command": "eco give %player% 200", "icon": "gold_nugget", "name": "200 Coins"},
    {"command": "eco give %player% 250", "icon": "gold_ingot", "name": "250 Coins"},
    {"command": "eco give %player% 300", "icon": "gold_ingot", "name": "300 Coins"},
    {"command": "eco give %player% 400", "icon": "gold_ingot", "name": "400 Coins"},
    {"command": "crate key give %player% vote 1", "icon": "tripwire_hook", "name": "Vote Crate Key", "rarity": "rare"}
  ],
  "milestones": {
    "30": [{"command": "lp user %player% parent add vip", "icon": "nether_star", "name": "VIP Rank", "rarity": "epic"}],
    "100": [{"command": "dailyrewards access supporter add %player%", "icon": "beacon", "name": "Supporter Rewards", "rarity": "legendary"}]
  }
}
```

The 100 day milestone adds the player to the `supporter` track from
[Rewards for supporters](#rewards-for-supporters).

## Modpack items

Items of other mods work like vanilla items, with the full item id. NBT and components work as
well, the easiest way to copy an item with all its data is the track editor.

Minecraft 1.20.1:

```json
{
  "title": "Modpack Rewards",
  "icon": "minecraft:chest",
  "type": "monthly",
  "fill": {"mode": "repeat"},
  "days": [
    "create:andesite_alloy*16",
    "mekanism:ingot_osmium*8",
    "ae2:certus_quartz_crystal*16",
    "create:brass_ingot*8",
    {"item": "twilightforest:fiery_sword", "nbt": "{Enchantments:[{id:\"minecraft:fire_aspect\",lvl:2s}]}", "rarity": "epic"}
  ]
}
```

Minecraft 1.21.1:

```json
{
  "title": "Modpack Rewards",
  "icon": "minecraft:chest",
  "type": "monthly",
  "fill": {"mode": "repeat"},
  "days": [
    "create:andesite_alloy*16",
    "mekanism:ingot_osmium*8",
    "ae2:certus_quartz_crystal*16",
    "create:brass_ingot*8",
    {"item": "twilightforest:fiery_sword[minecraft:enchantments={levels:{\"minecraft:fire_aspect\":2}}]", "rarity": "epic"}
  ]
}
```

Minecraft 1.21.11 and newer:

```json
{
  "title": "Modpack Rewards",
  "icon": "minecraft:chest",
  "type": "monthly",
  "fill": {"mode": "repeat"},
  "days": [
    "create:andesite_alloy*16",
    "mekanism:ingot_osmium*8",
    "ae2:certus_quartz_crystal*16",
    "create:brass_ingot*8",
    {"item": "twilightforest:fiery_sword[minecraft:enchantments={\"minecraft:fire_aspect\":2}]", "rarity": "epic"}
  ]
}
```

If a mod is removed later, its rewards stay claimable until the item exists again.

## A one-day event

A server birthday on March 14, every year:

```json
{
  "title": "Server Birthday",
  "icon": "minecraft:cake",
  "type": "event",
  "start": "03-14",
  "end": "03-14",
  "days": [
    ["cake", "firework_rocket*16", {"item": "diamond", "count": 3, "rarity": "rare"}]
  ]
}
```

More about events on the page [Advent Calendar](Advent-Calendar).
