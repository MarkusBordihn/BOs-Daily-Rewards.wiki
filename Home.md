# Daily Rewards

![Daily Rewards][logo]

Daily Rewards gives players a reward for every day they play. A player earns the reward of the day
by staying online for a few minutes and claims it with one click in the reward screen. It works on
servers and in single player worlds, without any setup.

This wiki is about Daily Rewards 6.0. Older versions are described in
[Daily Rewards 5.x](#daily-rewards-5x).

## What is included

On the first start the `modern` preset installs five reward tracks:

| Track | Type | Rewards |
| --- | --- | --- |
| Welcome Package | `once` | 7 starter rewards for new players, one per played day |
| Monthly Rewards | `monthly` | one reward per played day, new random rewards every month |
| Login Streak | `streak` | 7 days in a row, starts again after a missed day, bonus after 30 and 100 days |
| Advent Calendar | `event` | December 1 to 24, St. Nicholas on day 6, Elytra on Christmas Eve |
| Christmas | `event` | December 25 and 26 |

Each track is one JSON file in `config/daily_rewards/tracks/`. You can change the rewards in game
with the track editor or in the file, remove tracks you don't want and add your own.

![Monthly rewards](images/calendar_screen.png)

## Pages

- [Getting Started](Getting-Started): installation, first start, what players see
- [Reward Tracks](Reward-Tracks): track types, missed days, online time
- [Rewards and Rarities](Rewards-and-Rarities): items, NBT, commands, loot tables, random rewards
- [Example Tracks](Example-Tracks): track files to copy and adjust
- [Advent Calendar](Advent-Calendar): the December tracks and your own events
- [Commands](Commands)
- [Configuration](Configuration): `daily_rewards.cfg` and `client.cfg`
- [Testing Your Setup](Testing-Your-Setup): try tracks without waiting for the next day
- [Data Packs and Modpacks](Data-Packs-and-Modpacks)
- [Updating from 5.x](Updating-from-5.x)

All track options are listed on [Reward Tracks](Reward-Tracks#track-options).

## Screens

Every track has a screen style. Players can switch the style if the server allows it.

| Calendar | Streak |
| --- | --- |
| ![Calendar](images/calendar_screen.png) | ![Streak](images/streak_screen.png) |

| Advent calendar | Banner |
| --- | --- |
| ![Advent calendar](images/advent_screen.png) | ![Banner](images/banner_screen.png) |

| Classic (5.x look) | Track editor |
| --- | --- |
| ![Classic](images/classic_screen.png) | ![Track editor](images/track_editor.png) |

## Daily Rewards 5.x

Daily Rewards 5.x is the version for Minecraft 1.16.5 to 1.20.6 (Forge). Its configuration works
differently:

- [Commands (5.x)](Commands-5.x)
- [Configuration (5.x)](Configuration-5.x)
- [Customization (5.x)](Customization-5.x)
- [Data Structure (5.x)](Data-Structure-5.x)

[logo]: logo_header.png
