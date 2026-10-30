# Optional Banking

Carried-cash purchases work without a bank. Astrolux discovers compatible providers; it does not install or enable banking software. The included TSB adapter detects an existing PZ_TSB_Economy server bridge. No universal connection to arbitrary banks, and no included EZPZ adapter, is claimed.

## Provider behavior

- Each bank has its own displayed balance; balances are not pooled.
- Quotes/orders retain the selected provider. Removing it does not convert an outstanding order to cash or another bank.
- Detection must return exactly true only when the compatible server API is ready. Missing providers or unreadable/invalid balances are omitted.
- Account identity comes from the authenticated server player's username, not a client-supplied account field.

## Integration contract

The documented registry is **TSBAstroluxVend/BankAdapters**, using **Banks.register(id, {label, detect, balance, charge})**. Use a stable unique provider ID; do not replace tsb or reuse an ID referenced by saved orders. The packaged **PrivateBankAdapter.lua.example** is an inactive template, not a bank engine.

Detection and balance lookup must be read-only. Balances are finite, exactly representable nonnegative whole dollars. The charge callback must implement one synchronous, bank-owned, rollback-capable transaction: validate account/funds, debit exactly the amount, invoke apply(tx) exactly once, and commit persistent duplicate-receipt protection. The transaction's tx:set changes must roll back with the debit if the callback fails. A deferred client command or withdraw-then-refund substitute does not satisfy this contract.

The provider owns concurrency control, receipt replay protection and restart reconciliation. Offline rollback tests do not establish crash-atomic persistence across separate saved data stores.

## Purchase and recovery

In this candidate, delivery must be ready for an immediate purchase. **The older banking guide's queue description is superseded by Server.lua.** The bank transaction commits before native vehicle creation. Failed or uncertain charges, callback misuse and a failed spawn after debit require a hold and inspection. Cash must not bypass an actor's bank-payment hold.

Resolve outstanding orders before disabling an adapter. Compare bank receipts/debits with Astrolux's payment record, order, vehicle and key; do not automatically retry uncertain delivery. Test authorization, insufficient funds, replays, callback rollback, concurrent clients, reconnects and interrupted saves in a disposable environment.

Before creating or distributing integration code, consult [Changes and Licensing](https://github.com/TomasServo/AstroluxMotors_AutoDealer/wiki/Changes-and-Licensing); this wiki does not amend the repository license.

Sources: [admin banking guide](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/docs/PRIVATE-BANK-INTEGRATION.txt), [inactive template](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/docs/examples/PrivateBankAdapter.lua.example), [current purchase handler](https://github.com/TomasServo/AstroluxMotors_AutoDealer/blob/dfff6e6c3b9e9c27158c6b239af8306a20517c10/mods/PZ_TSB_AstroluxStructure/42/media/lua/server/TSBAstroluxVend/Server.lua).

---
Reviewed 2026-10-29 against candidate commit [`dfff6e6`](https://github.com/TomasServo/AstroluxMotors_AutoDealer/commit/dfff6e6c3b9e9c27158c6b239af8306a20517c10). This wiki describes `codex/astrolux-0.9-beta-rc`, not the older `main` branch. The last candidate update reviewed is documentation-only; runtime checks used unchanged runtime from `66cf9c5`.
