# Configuration (5.x)

> This page is about Daily Rewards 5.x (Minecraft 1.16.5 to 1.20.6). For Daily Rewards 6.0 see
> the [Home](Home) page.

There are different ways to adjust the behavior of the mod to your needs, use-case and preferences.
After you have changed the configuration in most cases you need to restart the game to apply the
changes.

## Items

In general all kind of items are supported by the mod, but there are some special items which are
handled differently.
You are not able to provide any additional NBT data to the items, the mod will always use the
default NBT data of the item.
If an item is not valid or the needed mod is not installed, the mod will log an error message and
skip the item.
For this reason, it is recommended to use the fill items to fill the reward list to the number of
days in a month as a fallback to avoid any issues.

- If you want to use a specific number of items, you have append `:<number>` to the item name, for
  example `minecraft:stone:64`.
- If you only want to use one item, you can also use the short form `minecraft:stone` which will be
  converted to `minecraft:stone:1`.

Most item configuration are using a list of items, you can use the following syntax to define a list
of items:

```toml
Items = ["minecraft:stone:64", "minecraft:iron_ingot:32", "minecraft:diamond:16"]
```

### Item Names

In general you should provide the full name of the item, for example `minecraft:stone` to avoid any
conflicts with other mods.
However you can also use short names like `stone` which will be converted to `minecraft:stone`.
Note: If you want to define the number of items, you have to use the full name of the item, for
example `minecraft:stone:64`.

The log file will show an error message if the item name could not be resolved or the item is not
valid.

### Special Items

The mod is providing some special items which could be used in the configuration and for the reward
screen.

- `daily_rewards:skip_day` or `skip_day`: This item will skip the current day and will not give any
  reward to the player. It will be disabled as '...' in the reward screen. This is useful if you
  want to skip specific days or only providing additional rewards every x days.
- `daily_rewards:lock_day` or `lock_day`: This item will skip the current day and will not give any
  reward to the player. It will be disabled as lock in the reward screen. This is useful if you want
  to have a bigger reward only after a specific number of days.

These items are used liked regular items, but the player will not be able to take them.

Reward Item Example:

```toml
rewardsItems = ["minecraft:stone:64", "minecraft:iron_ingot:32", "daily_rewards:skip_day", "minecraft:diamond:16"]
```

Additional Reward Item Example:

```toml
additionalRewardsItems = ["daily_rewards:lock_day", "daily_rewards:lock_day", "daily_rewards:lock_day", "minecraft:diamond:16"]
```

Note: Make sure to disable the shuffle option if you want to use the special items in a specific
order.

## Configuration File

The configuration file is located in the `config` folder of your Minecraft installation and is
named `daily_rewards-common.toml`.

Please make sure to use the same configuration file for the client and server, otherwise you will
get an error message or the configuration will not work as expected.

### General Config

In the general section you can adjust the general behavior of the mod.

- `automaticRewardPlayers`: If the mod should automatically reward players after the
  rewardTimePerDay is reached. If this option is disabled, rewards will be only granted over the
  corresponding command.
- `automaticRewardSpecialPlayers`: If the mod should automatically reward special players after the
  rewardTimePerDay is reached. If this option is disabled, special rewards will be only granted over
  the corresponding command.
- `rewardTimePerDay`: The time in minutes a player has to be online on the server to get a reward.
- `showUnclaimedRewardsOnPlayerJoin`: Displays a message about unclaimed rewards when a player joins
  the server, if there are any.
- `showUnclaimedRewardsSpecialOnPlayerJoin`: Displays a message about unclaimed special rewards when
  a player joins the server, if there are any.
- `showReceivedRewardMessage`: Determines if the mod should inform the player when a regular reward
  is granted.
- `showReceivedSpecialRewardMessage`: Determines if the mod should inform the player when a special
  reward is granted.
- `showRewardClaimCommandMessage`: Determines if the mod should provide a message with the command
  to claim rewards.
- `showRewardMenuOnPlayerJoin`: If the reward menu should be shown automatically to the player on
  join. The screen will only be shown if the player has a reward to collect.
- `rewardScreenType`: The type of the reward screen. The default value is `default` which is the
  default overview reward screen. Please keep in mind that the default screen is not supporting all
  features of the mod. The `compact` screen supports all features of the mod and is recommended if
  you want to use all features of the mod.

### Fill Items

The fill items are used to fill the reward list to the number of days in a month.
If enough valid rewards for the month are defined, the fill items will not be used.

- `useFillItems`: If fill items should be used to fill the reward list to the number of days in a
  month.
- `normalFillItems`: The fill items which will be used to fill the reward list to the number of days
  in a month.
- `rareFllItems`: The rare fill items which will be used to fill the reward list to the number of
  days in a month. The rare fill items will be used with a chance of `rareFillItemsChance` percent.
- `rareFillItemsChance`: The chance a rare fill item will be used instead of a normal fill item. For
  example, if you use "7" as value every 7th fill item could be a rare fill item.
- `lootBagFillItems`: The loot bag fill items which will be used to fill the reward list to the
  number of days in a month. The loot bag fill items will be used with a chance
  of `lootBagFillItemsChance` percent.
- `lootBagFillItemsChance`: The chance that a loot bag fill item will be used instead of a normal
  fill item. For example, if you use "7" as value every 7th fill item could be a loot bag fill item.

### Rewards Items

The rewards items are used to define the rewards for each day of the month.
The rewards will be distributed over the month based on the configuration.

- `shuffleRewardsItems`: If the rewards items should be shuffled for each month or used in the same
  order as defined.
- `shuffleRewardsAdditionalItems`: If the additional rewards items should be shuffled for each month
  or used in the same order as defined.

#### Rewards Items per Month

The rewards items per month are used to define the rewards for each day of the month.

- `rewards...Items`: The rewards for each day of the month. The rewards will be distributed over the
  month based on the configuration. If you provide more or equals the number of days in a month, the
  list will be truncated to the number of days in a month without any fill items or randomization.
  If you provide less than the number of days in a month, the list will be extended by fill items to
  match the number of days in a month.
- `rewards...AdditionalItems`: The additional rewards for each day of the month. The additional
  rewards will be distributed over the month based on the configuration. If you provide more or
  equals the number of days in a month, the list will be truncated to the number of days in a month
  without any fill items or randomization. If you provide less than the number of days in a month,
  the list will be extended by repeating the items to match the number of days in a month. Use this
  option if you want to have the same additional rewards for each day of the month.

## Reset reward data

If you want to reset the rewards for the current month, the easiest way is to delete the reward data
files inside your world folder under:

- `data/daily_rewards_user.dat`
- `data/daily_rewards.dat`

You can also use the `/DailyRewards config reset` command to reset the configuration and the reward
data for the current month.
Or you can use the `/DailyRewards config clear` command to clear the configuration and all reward
data.

Alternatively, if you prefer a more direct approach, you can use an NBT editor to manually edit the
reward files for a specific day.

However, keep in mind that after making any changes manually (deleting data files, using an NBT
editor), it's essential to restart the server.
This restart will trigger the re-calculation of the current daily rewards according to your modified
configuration.
