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

## Banners and textures

Every track can show its own header image from a resource pack (or the server resource pack):

| Track setting | Image |
| --- | --- |
| no `banner` | `assets/daily_rewards/textures/gui/banner/<track id>.png` |
| `"banner": "summer"` | `assets/daily_rewards/textures/gui/banner/summer.png` |
| `"banner": "myserver:summer"` | `assets/myserver/textures/gui/banner/summer.png` |

- The `banner` screen always shows a banner. Without an own image it uses
  `assets/daily_rewards/textures/gui/banner/fallback.png`, so replacing that file changes the
  banner of all tracks without an own image.
- The `calendar` and `streak` screens show a banner above the panel only if the track has its own
  image and the window is tall enough (it is hidden e.g. with GUI scale 4 on 1080p).
- Any size works, the image is scaled and cropped to the center. The best fit is 8:3, e.g. 512x192.
- The lower fifth is darkened behind the track title, keep important details above it.

All screen textures are in `assets/daily_rewards/textures/gui/` and can be replaced with a
resource pack.
