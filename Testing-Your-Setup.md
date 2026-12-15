# Testing Your Setup

Operators (level 3) can try tracks without waiting for the next day. Use a test world or make a
backup first (`/dailyrewards backup create`): rewards granted while testing stay in the player
data.

## Commands

```
/dailyrewards debug time                     reward day, time shift and time until the next day
/dailyrewards debug time add 1 days          next reward day (also hours and minutes, negative)
/dailyrewards debug time set 2026-12-24      jump to a date
/dailyrewards debug time reset               back to the real time
/dailyrewards debug online @s 30             skip the online time of today
/dailyrewards debug played @s monthly 180    played days, unlocks the epic and legendary pool
/dailyrewards debug join @s                  join message and screen as on a new login
/dailyrewards debug ready @s login_streak 7  day 7 of a track, ready to claim
/dailyrewards debug toast @s                 toast and chat hint of the next reward, no reward
/dailyrewards reward set @s login_streak 6   progress and streak of a track
/dailyrewards preview monthly december       all rewards of a month
/dailyrewards test streak monthly            show a track in another screen style
```

The time shift applies to all players and ends when the server stops. Turning the time back
(`reset`, `set` or a negative `add`) moves rewards received on a later reward day to the new reward
day, otherwise those tracks would stay locked until that date. The progress and the streak stay.

## Walkthroughs

**A new track:**

1. Save the file in `config/daily_rewards/tracks/` and run `/dailyrewards import <track>`.
2. `/dailyrewards tracks` lists problems, e.g. a typo in an item id.
3. `/dailyrewards debug online @s 30` and `/dailyrewards open <track>`: day 1 is ready.
4. `/dailyrewards debug time add 1 days`, `debug online @s 30` again: day 2 is ready.

**A login streak with a missed day:**

1. Claim day 1, then `/dailyrewards debug time add 2 days`.
2. `/dailyrewards debug online @s 30`: with `missed_days: reset` the streak starts again at day 1.

**The join reminder:**

1. Set `joinReminder=once_per_day`, `/dailyrewards reload` and rejoin: the message appears.
2. `/dailyrewards debug join @s` replays the login: no second message on the same day.
3. `/dailyrewards debug time add 1 days` and `debug join @s`: it appears again.

**The advent calendar:** see [Advent Calendar](Advent-Calendar#testing-before-december).

When you're done: `/dailyrewards debug time reset`.
