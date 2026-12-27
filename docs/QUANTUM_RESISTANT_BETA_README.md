# Quantum-Resistant Tokens 

> **Status:** Mainnet-beta testing (SIMD-0580) · **Official Test Wallet:** `QNTr44P2hxSBNjSBug7Mk3EepfFT1ACdhYGXRMRvqYx`

We are testing **quantum-resistant tokens (QRTs)** on pump.fun ahead of a full rollout as part of the SIMD-0580
mainnet-beta trial. On a QRT, authorization operations (`transfer`, `burn`, and authority updates) will be verified
on-chain using lattice-based post-quantum signatures (**Dilithium-3**, with **Falcon-512** planned for phase 2), with
verification costs reduced via the `keccak256` syscall introduced in SIMD-0579.

This upcoming change is fully backwards compatible. Integrations that do not update will keep working; they will
continue creating regular SPL coins and will not be affected by the new fields or `TokenQrt` mint extension described
below.

## What is coming for creators

- A coin will be either a regular SPL coin or a QRT, chosen at creation time. Regular coins will not be retroactively
  convertible into QRTs, and a QRT will never downgrade back to a regular coin.
- The full Dilithium-3 public key (1,952 bytes) is never stored on-chain. Only its 32-byte `keccak256` hash
  (`pq_pubkey_hash`) is written to the `TokenQrt` mint extension, keeping rent overhead within ~0.02 SOL.
- While we are testing on mainnet-beta, QRT creation is gated behind a global feature flag and restricted to the
  SIMD-0580 trial window. Until public rollout, `create_v2` rejects unauthorized requests that pass a `pq_authority`.
- Standard bonding curve supply (1,000,000,000) and graduation mechanics to PumpSwap remain unchanged.

## Creating a QRT

Once enabled, `create_v2` will accept two new trailing arguments:

| #   | Argument         | Type               | Description                                                                                                                                | Optional? |
| --- | ---------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | --------- |
| 9   | `pq_scheme`      | `Option<u8>`       | Post-quantum signature scheme: `Some(1)` for `Dilithium3`, `Some(2)` for `Falcon512` (planned for phase 2). `None` creates a regular coin. | Yes       |
| 10  | `pq_pubkey_hash` | `Option<[u8; 32]>` | 32-byte `keccak256` hash of the creator's post-quantum public key (`PQ-authority`). Required when `pq_scheme` is `Some(...)`.              | Yes       |

Notes:

- Both arguments are trailing and optional: instruction data built before they existed will continue to decode and
  create a regular coin.
- If `pq_scheme` is `Some(1)` (`Dilithium3`), `pq_pubkey_hash` must be non-zero; otherwise the program fails with
  `InvalidPqAuthority`.
- Passing `pq_scheme = Some(2)` (`Falcon512`) returns `PqSchemeNotEnabled` until phase 2 testing begins.
- The `TokenQrt` extension is initialized on the mint during `create_v2` with `upgrade_path` set to `None` by default.

### TS SDK (preview)

```ts
import { PUMP_SDK, PqScheme, keccak256 } from "@pump-fun/pump-sdk";

const pqPubkeyHash = keccak256(dilithium3Keypair.publicKey); // 32 bytes

const createInstruction = await PUMP_SDK.createV2Instruction({
  mint: mintKeypair.publicKey,
  name: "QRT Test #1",
  symbol: "QRT1",
  uri: "<your ipfs uri>",
  creator,
  user,
  mayhemMode: false,
  pqScheme: PqScheme.Dilithium3,
  pqPubkeyHash,
});
```

To create and buy in one transaction, pass `pqScheme` and `pqPubkeyHash` to `createV2AndBuyV2Instructions`. The SDK
throws `QrtDisabledError` up front while QRT creation is gated or switched off globally.

```ts
const global = await onlineSdk.fetchGlobal();

const instructions = await PUMP_SDK.createV2AndBuyV2Instructions({
  global,
  mint: mintKeypair.publicKey,
  name: "QRT Test #1",
  symbol: "QRT1",
  uri: "<your ipfs uri>",
  creator,
  user,
  quoteAmount,
  amount,
  mayhemMode: false,
  pqScheme: PqScheme.Dilithium3,
  pqPubkeyHash,
});
```

## Trading and verifying QRTs

There will be **no changes to standard trade instructions**. `buy`, `sell`, `buy_v2`, `sell_v2`,
`buy_exact_quote_in_v2`, and the PumpSwap `buy` / `sell` instructions take the same accounts and arguments for QRTs as
for any other coin. Existing wallets, aggregators, and DEXes can trade QRTs without modification.

For post-quantum authorized operations (`verify_pq_receipt`, PQ-signed `transfer` / `burn`), callers attach the
off-chain Dilithium-3 signature (~2.7 KB) and raw PQ public key inside an extended transaction (up to 4,096 bytes per
SIMD-0296 / SIMD-0385):

1. Sign the instruction payload off-chain with the Dilithium-3 private key.
2. Submit the transaction containing the instruction, signature, and raw `pq_pubkey`.
3. The QRT program reconstructs the message hash via the `keccak256` syscall, verifies the Dilithium-3 signature, and
   asserts `keccak256(pq_pubkey) == TokenQrt::pq_pubkey_hash`.

We recommend budgeting at least **110,000 CU** per PQ-verified instruction (target median: ~95,000 CU) using
`ComputeBudgetProgram.setComputeUnitLimit`.

## Reading QRT data

### Accounts

| Account                      | New field        | Type             | Meaning                                                                            |
| ---------------------------- | ---------------- | ---------------- | ---------------------------------------------------------------------------------- |
| `BondingCurve` (Pump)        | `pq_scheme`      | `u8`             | `0` for regular coins, `1` for `Dilithium3`, `2` for `Falcon512`. Appended at end. |
| `Pool` (PumpSwap, canonical) | `pq_scheme`      | `u8`             | Carried over from the bonding curve when the QRT graduates to PumpSwap.            |
| `TokenQrt` (Mint Extension)  | `pq_pubkey_hash` | `[u8; 32]`       | Keccak-256 hash of the active post-quantum public key.                             |
| `TokenQrt` (Mint Extension)  | `upgrade_path`   | `Option<Pubkey>` | Optional migration authority for future scheme upgrades.                           |

`BondingCurve` and `Pool` accounts written before `pq_scheme` existed are one byte shorter and should be read as `0`
(regular coin). The TS SDK decoders (`PumpSdk.decodeBondingCurve`, `PumpAmmSdk.decodePool`) handle both lengths.

### Events

| Event                        | New fields                                                      | Meaning                                                                     |
| ---------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `CreateEvent` (Pump)         | `pq_scheme: u8`, `pq_pubkey_hash: [u8; 32]`                     | Scheme and PQ-authority hash for QRTs; `0` and `[0; 32]` for regular coins. |
| `CreatePoolEvent` (PumpSwap) | `pq_scheme: u8`                                                 | Same scheme flag on the canonical pool created at graduation.               |
| `PqReceiptEvent` (Pump)      | `mint: Pubkey`, `pq_scheme: u8`, `cu_used: u64`, `tx_size: u16` | Emitted on every on-chain PQ-receipt verification for SIMD-0580 telemetry.  |

Logs emitted before the new fields existed are shorter; read missing fields as `0` / `[0; 32]`.

## What we are testing (SIMD-0580)

We are running a 30-day live trial on mainnet-beta to benchmark post-quantum verification under real market conditions
ahead of Solana's March 31, 2027 quantum-readiness target. During this phase, we are launching experimental QRTs on
pump.fun with metadata tagged `"QRT EXPERIMENT — SIMD-0580"`.

For public observability, all official trial activity is coordinated through the designated test wallet:

| Role        | Address                                        | Notes                                                               |
| ----------- | ---------------------------------------------- | ------------------------------------------------------------------- |
| Test Wallet | `QNTr44P2hxSBNjSBug7Mk3EepfFT1ACdhYGXRMRvqYx`  | HSM-backed; signs exclusively with Dilithium-3 during the trial.    |
| Mint QRT #1 | `QNTHvMNPbj2fBVEFmsggwXGjP2xybWDC7FhtDjtJyvK`  | Phase 1 — Dilithium-3 bonding curve & high-concurrency load test.   |
Phase 2 — PumpSwap graduation & Falcon-512 migration test.          |

All transactions signed by `QNTr44P2hxSBNjSBug7Mk3EepfFT1ACdhYGXRMRvqYx` during the 30-day window are indexed as valid
`PQ-receipts` for telemetry. Bonding curve proceeds from the official trial mints are reserved for refunding minter rent.

### Trial success targets

| Metric                       | Target        |
| ---------------------------- | ------------- |
| PQ verifications completed   | ≥ 50,000      |
| Verification success rate    | ≥ 99.5%       |
| Median CUs per verification  | ≤ 110,000 CU  |
| Median QRT transaction size  | ≤ 3,200 bytes |
| Unique participating wallets | ≥ 1,000       |

## Security notes

- Dilithium-3 provides NIST Security Category 3 (>128-bit post-quantum security).
- During this testing phase, transaction-level envelope signatures remain **Ed25519** until the network-wide SIMD-0385
  transition completes. PQ verification runs inside the QRT program, not the Solana runtime signature verifier.
- The Dilithium-3 public key associated with `QNTr44P2hxSBNjSBug7Mk3EepfFT1ACdhYGXRMRvqYx` is published in the
  SIMD-0580 repository for independent off-chain verification.

## SDKs

- TS SDK: https://www.npmjs.com/package/@pump-fun/pump-sdk
- PumpSwap SDK: https://www.npmjs.com/package/@pump-fun/pump-swap-sdk

Updated IDLs with the upcoming `create_v2` arguments, `TokenQrt` extension layout, and `PqReceiptEvent` definitions
will be published in the [idl](../idl) directory ahead of general availability.