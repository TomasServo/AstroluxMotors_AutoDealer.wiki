# Administration

## Access and placement

The single-player owner can configure the candidate without debug mode. In multiplayer, the relevant access checks require the **admin** access level; moderator status or client-side debug alone does not grant administration. Ordinary players do not receive the Delivery Zone tab.

The current world menu offers **Place Astrolux Tower...**, **Inspect Held Astrolux Placements**, and **Delete Nearby Astrolux Tower...**. Placement uses a preview and confirmation, then server validation. The placement tooltip calls for a clear **13 × 13 footprint**, with the player outside it and within 30 tiles. Existing objects are not automatically cleared. Configure kiosk delivery zones separately.

Use the inspection workflow for interrupted placement; do not paste repeatedly over a partial structure. Deletion is a reviewed, confirmed operation. Current deletion logic restores recorded original terrain while respecting ownership and player changes. Its targeted multiplayer restoration acceptance is recorded in the candidate status; this is not proof of every possible site configuration.

## Kiosks, delivery and prices

Place the native **Astrolux Motors Sales Kiosk** furniture item. Configure each kiosk's delivery rectangle using two corners and one of eight headings. Preview the area/direction, keep it loaded and clear, and make it large enough for the selected vehicle. Optional border and yellow zone-number visibility are available, along with car/row spacing controls. Deleting a delivery zone does not move or remove existing vehicles.

Under **Admin → Vehicle prices**, choose the alphabetical family and variant. Review availability, model-wide pricing, variant overrides, compatible finishes/accessories, and static versus demand pricing. Saved world policy takes precedence over defaults. Changed policies can invalidate quotes; request a new quote afterward.

Buyback settings govern enablement, base percentage, damage deductions, required installed parts, battery exclusion, matching keys and hotwired vehicles. Test each supported vehicle/profile before making it available.

## Sound and showroom settings

The candidate supports purchase, showroom-music and door audio controls. World volume values are whole percentages from 0–100. Current code defaults are **purchase 100%, music 50%, doors 100%**; existing saved values remain authoritative. Personal volume multiplies the world level, and personal mute cannot re-enable a world-disabled sound. Two music track identifiers are supported; the default is track 2. Play starts playback again rather than resuming a saved seek position.

New towers default to automatic doors and locked mannequin outfits; explicit existing settings are preserved. Native windows and doors retain breakable behavior. No bundled Java protection component is promised.

## Recovery

Inspect money, receipt, order, vehicle and key before resolving a hold. Order recovery only allows supported cancellations and does not refund money, delete vehicles or alter keys. A committed payment/key requires manual reconciliation. A missing *loaded* vehicle is not proof of absence from the saved world. Preserve backups and evidence before any recovery action.

Sources: [placement UI](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/client/TSBAstroluxStructure/ReleaseClient.lua), [access](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/shared/TSBAstroluxStructure/ReleaseAccess.lua), [server controls](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/server/TSBAstroluxVend/Server.lua), [audio settings](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/shared/TSBAstroluxVend/AudioSettings.lua), [order recovery](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/server/TSBAstroluxVend/OrderRecovery.lua).

---
Reviewed 2026-10-29 against candidate commit [`dfff6e6`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6c3b9e9c27158c6b239af8306a20517c10). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch. The last candidate update reviewed is documentation-only; runtime checks used unchanged runtime from `66cf9c5`.
