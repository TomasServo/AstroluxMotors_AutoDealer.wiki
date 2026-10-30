# Troubleshooting

| Symptom | What to check |
| --- | --- |
| Black kiosk screen or purchase refused for power | Check the kiosk's world power supply. Current quote/buy handlers require power. |
| No delivery, blocked/unloaded area | Configure and load a suitable clear rectangle, then request a fresh quote. Automatic queued delivery is disabled. |
| Quote expired | Quotes last 60 seconds and must match the current offer, finish/equipment, provider and pricing policy. Request another quote. |
| Order or payment on hold | Stop repeat purchases. Ask an admin to compare receipt, money, vehicle, key and order state before recovery. |
| Bank missing from the menu | Confirm a compatible server provider and readable account balance. Astrolux does not install a bank; no-bank cash operation is supported. |
| Vehicle/variant absent | Check loaded vehicle scripts, owner availability and family/variant policies. Third-party vehicle packs are separate. |
| Trade-in refused | Read its reason; inspect profile support, keys, hotwire policy, installed parts, damage, cargo and occupancy. |
| Delivery Zone tab absent for a normal player | Expected. The candidate restricts this tab to authorized administration. Client debug is not multiplayer admin access. |
| Placement stopped or debris after deletion | Use the held-placement inspection/recovery workflow and record the exact state. Do not repeatedly paste over partial work. |
| Demo missing | In New Game → Choose Mods, enable both mod IDs and click Accept; check game version and completed Lua reload/restart. Follow candidate instructions, not an assumed published Workshop package. |
| Demo lacks prepared zones or starter cash | Known candidate gap: DemoReady.lua still gates on the old world name. Challenge startup is recorded as confirmed; full gameplay/save-reload acceptance remains pending. |
| Imported save missing | Check directory nesting and the profile/cachedir used by the launcher. The ZIP contains a saved world, not installed mods. |
| No sound | Check world enablement/volume, personal mute/volume, selected track, local playback state and native game audio settings. |

## Recovery limits

A cancelled order is not an automatic refund. The current recovery control archives only eligible orders without changing money, vehicles or keys. Committed payments and keys require manual reconciliation; absence from loaded vehicles alone cannot prove a vehicle never spawned. Preserve the saved world and relevant evidence.

For multiplayer issues, first verify server and all clients use the same candidate files. Targeted placement/power tests do not certify simultaneous purchases, all banks or all vehicle packs.

## Report a reproducible issue

Use the [repository issue tracker](https://github.com/TomasServo/AstroluxMotors_AutoDealer/issues). Include the game build, Astrolux branch/commit, single-player or multiplayer mode, relevant mods/integrations, exact steps, expected result and actual result. For transactions, state whether money changed, a vehicle appeared and a key arrived. Include the order status and relevant error/screenshot. Remove credentials, connection details and other private data before sharing logs.

Sources: [purchase handler](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/server/TSBAstroluxVend/Server.lua), [order recovery](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/server/TSBAstroluxVend/OrderRecovery.lua), [release gates](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/FINAL-SCRUB.md).

---
Reviewed 2026-10-29 against candidate commit [`dfff6e6`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6c3b9e9c27158c6b239af8306a20517c10). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch. The last candidate update reviewed is documentation-only; runtime checks used unchanged runtime from `66cf9c5`.
