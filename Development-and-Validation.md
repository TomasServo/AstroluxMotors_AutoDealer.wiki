# Development and Validation

## Architecture

The main runtime is in **mods/PZ_TSB_AstroluxStructure/42/media/lua/**. Shared modules define catalog, pricing/demand, appraisal, configuration and transaction-domain behavior. Client modules implement kiosk tabs, previews, audio and placement/recovery interfaces. Server modules authenticate commands and control kiosks, delivery, cash/bank payments, trade-ins and structural operations. World state and journals support conservative recovery; mocked tests cannot establish native-engine or disk-persistence guarantees.

The optional **PZ_TSB_AstroluxTestMap** package contains the test lot and single-player challenge. Decorative tower art is separate from actual purchased vehicles. Historical prototype evidence remains useful context but is not a current installation or feature contract.

## Recorded results versus this review

| Check | Evidence/status |
| --- | --- |
| 24 legacy Lua regression scripts | Candidate reports passes under Lua 5.1/Lupa and Fengari; the committed JSON contains 24 pass records. Not rerun successfully in this wiki session. |
| Five targeted RC scripts | Candidate reports passes for deletion/replay, cleanup, terrain restoration, power and authorization. Not rerun here: Lupa is absent. |
| Runtime Lua syntax | Candidate records 274 parsed files. This review independently counted 274 files, but did not repeat Lua parsing. |
| Save ZIP | Integrity check passed in this review; 532 file entries. Byte equality with the original frozen source is a repository-recorded result, not independently repeated here. |
| Node test runner | Attempted here; stopped because fengari-node-cli was unavailable. No dependency installation performed. |
| tests/depth-coverage.py | **Fails in this review** at its fixed historical display-pack SHA-256 assertion, before pixel coverage validation. Current coverage is not established by this test run. |
| tests/racing-jackets.py | **Fails in this review** at its jacket-only item-set assertion. The candidate contains additional clothing; subsequent GUID/model assertions were not reached. |

The two Python asset scripts are not included in the Node runner's discovered Lua test set. Therefore, the recorded 24 passing Lua scripts do **not** mean every repository check passes. These failures need refreshed asset baselines/expectations and further validation; they do not by themselves establish an in-game rendering or clothing defect. No tests or runtime files were changed for this documentation review.

## Running existing checks in a prepared development environment

- **npm test** runs tests/run.cjs with an existing fengari-node-cli dependency; TSB_LUA_CLI can identify an existing Fengari CLI. It parses runtime Lua in both packages and discovers Lua regression scripts, excluding the shared cash fixture as a standalone test.
- **python tests/run_legacy.py** uses Lupa Lua 5.1 and isolated VMs. It writes docs/LEGACY-TEST-RESULTS.json, so use a disposable checkout when preserving repository files.
- Run the five **tests/rc/test_*.py** scripts individually with Lupa.
- Run the two standalone Python asset scripts separately; depth coverage also requires Pillow.

The older README's npm ci instruction is not directly reproducible from this checkout because no package-lock.json is committed. The later test-repair document describes npm install instead. No dependency installation was performed for this wiki.

## Current release gates

1. Complete native demo gameplay and save/reload checks. Challenge-world startup is now recorded as user-confirmed in dfff6e6.
2. Preserved save loaded with the final matching runtime.
3. Decide/fix the DemoReady old-world-name gate for intended challenge delivery defaults and starter cash.
4. Reconcile the historical asset checks and stale documentation before claiming full validation.
5. Broader multiplayer commerce, concurrent transactions, interruption/reconnection, bank restart behavior and vehicle/accessory compatibility testing.
6. Final packaging/Workshop review and applicable asset/audio provenance permissions. Steam Overlay opening is deferred; copy-link fallback remains.

Targeted multiplayer acceptance recorded on October 29 covers placement/deletion, complete furnishings, terrain restoration, mannequin locks, power persistence and normal-player menu restrictions. It is not comprehensive native acceptance.

Sources: [test repair](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/LEGACY-TEST-REPAIR.md), [recorded results](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/LEGACY-TEST-RESULTS.json), [runner](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/tests/run.cjs), [depth test](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/tests/depth-coverage.py), [jacket test](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/tests/racing-jackets.py), [final scrub](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/docs/FINAL-SCRUB.md).

---
Reviewed 2026-10-29 against candidate commit [`dfff6e6`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6c3b9e9c27158c6b239af8306a20517c10). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch. The last candidate update reviewed is documentation-only; runtime checks used unchanged runtime from `66cf9c5`.
