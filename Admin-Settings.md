# Run the Dealership

[Server Admins](Owner-and-Admin-Guide) · Next: [Maintenance & Recovery](Admin-Maintenance)

Open the kiosk's admin controls. Change one group of settings at a time, use its Save button where shown, and check the result with a fresh player quote.

## Prices & Catalog

Set the Normal, Heavy Duty and Sports class prices, then click **Save Class Prices**. The current beta's new defaults are **$400 / $600 / $1,000** respectively; existing saved overrides are kept.

- Check **Static Pricing** for fixed pricing; leave it unchecked for demand pricing.
- Under demand pricing, set the increase and recovery rates, then use **Save Demand Rates**. Recovery is measured per game day.
- Use the class or model demand-reset buttons only when you want to reset accumulated demand.
- **Save Special Paint Surcharge** sets the general special-paint extra charge.

## Vehicles & Prices

1. Select the model and variation.
2. Set a model-wide price with **Apply to All Variants / Reset Overrides**. This also clears the model's individual variant overrides, so use it deliberately.
3. To price one version differently, select it and choose **Set Price for This Variation**.
4. Use **Clear Variant Override / Use Model Price** to return that version to its model price.
5. Set **Offer This Vehicle Variation** to decide whether players can buy it.

Vehicle choices come from installed scripts and supported packs. Test each vehicle you offer; appearing in a catalog is not proof that every accessory and trade-in rule works with it.

## Color Prices

Select a model, variation and color/design. Enter its extra charge and choose **Save Color / Design Surcharge**. Use **Reset Color / Design to Default** to undo that specific override. Check the player's final quote after changing it.

## Accessory Settings

Select the vehicle and accessory. Set its availability and price, then use **Save Accessory Price, Buffs & Protection**.

Extra controls include **Enable Added Storage Bonus** and **Override Native Armor / Bull Bar Behavior**, with bonus/protection values for supported accessories. **Enable Added Accessory Buffs** is the broader switch under Prices & Catalog. Leave unfamiliar overrides unchanged until you have tested that vehicle and accessory; these settings do not make every third-party part compatible.

## Buybacks

| Setting | What it controls |
| --- | --- |
| Enable Vehicle Buybacks | Whether players can sell supported vehicles to the dealer |
| Base buyback percentage | The starting offer as a percentage of current retail value |
| Damage deduction | How damage reduces the offer |
| Minimum installed parts | How complete the car must be |
| Require Matching Carried Key | Whether the player must carry the right key; a matching player-made key can qualify |
| Exclude Battery from Installed-Parts Count | Whether the battery is left out of that count |
| Allow Hotwired Vehicle Trade-Ins | Whether hotwired vehicles may qualify |

Click **Save Buyback Policy**. Test both a valid vehicle and one that should be refused. Check cargo, occupants and unsupported appraisal messages too.

**Vehicle Part Appraisal Values** is for advanced tuning. Select the model, variation and part; choose **This Variation** or **All Vehicles with This Part**, then the role (**Automatic / Inherited Rule**, **Base Component** or **Accessory**) and full retail value. A rule covering all vehicles has a wider effect: inspect several appraisals after changing it.

## Music and sound

In **Settings**, enable or disable purchase/trade-in sounds, showroom music and sliding-door sounds. Adjust their volume and use Play/Pause to listen. Choose **Lounge** or **Elevator** as the default music. Players have personal volume/mute and track choices; they cannot override a world-disabled sound. Play starts playback again rather than resuming a saved position.

## Cash and optional banking

Cash works without any bank mod. A bank option needs a compatible provider installed and working on the server. The package can detect the TSB bridge when present, but does not bundle every third-party bank integration.

For a custom bank, give its developer the package's `docs/PRIVATE-BANK-INTEGRATION.txt` and `docs/examples/PrivateBankAdapter.lua.example`. The example is inactive; renaming it alone does not create a working bank connection. Keep a custom integration in its own compatibility mod.

Test balances, insufficient funds, successful purchases and interrupted payments in a test world before offering banking to players. Confirm the cash-only route still works.
