# Updating from 5.x

Daily Rewards 6.0 converts the 5.x configuration and the progress of your players on the first
start. Make a backup of the `config` folder and the world before you update anyway.

## What is converted

- `config/daily_rewards/common.json` becomes `tracks/default.json` (daily rewards) and
  `tracks/special.json` (special rewards). The old file is kept.
- Progress and unclaimed rewards of the current month are imported from
  `daily_rewards_user.dat` and `daily_rewards_user_special.dat`.
- `rewardScreenType` becomes `classicView` in `daily_rewards.cfg`.
- Switches in `common.json` may be `true`/`false`, `yes`/`no`, `on`/`off` or `1`/`0`. Other values
  are reported in the log and the default is used.

The reward order of the current month is generated again and can differ from 5.x. Rewards that
were already earned are not affected.

## What changed for players

- Rewards are claimed with a click or "Claim all" instead of taking them out of slots.
- Leftover 5.x marker items in inventories or chests turn into air.
- The command is `/dailyrewards` instead of `/DailyRewards`.
- Unclaimed rewards stay after the month ends. `keepUnclaimedRewards=false` restores the 5.x
  behavior.

## Keeping the 5.x look

Converted servers use the `classic` screen with the original 5.x textures, with the three views
compact, overview and special overview. To try the new screens, set the `screen` of a track to
`calendar`, `streak` or `banner`, or install the `modern` preset next to it with
`/dailyrewards preset modern`.
