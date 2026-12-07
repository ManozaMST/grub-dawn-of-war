# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1] - 2026-12-07

### Added

- 11 new resolution variants for laptops and smaller screens:
  - 16:9: 1366x768, 1600x900
  - 16:10: 1280x800 (Steam Deck), 1440x900, 1680x1050, 2240x1400, 3072x1920, 3200x2000
  - 3:2 (new aspect ratio): 2256x1504 and 2880x1920 (Framework Laptop 13), 2736x1824 (Surface)
- Minimum font sizes, so the menu stays readable on small screens.

## [1.0] - 2026-12-07

### Added

- Dawn of War main menu theme: title panel, parchment menu entries with Imperial stamps, white (default) or red highlight.
- Countdown in the style of the game's loading screen bar.
- Themed GRUB console and entry editor in a riveted metal frame with cables.
- Optional full-screen loading screen with boot messages (`loading-screen.cfg` in every variant).
- Seven resolution variants: 1920x1080, 2560x1440, 3840x2160 (16:9) and 1920x1200, 2560x1600, 2880x1800, 3840x2400 (16:10).
- `install.sh` with display detection, automatic and manual modes, `--uninstall`, `--resolution`, `--list`, `--timeout` and `--print-snippet`.
