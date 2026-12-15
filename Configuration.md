# Configuration

`config/daily_rewards/daily_rewards.cfg` holds the general settings. The rewards themselves are in
the track files, see [Reward Tracks](Reward-Tracks). Apply changes with `/dailyrewards reload`.

The mod never rewrites values you set. A missing or invalid value uses the default, also after
`/dailyrewards reload`. Invalid values are reported in the chat and the log, e.g. `resetHour=six`,
`resetHour=25`, `rewardTimePerDay=-5`, an unknown `preset` or `forceScreen`, or an empty `true`/`false`
option.

## daily_rewards.cfg

### Basics

| Option | Default | Effect |
| --- | --- | --- |
| `rewardTimePerDay` | `30` | minutes online per day for the daily reward, `0` = right on join. Tracks can override it with `online_minutes` |
| `timeZone` | `server` | time zone of the reward day, e.g. `Europe/Berlin` or `America/New_York` |
| `resetHour` | `0` | hour (0-23) in `timeZone` when a new reward day starts, also on days with a daylight saving change |
| `preset` | `modern` | preset installed when the `tracks` folder does not exist yet: `classic`, `modern` or `server` |

### Screens and messages

| Option | Default | Effect |
| --- | --- | --- |
| `forceScreen` | empty | one screen style for all tracks: `classic`, `calendar`, `streak`, `advent` or `banner`. `advent` hides future rewards of all tracks |
| `allowPlayerScreenSwitch` | `false` | players can choose their own screen style |
| `classicView` | `compact` | first view of the classic screen: `compact`, `overview` or `special_overview` |
| `allowPlayerCommand` | `true` | players can use `/dailyrewards` themselves |
| `showUnclaimedRewardsOnPlayerJoin` | `true` | chat message on join with unclaimed rewards and the minutes left for today |
| `showRewardMenuOnPlayerJoin` | `false` | open the reward screen on join when rewards are waiting |
| `joinReminder` | `once_per_day` | how often the two join reminders above appear: `every_login`, `once_per_day` or `once_per_week` |
| `showReceivedRewardMessage` | `true` | chat message when a new reward is ready |
| `showRewardClaimCommandMessage` | `true` | add the clickable `/dailyrewards` to the chat messages |
| `showRewardToast` | `true` | toast in the corner when a new reward is ready (mod on the client) |

### Advanced

| Option | Default | Effect |
| --- | --- | --- |
| `trackSource` | `world` | `world`: track files are copied into the world once and can be edited in game. `config`: the files always win, in game editing is off |
| `keepUnclaimedRewards` | `true` | unclaimed rewards stay after the month, week or event ended. `false` = like 5.x: they are removed on the next join. Rewards of streak and once tracks and milestones never expire |
| `fullInventory` | `keep` | items that don't fit into the inventory: `keep` (stay claimable) or `drop` |

## Typical setups

### Quiet server

Players get one reminder per week and no screen pops up:

```properties
showRewardMenuOnPlayerJoin=false
joinReminder=once_per_week
```

### Screen on join

The reward screen opens on the first join of the day when something is waiting:

```properties
showRewardMenuOnPlayerJoin=true
joinReminder=once_per_day
```

### Players in another time zone

The reward day starts at 6:00 in New York:

```properties
timeZone=America/New_York
resetHour=6
```

### Rewards only at an NPC

Players earn rewards by playing, but can only claim them at a villager, an NPC or a command block:

```properties
allowPlayerCommand=false
showRewardMenuOnPlayerJoin=false
```

The NPC or command block runs `/dailyrewards show @p` (all tracks) or
`/dailyrewards show @p <track>` with permission level 2. The join message is still sent, without
the claim command. Set `showUnclaimedRewardsOnPlayerJoin=false` to hide it as well.

## client.cfg

Each player's own settings, read when the game starts:

| Option | Default | Effect |
| --- | --- | --- |
| `inventoryButton` | `true` | show the gift button in the inventory |
| `inventoryButtonOffsetX` | `0` | move the button to the right (negative: left) |
| `inventoryButtonOffsetY` | `0` | move the button down (negative: up) |
| `style.<track>` | - | screen style the player picked for a track, e.g. `style.monthly=streak`. Written by the style button, ignored when the server forces a style |

The key "Open Daily Rewards" is in the controls menu and is not bound by default.
