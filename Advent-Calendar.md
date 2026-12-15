# Advent Calendar

The `modern` and `server` presets include two December tracks. They are only visible during their
dates and need no setup.

![Advent calendar on December 6](images/advent_screen.png)

## The included tracks

**Advent Calendar** (`advent.json`), December 1 to 24, one door per day:

- Day 6, St. Nicholas: red "St. Nicholas Boots" with Feather Falling II, 12 cookies and 4 gold ingots.
- Day 24, Christmas Eve: an Elytra named "Christmas Wings".
- The other days: small winter items such as cookies, snowballs, lanterns, candles, a cake, a
  music disc, diamonds and golden apples.

**Christmas** (`christmas.json`), December 25 and 26:

- Day 1: 3 "Christmas Diamonds", a cake and 16 firework rockets.
- Day 2: a "Boxing Day Book" with Mending and 16 cookies.

Doors with a `rare` or better reward show a small star, so players know that something special
waits behind them. The reward itself stays hidden until the day. The doors are mixed,
`"shuffle_doors": false` in a track keeps them in day order.

## How the days work

Event tracks use `"missed_days": "calendar"`: every door belongs to its date. A player who first
joins on December 10 gets the door of December 10, the doors before it are shown as missed, like
in a real advent calendar. Missed doors show "Hidden reward", their content stays secret.

A player needs to be online for 5 minutes on a day (`online_minutes` in the track) to open its
door. After December 24 the advent calendar disappears and the Christmas track takes over.

## Changing the rewards

- In game: `/dailyrewards editor advent`, pick a day and click an item in your inventory.
- In the file: edit `config/daily_rewards/tracks/advent.json`, then `/dailyrewards import advent`.

A day with several rewards is a list:

```json
["leather_boots", "cookie*12", "gold_ingot*4"]
```

Give a highlight a rarity so it gets the star:

```json
{"item": "elytra", "rarity": "epic", "name": "Christmas Wings"}
```

If you don't want the December tracks: `/dailyrewards disable advent` and
`/dailyrewards disable christmas`.

## Your own events

Any date range works. `start` and `end` take `MM-dd` for an event every year or `yyyy-MM-dd` for
an event that runs only once. The number of `days` should match the length of the event. Without
`screen`, an event uses the advent screen and keeps future rewards secret.

A Halloween week every year:

```json
{
  "title": "Halloween",
  "icon": "minecraft:jack_o_lantern",
  "type": "event",
  "screen": "advent",
  "start": "10-25",
  "end": "10-31",
  "online_minutes": 10,
  "shuffle_doors": false,
  "days": [
    "pumpkin_pie*4",
    "carved_pumpkin*2",
    "candle*6",
    "cookie*8",
    "bone*16",
    "jack_o_lantern*4",
    {"item": "skeleton_skull", "rarity": "rare", "name": "Spooky Skull"}
  ]
}
```

A one-time launch event for a new server:

```json
{
  "title": "Launch Week",
  "type": "event",
  "start": "2027-03-01",
  "end": "2027-03-03",
  "days": ["bread*16", "iron_ingot*8", {"item": "diamond", "count": 3, "rarity": "rare"}]
}
```

Saved as `halloween.json` and `launch_week.json`, both tracks use the shipped banner and door
theme of the same name, see [Banners and themes](Data-Packs-and-Modpacks#banners-and-themes).

![Launch Week with the shipped banner and theme](images/launch_week_door_calendar.png)

## Testing before December

You don't have to wait for December. On a test world:

```
/dailyrewards debug time set 2026-12-06      jump to St. Nicholas
/dailyrewards debug online @s 30             skip the online time
/dailyrewards open advent
/dailyrewards debug time set 2026-12-25      check the Christmas track
/dailyrewards debug time reset               back to today
```

The time shift is for all players and ends when the server stops. Rewards granted on shifted days
stay in the player data, so don't do this on your live world. More in
[Testing Your Setup](Testing-Your-Setup).
