# Karosa Radio

Karosa Radio is a personal, hand-picked radio mod for Hearts of Iron IV. It adds dedicated music stations that play a curated selection of songs drawn from ACGN works, music games, revolutionary songs and art, and distinctive independent creators. From Ave Mujica's theatrical rock to Kaf's ethereal vocals, every track is chosen for atmosphere rather than era, giving your campaigns an unusual soundtrack.

## Features

- **Two stations, 87 tracks**: 35 for Ave Mujica and 52 for Kaf.
- **Curated, not random**: each station has a distinct identity, its own cover art, and its own faceplate.
- **Covers included**: cover versions are marked `(COVER)`, matching the localisation files.
- **Localized titles**: track names use the standard Hearts of Iron IV localisation system, with files for English, Japanese, Simplified Chinese, and seven other languages.
- **No gameplay changes**: the mod only adds music stations and their interface entries.

## Stations

| Station | Internal ID | Music | Tracks |
| --- | --- | --- | --- |
| Ave Mujica | `kr_am` | The theatrical rock band from the *BanG Dream!* anime and rhythm games, plus related acts and covers. | 35 |
| Kaf | `kr_kaf` | Kaf's solo catalogue, collaborations, and selected covers. | 52 |

## Installation

1. Copy this folder into `Documents/Paradox Interactive/Hearts of Iron IV/mod/karosa_radio`.
2. If you use a local `.mod` file, point its `path` at `mod/karosa_radio`; the repository already contains a `descriptor.mod`.
3. Enable **Karosa Radio** in the launcher's playset and start the game.

## Compatibility

- Hearts of Iron IV 1.20.1 (`supported_version="1.20.1.0"`).
- Adds only music and interface files, so it can be enabled or disabled without affecting saves.

## Track Lists

The full track list is maintained in `music/am.txt` and `music/kaf.txt`, with display names in `localisation/`. Station titles use the `kr_am_TITLE` and `kr_kaf_TITLE` keys.

## Credits

All songs, cover versions, characters, and artwork belong to their original artists and rights holders. Karosa Radio is a non-commercial fan project for personal use and claims no ownership over any included music. If you enjoy a track, please support its official release.
