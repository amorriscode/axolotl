# Axolotl conformance

Generated 2026-12-21. 0 passing, 50 failing, 0 unsupported. **Pass rate 0%** (0/50).

Programs are compiled to Anchor Rust, built with Anchor 1.2.2 / Agave 4.1.2, and executed in [LiteSVM](https://www.litesvm.com/) 1.6.1.

| Group | Feature | Status | Detail |
| --- | --- | --- | --- |
| Examples | Counter init, has_one, and checked add | fail | examples/counter |
| Examples | Signer and custom error constraints | fail | examples/counter |
| Tokens | SPL Token transfer_checked, including a PDA signer | fail | examples/token-vault |
| Tokens | token::authority rejects the wrong destination | fail | examples/token-vault |
| PDAs | PDA seeds, stored bump, bytes32, and events | fail | examples/pda-profile |
| CPI | CPI into another Anchor program | fail | examples/cpi |
| Accounts | init, payer, rent exemption, program ownership | fail | conformance |
| Accounts | close returns lamports | fail | conformance |
| Language | if / else | fail | conformance |
| Language | Bounded for loop | fail | conformance |
| CPI | System program transfer | fail | conformance |
| Types | u8, u16, u32, u64, i64, bool, bytes32 | fail | conformance |
| Sysvars | Clock sysvar | fail | conformance |
| Sysvars | Rent sysvar minimum_balance | fail | conformance |
| Types | String arguments, require, and log | fail | conformance |
| Types | Pubkey instruction arguments | fail | conformance |
| Events | Anchor events in transaction logs | fail | conformance |
| PDAs | Seeds from constants, args, and account keys | fail | conformance |
| Language | continue inside for runs the increment | fail | Ten iterations, skip one, counter ends at 9. |
| IDL | Anchor IDL discriminators, events, and error codes | fail | packages/compiler |
| Language | while loops and scalar helper functions | fail | conformance |
| Language | continue | fail | conformance |
| Language | break | fail | conformance |
| Accounts | Optional accounts | fail | Absent accounts are the program id. present() guards the body. |
| Accounts | Remaining accounts | fail | conformance |
| Types | Nested structs, Str, Vec, and unit enums | fail | conformance |
| Accounts | realloc | fail | conformance |
| Sysvars | EpochSchedule and the instructions sysvar | fail | conformance |
| Tokens | Associated token account creation inside the program | fail | conformance |
| Events | emit_cpi self-CPI events | fail | Decoded from the inner instruction. Anchor 1.2 does not sol_log_data these. |
| CPI | CPI return data | fail | conformance |
| CPI | Multiple PDA signers in one CPI | fail | conformance |
| Types | u128 account fields | fail | conformance |
| Language | Checked division | fail | conformance |
| Accounts | has_one constraint failure | fail | conformance |
| Language | Checked addition overflow | fail | conformance |
| PDAs | PDA seeds constraint failure | fail | conformance |
| Accounts | owner constraint | fail | conformance |
| Accounts | address constraint | fail | conformance |
| Accounts | constraint expressions | fail | conformance |
| PDAs | seeds::program | fail | PDA derived under the echo program. |
| Types | Option and unsized Vec instruction arguments | fail | conformance |
| Language | switch on unit enums | fail | conformance |
| Types | Data-carrying enums and match | fail | Discriminated unions lower to Anchor enums with fields. |
| Runtime | ed25519 precompile via the instructions sysvar | fail | Indexes other than this instruction do not count, even when the bytes are present. |
| Runtime | secp256k1 precompile via the instructions sysvar | fail | conformance |
| Accounts | executable constraint | fail | conformance |
| Tokens | token::mint and token::authority | fail | conformance |
| Tokens | associated_token mint and authority | fail | conformance |
| Accounts | zero constraint | fail | The client creates the account. The program writes the discriminator. |

## How to reproduce

```sh
npm install
npm test
CARGO_TARGET_DIR=$PWD/.anchor-target npm run build:programs
npm run conformance
```

Failing rows are bugs. The language is defined in docs/language.md. This table is a regression list.

## Not on this scoreboard

Direct sBPF emission is not an Anchor feature, so it is not a row. Anchor compiles Rust; the Agave toolchain emits the sBPF program and the IDL. Axolotl does the same after lowering TypeScript to that Rust. A second backend that called syscalls itself would be a different compiler, and it would have to be rewritten whenever Agave changes the syscall surface. That choice is the architecture in the README, not a missing Solana feature.
