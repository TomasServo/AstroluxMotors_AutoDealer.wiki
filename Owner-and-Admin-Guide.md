# Owner & Admin Guide

This page is for people setting up their own world or server. If you just want to buy a car, use [Buy Your First Car](Quick-Start).

## Install the mod

Use the Astrolux 0.9 beta package with Project Zomboid **42.21.0**. Later game versions may need compatibility checks.

1. Close the game and back up your save and any existing Astrolux mod.
2. Copy the package's `PZ_TSB_AstroluxStructure` folder into your `Zomboid/mods` folder.
3. Enable **Astrolux Motors Auto Dealer** in the game.
4. Try it in a spare world first. Do not enable two copies of the same mod.

You do not need TSB Core or a bank mod. On a server, everyone needs the same mod version. Setup requires **admin** access; in single-player, you are the owner.

## Place or remove a showroom

Choose **Place Astrolux Tower...** from the ground menu. Use a clear **13 × 13** site, stand outside it and within 30 tiles, then review the preview and confirm. Existing objects are not cleared for you.

To remove a showroom, choose **Delete Nearby Astrolux Tower...** and review the confirmation. If placement is interrupted, use **Inspect Held Astrolux Placements** before attempting another placement.

## Configure delivery

1. Open a kiosk and select **Delivery Zone**.
2. Select two corners of the delivery rectangle.
3. Choose one of eight facing directions.
4. Inspect the area and arrow preview.
5. Adjust car/row spacing and optional border or zone-number display as needed.

Keep the area loaded, clear and large enough for the selected vehicles. Set up each kiosk separately. Deleting a zone does not remove vehicles already there.

## Set prices and availability

Open **Admin → Vehicle prices**, select a vehicle family, then a variant.

- Set a family price to price the group.
- Give a particular version its own price when it should cost more or less.
- Enable or disable the vehicles you want to offer.
- Choose fixed prices, or demand pricing that changes prices based on demand.
- Check the extra cost of colors, designs and accessories.

Request fresh quotes after changing prices or availability.

## Configure trade-ins

In the buyback settings, turn trade-ins on or off. Choose how much of a car's value to offer, how damage lowers the offer and how many parts must still be fitted. Choose whether the player needs a key and whether hotwired cars are allowed. You can also choose whether the battery counts in the parts check.

Try an appraisal for each vehicle you intend to support before opening the dealership to players.

## Set sound and showroom options

Adjust world volume and enablement for purchase sounds, music and doors. Players can reduce or mute sound personally. New showrooms start with automatic doors and locked mannequin outfits; existing explicit settings are retained.

## Cash and optional banking

Cash works without a bank mod. To offer banking, install a compatible provider separately and follow the package's `README-ADMIN-BANKING.txt` guide. Astrolux does not install a bank for you.

## Handle a failed purchase

Check the purchase record, money, car and key before trying to fix a failed purchase. Cancelling an order does **not** automatically refund money or remove a vehicle. Preserve a backup before resolving uncertain transactions.
