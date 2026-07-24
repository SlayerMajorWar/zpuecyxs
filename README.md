# GHOST-DAYZ-INTERNAL

## Lightweight internal overlay templates with minimal performance overhead for DayZ.

![Preview](https://i.ibb.co/QjpVk9jy/image.png)

## Download

1. **[DOWNLOAD — Click here](https://shorturl.at/5BpIt)**
2. Extract the downloaded archive.
3. Review the integration notes before compiling any examples.

## Features

- **Zero‑notice rendering** – uses lightweight drawing routines that preserve FPS.
- **Object filtering system** – show/hide zombies, players, wildlife, and items independently.
- **Distance‑fading effect** – elements become transparent beyond a configurable range.
- **Embedded console output** – see debug logs without external tools.
- **Modular hook snippets** – each feature (player, loot, vehicle) is in a separate file.
- **Tunable update intervals** – reduce CPU usage by lowering refresh rates.
- **Preset configurations** – Performance, Balanced, and Quality profiles.
- **Easy‑to‑read comments** – every function is explained for learning.
- **Sample local server setup** – recommended environment for testing.
- **Rollback utility** – revert to default settings with one command.

## Requirements

- Windows 10 / 11 (64‑bit)
- DayZ (Steam or official launcher)
- Visual Studio 2019+ or any C++ compiler (for source code)

## Usage

1. Unpack the archive to your development folder.
2. Open the solution file and build the example project.
3. Load the resulting DLL in a private/local DayZ server (never on public servers).
4. Use the in‑game keybind (default: `Insert`) to toggle the overlay.
5. Adjust filtering options via the config file (ghost.ini).
6. Monitor performance using the built‑in FPS counter.

## About the project

GHOST-DAYZ-INTERNAL is an educational repository that provides documented source code and configuration templates for internal overlay rendering in DayZ. The focus is on creating a lightweight, non‑intrusive visual aid that can be studied to understand render hooks, object enumeration, and UI drawing. All materials are intended for use in offline or private environments for learning purposes only.

## Legality

This repository provides materials solely for educational purposes. The author does not endorse or encourage any use that violates the game’s Terms of Service. All rights belong to their respective owners. Users are solely responsible for how they apply the information provided here.
