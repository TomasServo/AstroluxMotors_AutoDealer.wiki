# Changes and Licensing

## Latest reviewed changes

This wiki follows candidate **dfff6e6**, not default-branch **1fa53b2**. These are development checkpoints, not evidence of a published Steam release.

| Commit | Change |
| --- | --- |
| [dfff6e6](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6) | Records successful challenge-world startup and clarifies New Game → Choose Mods → Accept → Challenges → Next setup. Gameplay/save-reload and DemoReady defaults remain pending. |
| [66cf9c5](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/66cf9c5) | Records user-confirmed multiplayer mixed-terrain restoration. |
| [6a8c2de](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/6a8c2de) | Repairs legacy regression fixtures/runner and restores current pricing policies in trade offers. |
| [f559c14](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/f559c14) | Updates beta metadata and documents Workshop release gates. |
| [06e62a2](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/06e62a2) | Aligns the package manifest with committed bytes. |
| [4d0f367](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/4d0f367) | Checkpoints 0.9 beta multiplayer fixes and the preserved demo save. |
| [1fa53b2](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/1fa53b2) | Older main-branch fixes for delivery feedback, shopper price data and trade-in price checks. |

The tradeOffer correction in 6a8c2de removes a raw-native-offer shortcut. Ordinary offers now pass through resolve, and family variants through variant, preserving current demand pricing, configuration surcharges and disable policies. Tests cover repeated lookups without compounding prices.

## How to read older documents

The consolidated [CHANGELOG.md](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/CHANGELOG.md) describes October 22–23 milestones and is not a complete October 29 candidate changelog. Several inherited pages retain prototype-era statements:

- Queued delivery descriptions are superseded by the candidate's immediate-purchase server path; automatic queued dispatch is disabled.
- Old single-player debug/lab-only placement descriptions do not describe the current release placement interface and admin access checks.
- Old 15% purchase/10% music defaults differ from current code defaults of 100% purchase, 50% music and 100% door volume; saved settings still prevail.
- Jacket-only and earlier display-pack assumptions are not current asset validation. Both standalone historical asset checks fail during this review.
- Workshop subscription language in draft documentation does not prove a Workshop release is available.

Current source, commit-pinned candidate status, and the explicit test boundaries in this wiki explain these differences. The underlying repository documents were preserved.

## Copyright and permissions

The repository's [LICENSE](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/LICENSE) remains unchanged. Its text is:

> Copyright © 2026 TomasServo. All rights reserved.
>
> Server administrators may install and use this mod on their servers.
>
> Copying, modifying, redistributing, or repackaging the mod’s code or assets is not permitted without my prior written permission. Installation copies necessary to run the mod on a server are permitted.
>
> For custom building designs, modifications, or updates needed for your server, please contact me to discuss your request.
>
> Permission to use this mod does not include permission to create or distribute modified versions.

The [draft Workshop description](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/WORKSHOP-DESCRIPTION.bbcode.txt) separately describes limited permission for independently written compatibility harnesses. That draft is broader than the root LICENSE and is not a replacement license. This wiki does not resolve that discrepancy or grant additional rights; ask TomasServo to clarify applicable permission before distributing an integration or modified package.

## Assets and attribution

Retain the project's [display provenance](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/DISPLAY-PROVENANCE.md), [native evidence](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/NATIVE-EVIDENCE.md), [depth notes](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/DEPTH-COVERAGE.md) and [racing-jacket notes](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/RACING-JACKETS.md) as historical evidence with their stated dates and scope. They do not establish acceptance for every subsequent asset revision.

Project Zomboid and third-party content remain subject to their respective owners' rights. Separately installed vehicle packs are not bundled dealership vehicles. The README identifies distributed audio permissions/provenance as a pre-Workshop requirement. Publishing this documentation does not change those requirements.

## Documentation publication scope

This wiki adds product guides and navigation only. It does not merge the candidate into main, edit code or tests, alter LICENSE, redistribute mod assets, upload to Workshop, install the game mod, or deploy a server.

---
Reviewed 2026-10-29 against candidate commit [`dfff6e6`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6c3b9e9c27158c6b239af8306a20517c10). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch. The last candidate update reviewed is documentation-only; runtime checks used unchanged runtime from `66cf9c5`.
