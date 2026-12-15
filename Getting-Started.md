# Getting Started

## Installation

Put the Daily Rewards jar for your loader (Fabric, Forge or NeoForge) into the `mods` folder of the server.
Fabric also needs the Fabric API.

Players should install the mod as well. Without it they can still join and get their rewards, but
they claim them in the chat instead of the reward screen and don't see toasts, the inventory button
or the key binding.

## First start

On the first start the mod creates its files:

```
config/daily_rewards/
├── daily_rewards.cfg        general settings
├── client.cfg               inventory button of the player (client only)
└── tracks/
    ├── welcome_package.json
    ├── monthly.json
    ├── login_streak.json
    ├── advent.json
    └── christmas.json
```

That's all. The defaults are meant to work on most servers.

## What players see

1. A player joins and plays. After 30 minutes online (the setting `rewardTimePerDay`, tracks can
   use their own time) the reward of the day is ready.
2. A toast and a chat message say that a reward is ready. The chat message can be clicked.
3. The player opens the rewards with `/dailyrewards`, the gift button in the inventory or a key
   they can bind in the controls, and claims the reward with a click or with "Claim all".

When a player joins with rewards they haven't claimed yet, the chat lists them. By default this
happens once per day, so players aren't reminded on every reconnect. See `joinReminder` in
[Configuration](Configuration).

A new reward day starts at midnight in the server's time zone. Use `timeZone` and `resetHour` if
your players live in another time zone.

## Changing the rewards

There are two ways to change rewards:

- **In game:** `/dailyrewards editor` opens the track editor (operators level 3). Pick a track and
  a day, then click an item in your inventory. Enchantments, names and other item data are kept.
- **In the files:** edit a file in `config/daily_rewards/tracks/`, then run
  `/dailyrewards import <track>`.

Why `import`? On the first start of a world the track files are copied into the world, and from
then on the world copy is used. This keeps the rewards of a world stable when the file changes.
`/dailyrewards reload` shows a hint when a file differs from the world copy. If you prefer that the
files always win, set `trackSource=config` in `daily_rewards.cfg`.

## Choosing a preset

| Preset | Tracks |
| --- | --- |
| `modern` (default) | welcome package, monthly rewards, login streak, advent calendar, Christmas |
| `server` | like `modern`, but the monthly rewards use commands, e.g. for server currencies |
| `classic` | the daily and special rewards of Daily Rewards 5.x with the 5.x screens |

`/dailyrewards preset <name>` adds the tracks of a preset. Existing tracks are only replaced with
`/dailyrewards preset <name> overwrite`, which creates a backup first.

## Common questions

**A player doesn't get a reward.** The player has to be online for the minutes of the track on
that day. `/dailyrewards` shows the time left. Players can also be excluded by `players` or
`permission_level` in the track file.

**I don't want the advent calendar.** `/dailyrewards disable advent` (and `christmas`). Event tracks
are only visible during their dates anyway.

**The chat message on join is annoying.** Set `joinReminder=once_per_week` or
`showUnclaimedRewardsOnPlayerJoin=false`.

**Can rewards be claimed only at an NPC?** Yes, see "Rewards only at an NPC" in
[Configuration](Configuration).

**Where is the player data?** In the world: `<world>/data/daily_rewards_players.dat` and
`daily_rewards_tracks.dat`.
