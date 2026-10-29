# Setup and Demo

**Candidate instructions, not a published Workshop release announcement.** Build 42.21.0 is the declared minimum. Use a disposable backed-up world. No installation or deployment was performed for this wiki.

## Packages

| Package | Mod ID | Purpose |
| --- | --- | --- |
| Astrolux Motors Auto Dealer | PZ_TSB_AstroluxStructure | Main dealership |
| Astrolux Test Lot (Single Player Preview) | PZ_TSB_AstroluxTestMap | Optional demo/test lot |

The main mod needs no TSB Core or banking framework. Optional vehicle mods supply their own vehicles. The test map is needed for the demo route, not every dealership.

For a future manual test installation, close the game, back up the existing mod/save, and copy the appropriate folders from the reviewed candidate's **mods/** directory into the game profile's **Zomboid/mods/** directory. Enable the corresponding IDs. Avoid duplicate local and Workshop copies. Use identical runtime versions on multiplayer server and clients; restart after changing Lua files before compatibility testing. This package does not migrate the retired dealership's orders or balances.

## Automatic single-player demo

With both matching candidate mods enabled and Lua reloaded, the intended route is **New Game → Challenges → Astrolux Motors Auto Dealer Demo**. The challenge is coded to construct the showroom once after the area loads. Quit normally and use **Load** to resume. It does not automatically rebuild a deleted tower.

**Acceptance is pending:** fresh normal-mode challenge creation and save/reload have not been established by this review. DemoReady.lua still requires the old world name AstroluxTestWorld_80x80_20261028. Consequently, its delivery-default/starter-cash readiness path does not run for the new challenge. Do not promise automatic delivery setup or starter cash. This does not itself prove manual kiosk configuration or purchases fail.

## Optional preserved save

[Download the save-only archive from the reviewed commit](https://github.com/TomasServo/AstroluxMotors_AutoDealer/raw/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/bundled-saves/Astrolux%20Motors%20Auto%20Dealer.zip).

1. Exit the game and extract the ZIP into a temporary folder.
2. Copy **Saves/Sandbox/Astrolux Motors Auto Dealer** into your own **Zomboid/Saves/Sandbox/** directory.
3. Keep existing worlds intact; back up or rename an existing destination rather than merging saves.
4. Ensure the final directory contains the save files directly, with no extra nested Saves folder.
5. Enable both matching mods and choose **Load → Astrolux Motors Auto Dealer** (or your imported folder name).

A custom cachedir uses a different profile directory. The ZIP is not a mod installer. The repository records 532 preserved save files matching the frozen checkpoint; loading this save with the final runtime remains an acceptance gate. The demo is single-player and does not automatically create or import a multiplayer world.

Sources: [demo guide](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/docs/wiki/Install-the-Demo.md), [save notes](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/bundled-saves/README.md), [DemoReady](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/mods/PZ_TSB_AstroluxTestMap/42/media/lua/server/TSBAstroluxTestMap/DemoReady.lua), [final scrub](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/docs/FINAL-SCRUB.md).

---
Reviewed 2026-10-29 against candidate commit [`66cf9c5`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch.
