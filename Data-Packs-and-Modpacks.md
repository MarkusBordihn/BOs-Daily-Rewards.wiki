# Data Packs and Modpacks

## Tracks in data packs

A data pack can ship tracks at:

```
data/<namespace>/daily_rewards/tracks/<id>.json
```

The format is the same as in `config/daily_rewards/tracks/`. A file with the same id in the config
folder overrides the data pack, so server owners can always adjust the rewards of a modpack.

## Keeping the files in charge

By default the track files are copied into the world on the first start, and changes made in game
go to the world copy. For modpacks and servers that manage their configs in git, the files can
always win:

- `trackSource=config` in `daily_rewards.cfg` for all tracks, or
- `"enforce": true` in a single track file.

Enforced tracks are read from the file on every start, and the track editor and
`/dailyrewards set` are disabled for them.

## Your own preset for a modpack

Ship `config/daily_rewards/daily_rewards.cfg` with the settings you want and your track files in
`config/daily_rewards/tracks/`. Tracks that are not in the folder are not installed, the `preset`
option is only used when the folder doesn't exist.

## Banners and themes

Every track can have its own header image (banner) and screen background (theme) from a resource
pack or the server resource pack. Files named after the track id need no setting at all: the
Halloween example from [Advent Calendar](Advent-Calendar#your-own-events), saved as
`halloween.json`, looks like this out of the box:

![Halloween track with the shipped banner and theme](images/halloween_door_calendar.png)

### Banners

| Track setting | Image |
| --- | --- |
| no `banner` | `assets/daily_rewards/textures/gui/banner/<track id>.png` |
| `"banner": "summer"` | `assets/daily_rewards/textures/gui/banner/summer.png` |
| `"banner": "myserver:summer"` | `assets/myserver/textures/gui/banner/summer.png` |

- The `banner` screen always shows a banner. Without an own image it uses
  `assets/daily_rewards/textures/gui/banner/fallback.png`, so replacing that file changes the
  banner of all tracks without an own image.
- The `calendar`, `streak` and `advent` screens show a banner above the panel only if the track
  has its own image and the window is tall enough (it is hidden e.g. with GUI scale 4 on 1080p).
- Any size works, the image is scaled and cropped to the center. The best fit is 8:3, e.g. 512x192.
- The lower fifth is darkened behind the track title, keep important details above it.

### Themes

A theme replaces the background of a screen for single tracks, e.g. a Halloween door calendar
next to the normal one:

| Track setting | Image for the `advent` screen |
| --- | --- |
| no `theme` | `assets/daily_rewards/textures/gui/theme/<track id>/advent.png` |
| `"theme": "halloween"` | `assets/daily_rewards/textures/gui/theme/halloween/advent.png` |
| `"theme": "myserver:halloween"` | `assets/myserver/textures/gui/theme/halloween/advent.png` |

- One file per screen style: `calendar.png`, `streak.png`, `advent.png` and `banner.png`. Copy
  the default file of the style from `assets/daily_rewards/textures/gui/` and paint over it, the
  size and layout must stay the same. Without a file the screen uses the default.
- `banner.png` also holds the day tiles of the `banner` screen. The doors, gems and icons in
  `widgets.png` are shared by all themes.
- Daily Rewards ships the door calendar themes `christmas` (snowy, used by the `advent` and
  `christmas` tracks of the presets), `halloween` and `launch_week`.

### Shipped banners

Used by a track with the same id or with `"banner": "<name>"`. Save one as a starting point for
your own and paint over it:

| | |
| --- | --- |
| ![advent](images/banners/advent.png)<br>`advent` | ![anniversary_week](images/banners/anniversary_week.png)<br>`anniversary_week` |
| ![halloween](images/banners/halloween.png)<br>`halloween` | ![launch_week](images/banners/launch_week.png)<br>`launch_week` |
| ![lunar_new_year](images/banners/lunar_new_year.png)<br>`lunar_new_year` | ![new_year](images/banners/new_year.png)<br>`new_year` |
| ![patch_day](images/banners/patch_day.png)<br>`patch_day` | ![spring_festival](images/banners/spring_festival.png)<br>`spring_festival` |
| ![summer_festival](images/banners/summer_festival.png)<br>`summer_festival` | ![thank_you](images/banners/thank_you.png)<br>`thank_you` |

### Your own resource pack

```
my_rewards_look/
├── pack.mcmeta
└── assets/daily_rewards/textures/gui/
    ├── banner/monthly.png           banner of the track "monthly"
    └── theme/halloween/advent.png   door calendar of the track "halloween"
```

`pack.mcmeta`, with `pack_format` 15 for Minecraft 1.20.1 and 34 for 1.21.1:

```json
{"pack": {"pack_format": 15, "description": "My daily rewards look"}}
```

Put the folder or a zip of it into `resourcepacks/`, or use it as the server resource pack. All
other screen textures in `assets/daily_rewards/textures/gui/` can be replaced the same way.
