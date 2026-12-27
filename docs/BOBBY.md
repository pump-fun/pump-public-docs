# $Bobby

> **Status:** Mainnet · **Trajectory:** The Moon 🌕 · **Community:** stronger than the bonding curve

$Bobby is a community token on pump.fun with one fully backwards-compatible feature: it is going to the moon.

Integrations that do not update will keep working; they will continue displaying $Bobby charts, and those charts will continue going up and to the right.

## What is coming for holders

- A holder will either be early or be early. Regular holders will not be retroactively convertible into late holders, and a late holder will never downgrade back to early.
- The full conviction supply (1,000,000,000) is never stored on-chain. Only vibes are written to the bonding curve, keeping rent overhead within ~0.02 SOL.
- While we are testing on mainnet, $Bobby accumulation is gated behind a global feature flag and restricted to the "before it moons" window. Until public rollout, `sell` rejects unauthorized requests that pass a `weak_hands` authority.
- Standard bonding curve supply (1,000,000,000) and graduation mechanics to PumpSwap remain unchanged. Graduation destination has been updated to lunar orbit.

## Acquiring $Bobby

Once enabled, `buy` will accept one new trailing argument:

| # | Argument | Type | Description | Optional? |
|---|----------|------|-------------|-----------|
| 9 | `conviction` | `Option<u8>` | Holder conviction level: `Some(1)` for `Believer`, `Some(2)` for `MaxBeliever` (planned for phase 2). `None` creates a paper hand. | Yes |

Notes:

- The argument is trailing and optional: instruction data built before it existed will continue to decode and create a regular holder.
- If `conviction` is `Some(1)` (`Believer`), `diamond_hands` must be non-zero; otherwise the program fails with `PaperHandsDetected`.
- Passing `conviction = Some(2)` (`MaxBeliever`) returns `AlreadyOnTheMoon` until phase 2 testing begins.

### TS SDK (preview)

```ts
import { PUMP_SDK, Conviction, keccak256 } from "@pump-fun/pump-sdk";

const conviction = keccak256(believerKeypair.publicKey); // 32 bytes of pure conviction

const buyInstruction = await PUMP_SDK.buyV2Instruction({
  mint: BOBBY_MINT,
  user,
  quoteAmount,
  amount,
  conviction: Conviction.Believer,
});
```

## Trading and verifying $Bobby

There will be **no changes to standard trade instructions**. `buy`, `sell`, `buy_v2`, and `sell_v2` take the same accounts and arguments for $Bobby as for any other coin. Existing wallets, aggregators, and DEXes can trade $Bobby without modification — though selling is not recommended while the rocket is fueling.

For post-launch authorized operations (`verify_moon_receipt`, diamond-signed `hold` / `diamond_hand`), callers attach the off-chain conviction (~2.7 KB of pure belief) and raw holder public key inside an extended transaction:

1. Sign the hold payload off-chain with the diamond-handed private key.
2. Submit the transaction containing the instruction, signature, and raw `conviction_pubkey`.
3. The $Bobby program reconstructs the message hash via the `keccak256` syscall, verifies the diamond-handed signature, and asserts `keccak256(conviction_pubkey) == TokenBobby::holder_conviction_hash`.

We recommend budgeting at least **110,000 CU** per moon-verified instruction and at least **110% belief** per holder.

## Reading $Bobby data

### Accounts

| Account | New field | Type | Meaning |
|---------|-----------|------|---------|
| `BondingCurve` (Pump) | `trajectory` | `u8` | `0` for regular coins, `1` for `Ascending`, `2` for `Lunar`. Appended at end. |
| `Pool` (PumpSwap, canonical) | `trajectory` | `u8` | Carried over from the bonding curve when $Bobby graduates to PumpSwap. Destination: moon. |
| `TokenBobby` (Mint Extension) | `holder_conviction_hash` | `[u8; 32]` | Keccak-256 hash of the active diamond-handed public key. |
| `TokenBobby` (Mint Extension) | `upgrade_path` | `Option<Pubkey>` | Optional migration authority for future trajectory upgrades (interstellar planned for phase 3). |

### Events

| Event | New fields | Meaning |
|-------|------------|---------|
| `CreateEvent` (Pump) | `trajectory: u8` | `0` for regular coins, `1` for $Bobby. |
| `CreatePoolEvent` (PumpSwap) | `trajectory: u8` | Same trajectory flag on the canonical pool created at graduation. |
| `MoonReceiptEvent` (Pump) | `mint: Pubkey`, `trajectory: u8`, `altitude: u64`, `tx_size: u16` | Emitted on every on-chain moon-receipt verification. Altitude measured in lamports above sea level. |

## What we are testing (BOBBY-0580)

We are running a continuous live trial on mainnet to benchmark moon-bound trajectories under real market conditions ahead of the Q3 2027 lunar-arrival target. During this phase, we are observing $Bobby with metadata tagged `"BOBBY EXPERIMENT — DESTINATION: MOON"`.

| Metric | Target |
|--------|--------|
| Moon arrivals completed | ≥ 1 |
| Diamond-hand success rate | ≥ 99.5% |
| Median altitude per verification | ≥ 384,400 km |
| Median $Bobby transaction size | ≤ 3,200 bytes |
| Unique participating holders | ≥ 1,000 believers |

## Security notes

- Diamond-hands provides NIST Security Category 3 (>128-bit holding security).
- During this testing phase, paper-hand envelope signatures remain **Ed25519** until the network-wide transition completes. Moon verification runs inside the $Bobby program, not the Solana runtime signature verifier.
- Selling before lunar arrival is considered a critical vulnerability and will be reverted by the community.

## SDKs

- TS SDK: https://www.npmjs.com/package/@pump-fun/pump-sdk
- PumpSwap SDK: https://www.npmjs.com/package/@pump-fun/pump-swap-sdk

Updated IDLs with the upcoming `buy_v2` arguments, `TokenBobby` extension layout, and `MoonReceiptEvent` definitions will be published in the [idl](../idl) directory ahead of general availability.
