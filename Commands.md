# Commands

All commands start with `/dailyrewards`. The number is the operator level that is needed, "all"
means every player.

## Players

| Command | Level | Effect |
| --- | --- | --- |
| `/dailyrewards` | all | open the reward screen (players without the mod claim in the chat) |
| `/dailyrewards open <track>` | all | open one track |
| `/dailyrewards claim all` | all | claim everything that is ready |

With `allowPlayerCommand=false` these need level 2, see
[Configuration](Configuration#rewards-only-at-an-npc).

## Tracks

| Command | Level | Effect |
| --- | --- | --- |
| `/dailyrewards tracks` | 2 | list all tracks and their problems |
| `/dailyrewards preview [track] [month]` | 2 | show all rewards of a month or event |
| `/dailyrewards editor [track]` | 3 | open the track editor (needs the mod on the client) |
| `/dailyrewards set <track> <day> hand [month]` | 3 | set a day to the item in your hand |
| `/dailyrewards set <track> <day> clear [month]` | 3 | remove the rewards of a day |
| `/dailyrewards import [track]` | 3 | replace the world copy with the file. A file with errors is not imported, the command names the problem |
| `/dailyrewards export [track]` | 3 | write the world copy to `tracks/<id>.json` |
| `/dailyrewards enable <track>`, `disable <track>` | 3 | switch a track on or off |
| `/dailyrewards remove <track>` | 3 | delete a world track whose file is gone |
| `/dailyrewards preset <classic\|modern\|server> [overwrite]` | 3 | install a preset |
| `/dailyrewards access <track> add\|remove <player>` | 3 | only listed players get the track |
| `/dailyrewards access <track> list\|all` | 3 | show the list or open the track for all players |
| `/dailyrewards reload`, `config reload` | 3 | reload `daily_rewards.cfg` and the tracks |

## Players' rewards

| Command | Level | Effect |
| --- | --- | --- |
| `/dailyrewards show <players> [track]` | 2 | open the reward screen for other players (NPCs, command blocks, console) |
| `/dailyrewards reward today <player> [track]` | 2 | give today's reward now, without waiting for the online time |
| `/dailyrewards reward add <player> [track]` | 2 | give the next reward, even if the player already got one today |
| `/dailyrewards reward list\|remove\|clear <player> [track]` | 2 | show, remove the last or delete all rewards of a player |
| `/dailyrewards reward set <player> <track> <days>` | 2 | set progress and streak |
| `/dailyrewards config reset` | 3 | reset the current month, week or event of all players |
| `/dailyrewards config clear` | 3 | delete the reward data of all players |
| `/dailyrewards backup list\|create` | 3 | list backups or create one now |

`preset ... overwrite`, `import`, `remove`, `config reset` and `config clear` create a backup in
`config/daily_rewards/backups/` first.

## Testing

| Command | Level | Effect |
| --- | --- | --- |
| `/dailyrewards test <style> [track]` | 2 | open a screen style: `classic`, `calendar`, `streak`, `advent`, `banner` |
| `/dailyrewards debug time [add\|set\|reset]` | 3 | shift the reward day |
| `/dailyrewards debug online <player> <minutes>` | 3 | set today's online time |
| `/dailyrewards debug played <player> <track> <days>` | 3 | set the played days that unlock rarities |
| `/dailyrewards debug join <player>` | 3 | show the join message and screen again |
| `/dailyrewards debug ready <player> <track> <day>` | 3 | put the player on this day, ready to claim. Not for tracks whose day follows the date (`missed_days: calendar`), use `debug time set` there |
| `/dailyrewards debug toast <player> [track]` | 3 | show the toast and chat hint of the next reward, nothing is granted |

See [Testing Your Setup](Testing-Your-Setup).

## Daily Rewards 5.x commands

The old `/DailyRewards` command was renamed to `/dailyrewards`. `special_reward` and
`preview <Month>` still work.
