# Astrolux Motors Auto Dealer

A standalone Project Zomboid dealership with a furnished glass showroom, decorative vehicle-display tower, sales kiosks, vehicle purchases and trade-ins.

**Status: 0.9 beta release candidate; Workshop publication remains on hold. Multiplayer is experimental.** The candidate specifies **Build 42.21.0 minimum**; later builds still need compatibility checks. This wiki does not announce a Steam release.

## Which version does this wiki describe?

The reviewed candidate is [codex/astrolux-0.9-beta-rc](https://github.com/TomasServo/AstroluxMotors_AutoDealer/tree/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4), commit **66cf9c5**. The repository default branch, **main**, was at **1fa53b2** during review and does not contain all of these changes. Use instructions matching your package.

## Read the guides

| Guide | What it covers |
| --- | --- |
| [Setup and Demo](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Setup-and-Demo) | Requirements, mod IDs, candidate setup and preserved save |
| [Shopping and Trade-ins](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Shopping-and-Trade-ins) | Quotes, immediate delivery, keys, appraisals and payments |
| [Administration](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Administration) | Access, placement, delivery areas, pricing, sound and recovery |
| [Optional Banking](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Optional-Banking) | Provider requirements and integration contract |
| [Troubleshooting](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Troubleshooting) | Refused transactions, held operations, power and demo issues |
| [Development and Validation](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Development-and-Validation) | Architecture, tests, review findings and release gates |
| [Changes and Licensing](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Changes-and-Licensing) | Recent commits, documentation differences, permissions and provenance |

## What is included?

- Configurable vehicle families and variants, static or demand pricing, supported finishes and accessories.
- Powered sales kiosks and administrator-defined delivery rectangles with eight headings.
- Supported-vehicle trade-in appraisals, including configurable eligibility and valuation policies.
- Showroom furnishings, sliding entrances, mannequin outfit locks, music and personal audio controls.
- Optional single-player test-map/demo package and a preserved saved world.

No banking mod or TSB Core is required for supported carried-cash purchases. Third-party vehicle packs are separate. Tower vehicle imagery is decorative; it does not supply driveable vehicles or an inventory-driven display.

## Validation boundary

The repository records targeted multiplayer acceptance for placement/deletion, furnishings, mixed-terrain restoration, mannequin locks, municipal-power persistence and ordinary-player menu permissions. This is not comprehensive multiplayer-commerce acceptance. Fresh challenge creation/save-reload and the preserved save with the final runtime remain pending.

The documentation review also found two failing historical asset checks; see [Development and Validation](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Development-and-Validation). No mod was installed or deployed while preparing this wiki.

Sources: [candidate status](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/docs/RELEASE-CANDIDATE-STATUS.md), [final scrub](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/docs/FINAL-SCRUB.md), [mod metadata](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4/mods/PZ_TSB_AstroluxStructure/42/mod.info).

---
Reviewed 2026-10-29 against candidate commit [`66cf9c5`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/66cf9c5d0116e6c6e62dfb37e73f6bcb104838c4). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch.
