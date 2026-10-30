# Set Up the Showroom

[Server Admins](Owner-and-Admin-Guide) · Next: [Run the Dealership](Admin-Settings)

## Place the tower

1. Join as an **admin** and find a clear **13 × 13** site on the ground.
2. Keep vehicles, loose items and other obstructions out of the site.
3. Right-click the ground and choose **Place Astrolux Tower...**.
4. Stand outside the footprint and within **30 tiles**.
5. Check the preview, then confirm and wait for placement to finish.
6. Walk around the showroom and test the entrances, furniture and kiosks.

The builder does not clear existing objects for you. If it stops partway through, use **Inspect Held Astrolux Placements** instead of pasting over it again. The upper car display is decoration, not a walkable parking garage.

## Supply electricity

The sales kiosks need power to quote and sell vehicles. The showroom uses available grid electricity or the game's generator power rules. After the grid shuts off, provide a working generator with suitable coverage under your server's rules.

Check the actual kiosk square: a powered object elsewhere does not prove the kiosk has power. A black sales screen is a reason to check the supply first. Test power off/on and a server restart before opening the dealership.

## Mark where purchased cars appear

Configure **each kiosk separately**:

1. Open the kiosk as admin and select **Delivery Zone**.
2. Choose **Select Rectangle on the Map**, then select two corners of an open parking area.
3. Pick one of the eight facing directions.
4. Use **Preview Unsaved Parking Layout** to check the car positions.
5. Set the side-to-side car gap and bumper-to-bumper row gap, measured in tiles.
6. Choose **Save Zone, Direction & Car Spacing**. For later spacing-only changes, use **Apply Spacing**.
7. Use **Refresh Delivery Zone** or **View Delivery Zone** to check the saved area.

Keep the area outside the showroom, loaded and clear. Allow extra space for large vehicles and for players to drive out. **Visible Yellow Delivery Border** and **Visible Yellow Delivery Number** help show the parking areas.

Use **Edit Saved Zone** to change the rectangle. **Delete Delivery Zone** removes its setup, not parked vehicles. New purchases need a new zone, and outstanding orders must be resolved first.

Purchases are immediate: if delivery is blocked or unavailable, fix the area and have the player request a fresh quote. There is no automatic background delivery queue.

## Doors, displays and supplies

In the admin **Settings** page:

- Use the north, south, east and west entrance controls to configure the showroom's entrances.
- **Automatic doors (safe zones)** makes unlocked sliding doors respond to nearby players. It does not create a safe zone or change your server's protection rules.
- **Lock showroom mannequin outfits** controls the display outfits. Unlock them when you want to change the outfits, then lock them again.
- **Enable coffee-supply restocking** controls the showroom supply feature. The designated supplies container also offers **Save current supplies — restock every 10 real minutes**. Stock only what you intend to provide before saving it.

New towers start with automatic doors and outfit locks enabled. Existing saved choices are retained. Windows and doors remain breakable; arrange any safe-zone protection through your server's own tools.

## Remove a showroom

Back up the world, clear players and belongings from the site, then use **Delete Nearby Astrolux Tower...** and check the confirmation. Inspect the restored ground and nearby objects afterward, including from another client. Never use removal as a shortcut for resolving paid orders.
