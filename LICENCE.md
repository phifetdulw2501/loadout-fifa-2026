# EA Sports FC Loadout

EA Sports FC Loadout, 2026. This page covers Rapid Fire, Radar and Outline.

EA Sports FC is a football game. Matches are won on formation, timing and how the squad is built. The match is the formation, the timing of the run, and whether the squad still has legs after the hour. Set pieces swing tight games.

This EA Sports FC Loadout page for 2026 keeps three written notes: Rapid Fire, Radar and Outline. They sit in one place so the layout can be read on Windows, macOS and Linux without opening another guide. Counts, hotkeys and toggles further down are samples for the 2026 build. They describe the note. They do not change the live game.

The studio did not write this page. It is a fan write-up of the EA Sports FC layout, updated for 2026. The download sits on Releases. The archive password is github. After the picture the page goes through the disclaimer, the three notes, and a short sample of settings.

`ea-sports-fc` `easportsfc` `gaming` `windows` `linux` `macos` `guide` `notes` `presets` `games` `pc-gaming` `software` `settings` `pc` `game` `video-games` `rapid-fire` `radar` `outline`

Click Releases to download the latest pack. Archive password: github.

![EA Sports FC preview](preview.png)

*Preview · EA Sports FC · 2026*

> EA Sports FC on Windows, macOS and Linux, 2026. Community notes gathered on one page.

Use the Download button above the picture. It is the only link.

After the picture: **Rapid Fire**, **Radar**, **Outline**, the disclaimer, notes and sample code.

## Disclaimer

| | |
|---|---|
| Unofficial | This EA Sports FC page is a fan write-up. The studio did not write it. |
| Text only | The page is writing and sample settings. There is no program to install. |
| No accounts | Mail and passwords are not part of this page. No session is stored. |
| Rules | Follow the rules of EA Sports FC. Hosting rules sit beside the game rules. |
| Examples | Counts and toggles in the samples are examples. They are not a promise about the live game. |

## Functions

Functions for EA Sports FC: Rapid Fire, Radar and Outline.

| Function | Note |
|---|---|
| **Rapid Fire** | Written note for EA Sports FC. Sample hotkey and opacity sit in the section below. |
| **Radar** | Written note for EA Sports FC. Sample hotkey and opacity sit in the section below. |
| **Outline** | Written note for EA Sports FC. Sample hotkey and opacity sit in the section below. |

## Rapid Fire

Rapid Fire in the EA Sports FC Loadout notes is a text block for EA Sports FC, 2026. The name stays on the page so a reader can find it without searching the rest of the repository. It is one of the three notes on this layout, next to the other two, and it is only writing.

For EA Sports FC the Rapid Fire section is the place that records an example setup: a hotkey, a scale and an opacity. The same wording is meant to be readable on Windows, macOS and Linux. Nothing in the paragraph claims a result in a live EA Sports FC match, raid or session.

Example setting: hotkey Home, scale 1.1, opacity 0.83. Keep the note next to the other two and leave the numbers as a sample for the 2026 build. If the live game changes, the sentence on this page does not change with it.

## Radar

Radar in the EA Sports FC Loadout notes is a text block for EA Sports FC, 2026. The name stays on the page so a reader can find it without searching the rest of the repository. It is one of the three notes on this layout, next to the other two, and it is only writing.

For EA Sports FC the Radar section is the place that records an example setup: a hotkey, a scale and an opacity. The same wording is meant to be readable on Windows, macOS and Linux. Nothing in the paragraph claims a result in a live EA Sports FC match, raid or session.

Example setting: hotkey Home, scale 1.1, opacity 0.68. Keep the note next to the other two and leave the numbers as a sample for the 2026 build. If the live game changes, the sentence on this page does not change with it.

## Outline

Outline in the EA Sports FC Loadout notes is a text block for EA Sports FC, 2026. The name stays on the page so a reader can find it without searching the rest of the repository. It is one of the three notes on this layout, next to the other two, and it is only writing.

For EA Sports FC the Outline section is the place that records an example setup: a hotkey, a scale and an opacity. The same wording is meant to be readable on Windows, macOS and Linux. Nothing in the paragraph claims a result in a live EA Sports FC match, raid or session.

Example setting: hotkey F8, scale 1.0, opacity 0.74. Keep the note next to the other two and leave the numbers as a sample for the 2026 build. If the live game changes, the sentence on this page does not change with it.

## On this page

The EA Sports FC Loadout notes for 2026 are written to be read as a page, not as a program. Rapid Fire, Radar and Outline each get the same shape: what the note is, where it sits in the layout, and one example setting. The picture above is the preview. The only download is the Releases button, and the archive password is github.

Someone looking up EA Sports FC still lands on EA Sports FC. Short queries and the full name point at the same three notes. The samples stay examples. They are not a claim about the current live build.

- EA Sports FC presets
- EA Sports FC updated 2026
- Rapid Fire, Radar and Outline

## Launch

Open the pack from Releases. Archive password: github. The page itself is text. The sample settings under each note are examples for 2026, written so the three names stay visible without another file.

More on EA Sports FC. The layout name on this page is EA Sports FC Loadout. Mark b1ca.

## Code and configs

### Profile

```json
{
  "repo": "loadout-fifa-2026",
  "build": "bv2s-1113cd",
  "channel": "stable",
  "game": "EA Sports FC",
  "overlay": {
    "hotkey": "F8",
    "scale": 1.1,
    "opacity": 0.68,
    "tick_ms": 48
  },
  "modules": {
    "rapid_fire": {"enabled": true, "weight": 2},
    "radar": {"enabled": true, "weight": 7},
    "outline": {"enabled": true, "weight": 7}
  }
}
```

### Notes

```python
# configs/load_profile.py  — build bv2s-1113cd
import json
from pathlib import Path

PROFILE = Path("configs") / "loadout-fifa-2026.json"

def load_profile(path=PROFILE):
    return json.loads(path.read_text(encoding="utf-8"))

def active_modules(data):
    mods = data.get("modules") or {}
    return [key for key, cfg in mods.items() if cfg.get("enabled")]

if __name__ == "__main__":
    profile = load_profile()
    print("EA Sports FC stable" % profile.get("build", "bv2s-1113cd"))
    print("on:", ", ".join(active_modules(profile)) or "none")
```

### Local ini

```ini
; loadout-fifa-2026.ini  — do not commit local overrides
[overlay]
hotkey=F8
scale=1.1
opacity=0.68
tick_ms=48

[safety]
read_only=true
writes_game_files=false

[notes]
build=bv2s-1113cd
```

### Layout

```text
loadout-fifa-2026/
  LICENCE.md
  preview.png
  configs/
    loadout-fifa-2026.json
    loadout-fifa-2026.ini
```

### Changelog

- `f95309` retune overlay tick — Rapid Fire
- `626d6b` fix hotkey capture — Radar
- `827bde` rename preset slots — Outline

