# Compatibility & Requirements

| Component | Required? | Notes |
| --- | --- | --- |
| Project Zomboid Build 42.21.0 | Yes, candidate minimum | Later builds need compatibility checks; not Build 41 |
| `PZ_TSB_AstroluxStructure` | Yes | Main dealership mod ID |
| `PZ_TSB_AstroluxTestMap` | For the demo route only | Single-player preview lot |
| TSB Core | No | Standalone dealership |
| Banking mod/provider | No | Supported carried cash works independently |
| Third-party vehicle packs | Optional | Supply their own vehicles; compatibility is per vehicle/profile |
| Matching server/client runtime | For multiplayer | Restart after Lua deployment before checksum testing |

Do not combine duplicate local and Workshop installations of the same mod ID. The retired dealership's saved orders/balances are not migrated. A saved-world ZIP does not install or enable its mods.

Multiplayer remains experimental. Recorded placement, restoration, power and permissions tests are not blanket commerce, bank-provider or vehicle-pack certification. Server safe-zone behavior depends on the server implementation; native glass and doors retain breakable behavior.

See [Setup and Demo](Setup-and-Demo) and [Optional Banking](Optional-Banking) for package and provider details.


---
Reviewed 2026-10-29 against candidate [dfff6e6](https://github.com/TomasServo/AstroluxMotors_AutoDealer/tree/dfff6e6c3b9e9c27158c6b239af8306a20517c10). These instructions describe the 0.9 beta candidate, not the older main branch. See [validation status](Development-and-Validation).
