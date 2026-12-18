# cs2-config

My Counter-Strike 2 configuration: autoexec, crosshair presets, a solo practice config and video settings.

_The crosshair files use the pixel-based system and new setting names from the September 2026 crosshair update._

## Files

| File | Purpose |
|---|---|
| `autoexec.cfg` | Main config, run at startup. Covers misc settings, binds, crosshair, HUD, radar, mouse, viewmodel, network, FPS, sound and other tweaks. |
| `static_green.cfg` | Static green crosshair with a black outline. Also the default crosshair set in `autoexec.cfg`. |
| `dot_follow_recoil.cfg` | Dot-only crosshair that follows recoil. |
| `practice.cfg` | Solo practice server setup: cheats, infinite ammo and money, no freeze time, respawns, grenade trajectory preview. |
| `cs2_video.txt` | Saved video settings (2560x1440, windowed borderless). |

## Install

1. Copy `autoexec.cfg`, `static_green.cfg`, `dot_follow_recoil.cfg` and `practice.cfg` into your CS2 `cfg` folder:

   ```
   <Steam>\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg
   ```

2. Add `+exec autoexec` to the CS2 launch options, or run `exec autoexec` in the console.

`cs2_video.txt` is not loaded by `exec`. It goes in your user config folder, `<Steam>\userdata\<your id>\730\local\cfg`. Close CS2 before replacing it.

## Crosshair presets

`autoexec.cfg` applies the static green crosshair at startup, and two binds switch presets in game:

| Key | Preset |
|---|---|
| `F1` | `static_green.cfg` |
| `F2` | `dot_follow_recoil.cfg` |

If the crosshair looks too big or thick on another monitor, adjust `cl_crosshair_screen_height`, `cl_crosshair_length`, `cl_crosshair_gap` and `cl_crosshair_thickness`. All sizes are in pixels.

## Practice

Start a map from the console, then run the config:

```
map de_mirage
exec practice
```

`sv_cheats 1` is set, so only use it on a local or solo server. `n` is bound to `noclip` in `autoexec.cfg`.

## Notes

- `autoexec.cfg` ends with `host_writeconfig`, so the game saves its current settings when the file runs.
- `.gitignore` excludes `*.lnk`, so a Windows shortcut to the real config folder can sit in the repo without being committed.
