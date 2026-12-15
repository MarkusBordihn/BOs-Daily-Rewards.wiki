# Reward Tracks

A track is a list of rewards with its own rules: when a reward is given, what happens after a
missed day and which screen shows it. Players see one tab per track. Each track is one file in
`config/daily_rewards/tracks/`, the file name is the track id (`login_streak.json` is
`login_streak`).

## Track types

| Type | Day 1 is | Use it for |
| --- | --- | --- |
| `monthly` | the first played day of the month | classic daily rewards, new rewards every month |
| `weekly` | the first played day of the week (weeks start on Monday) | small weekly rotations |
| `streak` | the first day of a streak | login streaks with bonuses for long streaks |
| `event` | the `start` date | advent calendars, holidays, server anniversaries |
| `once` | the first played day after the track was added | welcome packages, one-time gifts |

A track gives at most one reward day per day. If a day has several rewards, the player gets all of
them.

## Missed days

`missed_days` decides what happens when a player doesn't play on a day:

| Value | Effect | Default for |
| --- | --- | --- |
| `keep` | the next played day gives the next reward, nothing is lost | all types except `event` |
| `reset` | the streak starts again at day 1 | |
| `calendar` | every reward belongs to a date, missed dates stay missed (not for `streak` and `once`) | `event` |

The `login_streak` preset uses `reset`. With `keep` a player who plays 10 days in a month gets the
rewards of day 1 to 10, no matter on which dates.

Days on which a track was disabled (also for part of the day) are not missed days: a `reset` track
continues where it stopped and the streak keeps counting. These days give no reward, also not
later on `calendar` tracks.

## Online time

A reward day counts after the player was online for `rewardTimePerDay` minutes (30 by default) on
that day. A track can set its own time with `"online_minutes"`, e.g. `0` for a welcome package that
is ready right after joining.

## Track options

Only `days` (or `months`) is needed, everything else has a default. Switches take `true`/`false`,
`yes`/`no`, `on`/`off` or `1`/`0`, numbers can also be written as text (`"10"`). Any other value is
reported with the file, the option and the value, and the file is not used until it is fixed.

| Option | Default | Effect |
| --- | --- | --- |
| `type` | `monthly` | `monthly`, `weekly`, `streak`, `event` or `once` |
| `title` | file name | name of the tab, can be a translation key |
| `icon` | by type | item on the tab |
| `screen` | by type | `calendar` (monthly), `streak` (streak), `banner` (weekly, once), `advent` (event, hides future rewards) or `classic` (the 5.x screens) |
| `banner` | track id | header image from a resource pack, see [Data Packs and Modpacks](Data-Packs-and-Modpacks#banners) |
| `theme` | track id | screen background from a resource pack, e.g. `christmas`, see [Data Packs and Modpacks](Data-Packs-and-Modpacks#themes) |
| `shuffle_doors` | `true` | mix the doors of the `advent` screen like in a real advent calendar (the same order for everyone), `false` keeps them in day order |
| `order` | `0` | position of the tab, lower first |
| `days` | - | rewards of day 1, 2, 3, ... |
| `months` | - | monthly tracks: rewards per month (`1`-`12` or `january`-`december`). A month can also be `{"rewards": [...], "players": [...]}` |
| `fill` | none | fill empty days, see [Rewards and Rarities](Rewards-and-Rarities#random-rewards) |
| `missed_days` | `keep` (`calendar` for events) | see [Missed days](#missed-days) |
| `online_minutes` | `rewardTimePerDay` | minutes online per day before the reward is granted |
| `cycle_length` | number of days | streak tracks: length of one round |
| `milestones` | - | streak bonus, e.g. `{"30": ["enchanted_golden_apple"]}`, not for `once` tracks |
| `start`, `end` | - | event tracks: `MM-dd` (every year) or `yyyy-MM-dd` (once) |
| `hide_completed` | `true` | once tracks: hide the tab from the day after the last reward was claimed |
| `new_players_only` | `false` | only players who joined the world for the first time with Daily Rewards 6.1 or later, e.g. for a starter kit. Players who were on the world before never get it |
| `preview` | `true` | `false` hides future rewards behind a gift, they are not even sent to the players' game |
| `shuffle` | `false` | shuffle the rewards of a month, week or event (stable per world) |
| `players` | all | only these player names or UUIDs, in game with `/dailyrewards access` |
| `permission_level` | `0` | minimum operator level, e.g. `2` |
| `auto_reward` | `true` | `false`: rewards only with `/dailyrewards reward` |
| `auto_claim` | `false` | put the reward straight into the inventory |
| `notify_join` | `true` | include this track in the "unclaimed rewards" message on join |
| `notify_reward` | `true` | chat message and toast when a reward of this track is ready |
| `enabled` | `true` | switch a track off without deleting it |
| `enforce` | `false` | the file always wins over the world copy, no editing in game |

## Monthly tracks with different rewards per month

`days` is used for every month. With `months` a month gets its own list:

```json
{
  "type": "monthly",
  "days": ["bread*8", "torch*16", "iron_ingot*4"],
  "months": {
    "december": ["cookie*8", "snowball*16", "firework_rocket*16"],
    "october": ["pumpkin_pie*4", "jack_o_lantern"]
  }
}
```

Empty days can be filled automatically, see
[Rewards and Rarities](Rewards-and-Rarities#random-rewards).

## Where the tracks live

The files in `tracks/` are templates. On the first start of a world they are copied into the
world, and the world copy is what players get. The track editor and `/dailyrewards set` change the
world copy, `/dailyrewards export` writes it back to the file.

After you change a file, run `/dailyrewards import <track>` to replace the world copy.
`/dailyrewards reload` tells you when a file differs from the world copy. If you want
the files to always win (e.g. because your configs are in git), use `trackSource=config` in
`daily_rewards.cfg` or `"enforce": true` in a single track.
