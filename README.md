# Mixoor

Mixoor is a non-custodial private transfer protocol built on Groth16 zero-knowledge proofs. You deposit into a shared pool and withdraw to any wallet; the proof shows that you made a deposit without revealing which one, so the receiving wallet has no on-chain link to the depositing one.

Mixoor is live on Solana, Sui, Ethereum, BNB Chain, Base, Robinhood Chain, HyperEVM, Monad and Arc. App: [mixoor.fun](https://mixoor.fun) · Docs: [mixoor.gitbook.io](https://mixoor.gitbook.io/mixoor)

## What this repository contains

This repository holds the **first Mixoor Solana program** and its clients:

| Path | Contents |
|---|---|
| [`program/`](./program) | Anchor program `mixEcfx7w47hvRwb9Nj7UeSQkCz6vZMbRHixMyYMLMb` |
| [`circuits/`](./circuits) | Circom withdrawal circuit and its Groth16 verification key |
| [`clients/js/`](./clients/js) | TypeScript client, published as [`@smithii_io/mixoor`](https://www.npmjs.com/package/@smithii_io/mixoor) |
| [`clients/rust/`](./clients/rust) | Rust client, published as [`smithii-mixoor-client`](https://crates.io/crates/smithii-mixoor-client) |

This is the program [Inversive Labs audited](https://mixoor.gitbook.io/mixoor/about/audits/inversive-labs) in February 2026; this code includes the fixes for its findings. mixoor.fun now uses a newer Solana program, `mixpxDk31h3jFV8t42vfmRqwq7sESDMrtsKQeyrjRmL`, which is developed in a separate repository and is not covered by that audit.

## How the program works

1. **Deposit.** The depositor generates a secret and a nullifier locally and computes a Poseidon commitment over them, the amount and the pool. The program moves the funds into the pool's vault PDA and emits the commitment as an event.
2. **Merkle tree.** Commitments are leaves of a depth-20 Poseidon Merkle tree. The program keeps a ring buffer of recent roots, so a proof made against a slightly older root still verifies.
3. **Withdrawal.** A Groth16 proof shows knowledge of the secret behind some leaf of the tree. Its public inputs are the root, the nullifier hash, the recipient, the relayer, the fee, the refund and the pool. The program checks the proof, checks that the root is in its history and that the nullifier is unused, records the nullifier and pays the recipient.
4. **Fees.** A 0.15% protocol fee is taken on withdrawal. The minimum deposit is 0.05 SOL.

## Development

Requirements: Node.js with pnpm, Rust and the Solana CLI version pinned in [`Cargo.toml`](./Cargo.toml) (`pnpm solana:check` verifies it).

```sh
pnpm install

pnpm programs:build      # build the program
pnpm programs:test       # run the program tests
pnpm programs:lint       # clippy
pnpm programs:format     # rustfmt

pnpm generate            # regenerate the IDL and the JS/Rust clients

pnpm validator:start     # local validator (validator:restart, validator:stop)
```

## Security

Please report vulnerabilities privately through a [GitHub security advisory](https://github.com/SmithiiDev/mixoor/security/advisories), by email to info@smithii.io, or to the admins on [Telegram](https://t.me/+WeK0Zed7210wNTdk). Critical reports are acknowledged within 48 hours. More on audits and the upgrade authority: [mixoor.fun/security](https://mixoor.fun/security).

## Links

- App: [mixoor.fun](https://mixoor.fun)
- How it works: [mixoor.fun/how-it-works](https://mixoor.fun/how-it-works)
- Fees and supported chains: [mixoor.fun/fees](https://mixoor.fun/fees)
- Documentation: [mixoor.gitbook.io/mixoor](https://mixoor.gitbook.io/mixoor)
- X: [@Mixoordotfun](https://x.com/Mixoordotfun)

## License

[Apache 2.0](./LICENSE)

## Disclaimer

This software is provided "as is" without warranty of any kind, express or implied. The authors and contributors assume no liability for any damages, losses, or legal consequences arising from the use or misuse of this software. Users are solely responsible for ensuring their use complies with all applicable laws and regulations.
