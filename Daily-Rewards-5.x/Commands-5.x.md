# Commands (5.x)

> This page is about Daily Rewards 5.x (Minecraft 1.16.5 to 1.20.6). For Daily Rewards 6.0 see
> the [Home](Home) page.

Commands are used to perform specific actions in the game. They can be used by players, admin,
commands blocks or other mods on the server.

The mod is providing different commands to manage the daily rewards and to get information about the
current state.

## Player Commands

For normal players the mod is basically only providing the command `/DailyRewards claim` to get
information about the current state of the daily rewards and to claim their rewards.

## Server Commands

For server admins the mod is providing the following commands:

### Preview Command

The preview command is used to preview the configured rewards for each month based on the
configuration.

- `/DailyRewards preview <Month>`: Preview the rewards for the given month based on the current
  configuration. Please keep in mind that the preview could be different from the actually result if
  you haven't define a reward for each single day or if you are using the shuffle option.

### Config Command

The config command is used to manage the configuration of the daily rewards.
It's allow you to reload, reset or clear the configuration and related reward data.
Because it's destructive it's only available for server admins.
We still recommend to make a backup of your world before using this command!

- `/DailyRewards config reload`: Reloads the configuration from the configuration file and resets
  the cache. It will not remove any reward data or regenerate the rewards for the current month.

- `/DailyRewards config reset`: Resets the configuration and will remove the reward data for the
  current month. It will regenerate the rewards for the current month based on the new
  configuration. This is useful if you want to change the configuration and want to regenerate the
  rewards for the current month without using and NTB editor.

- `/DailyRewards config clear`: Clears the configuration and will remove all reward data. It will
  also regenerate the rewards for the current month based on the new configuration. This is useful
  to start from scratch and recognize all players as new players.

### Reward Command

The reward command is used to manage the reward data for a specific player like adding or removing a
rewarded day.
It is also possible to clear the reward data for a specific player or to list the reward data for a
specific player.
It's ideal for testing and debugging your reward configuration and the desired behavior.

- `/DailyRewards reward clear <Player>`: Clears the reward data for the given player. This is useful
  if you want to reset the reward data for a specific player for testing.

- `/DailyRewards reward list <Player>`: List the reward data for the given player. This is useful if
  you want to check the reward data for a specific player.

- `/DailyRewards reward add <Player>`: Adds a rewarded day for the given player. This is useful if
  you want to test your reward configuration for the current month.

- `/DailyRewards reward remove <Player>`: Removes a rewarded day for the given player. This is
  useful if you want to test your reward configuration for the current month.

### Special Reward Command

The special reward command is used to manage the special reward data for a specific player like
adding or removing a special rewarded day.
It is also possible to clear the special reward data for a specific player or to list the special
reward data for a specific player.
It's ideal for testing and debugging your special reward configuration and the desired behavior.

- `/DailyRewards special_reward clear <Player>`: Clears the special reward data for the given
  player. This is useful if you want to reset the reward data for a specific player for testing.

- `/DailyRewards special_reward list <Player>`: List the special reward data for the given player.
  This is useful if you want to check the reward data for a specific player.

- `/DailyRewards special_reward add <Player>`: Adds a special rewarded day for the given player.
  This is useful if you want to test your reward configuration for the current month.

- `/DailyRewards special_reward remove <Player>`: Removes a special rewarded day for the given
  player. This is useful if you want to test your reward configuration for the current month.

## Command Blocks and Mod Commands

The mod is providing the following commands for command blocks and other mods:

- `/DailyRewards reward today <Player>`: Reward the given player for the current day, if the player
  was not rewarded before. This is useful if you want to reward players for specific actions or
  events manually instead of using the automatic reward system.

- `/DailyRewards special_reward today <Player>`: Reward the given player the special reward for the
  current day, if the player was not rewarded before. This is useful if you want to reward players
  with the special reward for specific actions or events manually instead of using the automatic
  reward system.

- `/DailyRewards claim`: If executed as player by a command block or mod, the command will show the
  reward screen to the player. This is useful if you want to show the reward screen to the player
  after a specific action or event.

See Easy NPC
Integration: <https://github.com/MarkusBordihn/BOs-Easy-NPC/wiki/ModIntegration#daily-rewards>
