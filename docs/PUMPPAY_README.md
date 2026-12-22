# PumpPay

**Test / development wallet:**

```
8mkMh86Ji5byvxYwvwyzRDmCkxQijCiWEvMYhbrPnHbw
```

> **Storage wallet disclosure:** A Solana wallet is initially created as a storage
> point for the fees. Fees are stored in this Solana wallet first, then settled
> and paid out to X accounts in X Pay.

## Overview

PumpPay is the Pump fee settlement layer for X Pay. PumpPay routes Pump fees to
X accounts, paid in X Pay.

Creators link an X account to a coin. Protocol fees and creator fees are
collected on Solana, stored in the PumpPay storage wallet, and settled to the
linked X Pay account. The creator is paid in X Pay. The protocol is paid in
X Pay.

PumpPay does not change fee calculation. PumpPay changes fee destination.

## How PumpPay Works

### 1. Link an X account

The creator links an X account to a coin with `link_x_pay_account`. The link is
stored on-chain in a `PumpPayLink` PDA, keyed by the coin mint and the X user ID.

The X user ID is the numeric account ID. Handles are resolved to user IDs at
link time and stored by ID, so payouts follow the account even if the handle
changes.

### 2. Trade on Pump

Buys and sells on the bonding curve and PumpSwap pay fees exactly as they do
today. Protocol fees and creator fees are calculated from the existing fee
basis points in `Global`.

No changes are required to `create`, `create_v2`, `buy`, `sell`, `buy_v3`,
`sell_v2`, or `buy_exact_quote_in_v2`. PumpPay sits on top of the existing fee
system.

### 3. Fees are stored in the Solana storage wallet

Fees are first stored in a Solana wallet. This wallet is the PumpPay storage
point.

For development, the storage wallet is:

```
8mkMh86Ji5byvxYwvwyzRDmCkxQijCiWEvMYhbrPnHbw
```

The storage wallet holds accumulated fees until settlement. Settlement moves
fees from the Solana storage wallet to X Pay.

### 4. Settlement to X Pay

The PumpPay settlement service reads fee balances from the storage wallet,
converts SOL to USD at the settlement rate, and submits a payout to X Pay
through the X Payments API.

Settlement is idempotent. Each payout carries a unique PumpPay payout ID, and
X Pay deduplicates on that ID.

Payouts are confirmed through the X Pay webhook `xpay.payout.completed`. The
on-chain `PumpPayLink` is updated with the last settled amount, last settled
slot, and payout status.

### 5. Payout to the X account

The X account receives the payout in X Pay. The creator sees the credit in X
Pay, tied to the X account linked to the coin.

## Fee Destinations

| Fee | Destination |
|---|---|
| Creator fee | Creator's X Pay account, via the Solana storage wallet |
| Protocol fee | Pump's X Pay account, via the Solana storage wallet |
| Holder rewards | Holder rewards PDA |
| Block 0 tax | `Global::block0_tax_bps`, settled through PumpPay |

All Pump fees are paid to X accounts in X Pay through PumpPay.

## Instructions

### `link_x_pay_account`

Links an X account to a coin.

```rust
pub fn link_x_pay_account(
    ctx: Context<LinkXPayout>,
    x_user_id: u64,
    x_pay_account_id: String,
) -> Result<()>
```

Accounts:

- `payer` — the creator, signer
- `mint` — the coin mint
- `pump_pay_link` — PDA, seeds: `["pumppay-link", mint, x_user_id]`
- `system_program`

### `settle_pump_pay_fees`

Settles accumulated fees from the storage wallet to X Pay.

```rust
pub fn settle_pump_pay_fees(
    ctx: Context<SettlePumpPayFees>,
    payout_id: String,
    amount_usd: u64,
) -> Result<()>
```

Accounts:

- `authority` — PumpPay settlement authority, signer
- `storage_wallet` — the Solana storage point wallet
- `pump_pay_link` — the linked `PumpPayLink` PDA

### `unlink_x_pay_account`

Removes the X account link from a coin. Future fees return to the standard
Solana fee flow.

```rust
pub fn unlink_x_pay_account(ctx: Context<UnlinkXPayout>) -> Result<()>
```

## Accounts

### `PumpPayLink`

```rust
#[account]
pub struct PumpPayLink {
    pub mint: Pubkey,
    pub x_user_id: u64,
    pub x_pay_account_id: String,
    pub storage_wallet: Pubkey,
    pub linked_at_slot: u64,
    pub last_settled_amount_usd: u64,
    pub last_settled_slot: u64,
    pub settled: bool,
    pub bump: u8,
}
```

`storage_wallet` is the Solana wallet initially created as a storage point for
the fees. Development storage wallet:

```
8mkMh86Ji5byvxYwvwyzRDmCkxQijCiWEvMYhbrPnHbw
```

## X Pay Settlement

Settlement uses the X Payments API:

```
POST https://api.x.com/2/payments/payouts
Authorization: Bearer <X Payments OAuth 2.0 token>
Idempotency-Key: <PumpPay payout ID>
```

Request:

```json
{
  "x_user_id": "44196397",
  "x_pay_account_id": "xpay_acct_01J...",
  "amount": {
    "value": "42.00",
    "currency": "USD"
  },
  "reference": {
    "source": "pump.fun",
    "payout_id": "pp_01J...",
    "mint": "CoinMint..."
  }
}
```

Response:

```json
{
  "payout_id": "xpay_po_01J...",
  "status": "completed",
  "x_user_id": "44196397",
  "amount": {
    "value": "42.00",
    "currency": "USD"
  }
}
```

The settlement service listens for `xpay.payout.completed` and writes the
result back on-chain with `settle_pump_pay_fees`.

## Global Configuration

PumpPay is controlled from `Global`:

```rust
pub struct Global {
    // existing fields...
    pub pumppay_enabled: bool,
    pub pumppay_storage_wallet: Pubkey,
    pub pumppay_settlement_authority: Pubkey,
}
```

`pumppay_storage_wallet` is the Solana wallet initially created as a storage
point for the fees. Production uses the Pump-controlled storage wallet.
Development uses:

```
8mkMh86Ji5byvxYwvwyzRDmCkxQijCiWEvMYhbrPnHbw
```

## SDK

```ts
import { linkXPayout } from "@pump-fun/pump-sdk";

await linkXPayout({
  mint: coinMint,
  xUserId: 44196397n,
  xPayAccountId: "xpay_acct_01J...",
  storageWallet: "8mkMh86Ji5byvxYwvwyzRDmCkxQijCiWEvMYhbrPnHbw",
});
```

## Security

- The storage wallet is the fee storage point. Its key controls accumulated
  fees until settlement.
- Settlement is performed only by `pumppay_settlement_authority`.
- Each payout is idempotent on its PumpPay payout ID.
- `PumpPayLink` is keyed by mint and X user ID. One coin links to one X Pay
  account at a time.
- Unlinking a coin stops future X Pay payouts for that coin.

## Summary

PumpPay routes Pump fees to X accounts, paid in X Pay. Fees are stored first
in a Solana wallet — the storage point — and then settled to the linked X Pay
account.

Development storage wallet:

```
8mkMh86Ji5byvxYwvwyzRDmCkxQijCiWEvMYhbrPnHbw
```