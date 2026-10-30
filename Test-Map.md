# Test Map

The optional **Astrolux Test Lot (Single Player Preview)** uses mod ID `PZ_TSB_AstroluxTestMap` and the matching main dealership mod. It provides an 80 × 80 single-player demo lot.

## Start a disposable demo

Enable both matching candidate mods, complete the Lua reload, then open **New Game → Choose Mods**, confirm both mods, accept and allow reload. Choose **Challenges → Next → Astrolux Motors Auto Dealer Demo**. Wait for the starting area to load and the one-time showroom construction. Quit normally and use **Load** to continue the same world.

Challenge-world startup is user-confirmed. Full gameplay and save/reload acceptance remain pending. The readiness helper still checks an older world name: do not assume the new challenge provides starter cash or configured delivery zones. Configure the kiosks manually where needed.

## Things to try and record

- Walk through all entrances and inspect automatic doors, glass, cutaway and furnishings.
- Check power, then configure a clear delivery rectangle and inspect each heading.
- Buy a supported vehicle with cash; inspect final price, configuration, empty cargo and matching key.
- Block delivery space and confirm refusal; clear it and obtain a fresh quote.
- Appraise supported trade-ins with valid/missing keys, damage and cargo; inspect refusal reasons and payout.
- Test personal/world audio, save normally, reload and inspect persistence.

Record game version, candidate commit, steps and actual result. These are test scenarios, not claims that every check passed.

For the preserved saved-world ZIP and exact directory layout, see [Setup and Demo](Setup-and-Demo). The demo does not create/import a multiplayer world automatically.


---
Reviewed 2026-10-29 against candidate [dfff6e6](https://github.com/TomasServo/AstroluxMotors_AutoDealer/tree/dfff6e6c3b9e9c27158c6b239af8306a20517c10). These instructions describe the 0.9 beta candidate, not the older main branch. See [validation status](Development-and-Validation).
