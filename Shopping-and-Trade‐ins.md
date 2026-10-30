# Shopping and Trade-ins

## Buy a vehicle

1. Visit a configured Astrolux Motors Sales Kiosk and open its menu.
2. Browse the enabled vehicle families and variants. Select available finishes and compatible accessories.
3. Choose carried cash or an available compatible bank provider, then request a quote.
4. Review the quoted price and confirm. Quotes expire after 60 seconds and must still match current vehicle, configuration and pricing policies.
5. Verify the delivered vehicle and its matching key. New purchased vehicles are prepared with empty cargo.

**Current candidate behavior: immediate purchases only.** The kiosk must have power and delivery must be ready. A blocked, unloaded, unsuitable or unconfigured delivery area is grounds for refusal before normal purchase effects. Clear the problem and request a fresh quote. There is no background queue that will automatically deliver later.

The internal order journal still uses a queued state during processing; that does not mean scheduled delivery is enabled. Older README/changelog/banking text describing queued purchases is historical. Server.deliverQueued does nothing in this candidate.

Cash checks a valid payment plan, creates the vehicle/key, then deducts. A compatible bank commits its own transaction before native creation. Uncertain spawn/debit/key outcomes enter a hold: do not buy again or assume an automatic refund. Ask an administrator to inspect the order, payment and world state.

## Catalog and pricing

Offers depend on loaded game scripts, enabled mods and owner policies. Service/light-bar variants need explicit owner enablement by default. Static pricing keeps configured prices; demand pricing adjusts supported offers over time and completed purchases. Family prices, variant overrides and configuration surcharges affect the final quote. Vehicle and accessory compatibility is not universal.

## Trade-ins

Select one or several eligible vehicles in **Trade-ins**, request appraisals and inspect individual offers and the total before accepting. Owners control buybacks, base value, damage deductions, installed-parts thresholds, battery exclusion, required keys and hotwire policy. A matching player-made key can qualify when a key is required.

Eligibility also depends on supported appraisal profiles, installed equipment, occupancy/cargo and current policy. Unsupported vehicles should explain why they cannot be appraised. Appraisal is not a guarantee that every vehicle pack or damaged accessory is supported. Accept only after reviewing the offered payout; verify removal and payment once. Uncertain removal/payment requires administrator reconciliation.

The latest pricing repair routes trade offers through current family/variant resolution, retaining demand pricing, surcharges and disable policies instead of returning a raw native offer.

Sources: [Server](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/server/TSBAstroluxVend/Server.lua), [Domain](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/shared/TSBAstroluxVend/Domain.lua), [trade pricing repair](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/LEGACY-TEST-REPAIR.md), [configuration](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/shared/TSBAstroluxVend/Config.lua).

---
Reviewed 2026-10-29 against candidate commit [`dfff6e6`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6c3b9e9c27158c6b239af8306a20517c10). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch. The last candidate update reviewed is documentation-only; runtime checks used unchanged runtime from `66cf9c5`.
