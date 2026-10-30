# Maintenance & Recovery

[Server Admins](Owner-and-Admin-Guide)

## Update without mixing versions

1. Tell players about the maintenance window and stop the server cleanly.
2. Back up the full world, database, settings and current mod package together.
3. Update the server and clients to the same package. Remove duplicate copies from the active mod search locations.
4. Restart the server and clients after changing Lua files; do not rely on a running game to pick up server updates.
5. Check the showroom, power, delivery zones and saved settings. Make one test purchase and trade-in before reopening.

Keep the old package and matching world backup until checks pass. Do not restore isolated transaction files or mix an old world snapshot with newer payment records. The single-player test save is not a server backup.

## Inspect a failed purchase

Ask the player to stop retrying. Record their name, kiosk, vehicle, order number, money change and whether a car or key appeared.

Open **Settings → Inspect / Recover Orders**, then **Refresh Orders**. Select the order and read its status, original failure and reason for allowing or refusing cancellation.

**Cancel Selected Order (No Refund)** is only for eligible orders. It does not refund money, issue keys, delete cars or retry delivery. If the confirmation requires you to verify a partial vehicle was removed, check the saved world first: not seeing a car nearby is not proof that it is gone.

For committed bank payments or uncertain cash/key outcomes, reconcile the records and world before deciding on any manual correction. Do not cancel and refund blindly.

## Recover a held trade-in

1. Open **Settings → Inspect / Recover Trade-Ins** and click **Refresh Held Trade-Ins**.
2. Select the held trade and compare its vehicles with the saved world.
3. Verify the total the player should receive and how much they already received, including earlier partial payments.
4. Enter **Verified Settlement Total ($)** and **Verified Already Paid ($)**.
5. Add a **Reconciliation Note** explaining the vehicle and payment checks.
6. Tick **I Verified Vehicle Removals, Settlement Total & Money Already Received** only after completing those checks.
7. Choose **Resolve & Pay Verified Remainder** and check the confirmation amount before accepting.

Example: a verified $600 settlement with $200 already received leaves **$400** to pay. Recovery does not remove vehicles. Cash that was spent or transferred cannot be proven absent by looking at the player's current inventory alone.

## Common server problems

| Problem | First checks |
| --- | --- |
| Players cannot join after an update | Compare server/client game versions and mod packages; check duplicate copies and restart both sides |
| Admin menu or placement is missing | Verify the account has the admin access level, the mod is enabled on the server, and the player is alive |
| Kiosk is black or refuses purchases | Check electricity at the kiosk and the delivery area's setup |
| Car does not fit | Enlarge the rectangle, adjust gaps, inspect the preview and clear obstacles |
| Changed price is not appearing | Save the setting, check the selected variant and its overrides, then obtain a fresh quote |
| Placement is held | Use Inspect Held Astrolux Placements; do not repeatedly paste over the site |
| A button says to wait | Wait a moment and try once more instead of repeatedly clicking |
| Banking option is missing | Verify the server provider/bridge, readable account balance and compatible version |

For a bug report, include the game/mod version, relevant vehicle/bank mods, exact steps and error message. For transactions include the order or trade ID and what happened to the money, vehicle and key. Remove passwords, tokens and connection details before sharing logs.
