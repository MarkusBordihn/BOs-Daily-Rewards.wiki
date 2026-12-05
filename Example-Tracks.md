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

## Welcome package

Seven rewards for new players, one per played day. Players who joined before the track was added
get it as well. The tab disappears after the last reward was claimed.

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
