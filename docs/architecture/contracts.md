---
id: architecture-contracts
title: Smart Contracts
sidebar_label: "🔗 Smart Contracts"
---

# Smart Contracts

> The on-chain heart of Rayos — three Soroban contracts written in Rust.

**Repository:** [`wallet-contracts`](https://github.com/Rayos-Org/wallet-contracts)

---

## Contract Architecture (v2.1)

Rayos separates identity, rules, and deployment into three Soroban contracts:

```
FactoryContract  = Deterministic deployer (stores Wallet WASM hash + shared PolicyContract)
WalletContract   = Smart account (`__check_auth` WebAuthn verification + policy delegation)
PolicyContract   = Per-wallet isolated policy engine (spend limits, allow-lists, guardians, recovery)
```

---

## Deployed Testnet Contracts (v2.1)

| Contract / Artifact | Stellar Testnet Address / Hash |
|---|---|
| **FactoryContract** | `CCO7K4BCHDU2U2VBTHA3WWICUAWWO76SNJMFSVFT2GDRWOZ2RRIMATH7` |
| **PolicyContract** | `CBF5XN5B6TZ4ZKWGOAZZMA3SZDE3BAY6Z35VZCMYG75XZ7DZ4XK36JYA` |
| **Wallet WASM Hash** | `025cbeb61a58a412866c2b526f298c7a77bcac2a80347878badc3aa14aed7d93` |

---

## How Initialization & Policy Binding Work

1. `FactoryContract::init(wasm_hash, policy)` locks the wallet WASM hash and optional bound `PolicyContract` address (guarded by `AlreadyInitialized`).
2. `FactoryContract::deploy_wallet(salt, credential_id, public_key)` deploys a deterministic contract address and **atomically invokes** `WalletContract::init(credential_id, public_key, policy)` in the same deployment call.
3. Because `policy` is bound on deploy, every user wallet immediately enforces on-chain spend limits and allow-lists without requiring a separate post-deploy configuration transaction.

---

## How `WalletContract::__check_auth` Works

When Soroban validates any transaction signed by a Rayos smart wallet:

```mermaid
flowchart TD
    A["Soroban Host invokes __check_auth(payload, sig, auth_contexts)"] --> B
    B["Validate signature map (credential_id, authenticator_data, client_data_json, sig)"] --> C
    C["Check UP flag + webauthn.get type + challenge match"] --> D
    D["Look up 65-byte SEC1 P-256 key & secp256r1_verify"] --> E
    E{"PolicyContract bound?"}
    E -- Yes --> F["For each AuthContext: check_allow_list + check_spend"]
    E -- No --> G["Approved"]
    F --> G
```

Specifically, `__check_auth`:
- Validates P-256 public key format (`65` bytes, `0x04` uncompressed prefix) and WebAuthn client/authenticator fields
- Allows direct self-management calls (wallet self-calls and calls targeting the bound `PolicyContract`) while auditing external contract invocations
- Calls `PolicyContract::check_allow_list(wallet, target)` and `PolicyContract::check_spend(wallet, token, amount)` on token `transfer`, `approve` (non-zero), `transfer_from`, and `burn`

---

## Per-Wallet Isolated Storage Layout

Every storage key in `PolicyContract` is scoped by the wallet `Address`, isolating state across all wallets sharing the deployed `PolicyContract`:

### `WalletContract` (Instance Storage)
| Key | Type | Description |
|---|---|---|
| `Signers` | `Map<Bytes, Bytes>` | `credential_id -> uncompressed SEC1 P-256 public key` |
| `PolicyAddress` | `Address` | Active `PolicyContract` authorized to invoke `recover_signer` |

### `PolicyContract` (Persistent Storage)
| Key | Description |
|---|---|
| `SpendLimit(wallet, token)` | Rolling cap (`amount`, `window_secs`, `current_accumulated`, `current_window_start`) |
| `AllowListEnabled(wallet)` | Per-wallet enforcement toggle |
| `AllowList(wallet, target)` | Per-wallet approved target contract flag |
| `Guardian(wallet, guardian)` | Guardian membership (`max 10` guardians per wallet) |
| `GuardianList(wallet)` | Enumerable guardian list returned by `get_guardians(wallet)` |
| `RecoveryThreshold(wallet)` | Required guardian approvals (`1..guardian_count`) |
| `RecoveryTimelock(wallet)` | Delay in seconds (`60..2_592_000`) |
| `RecoveryProposal(wallet, id)` | Proposal state, votes (`Vec<Address>` verified against active guardians), and timelock |
| `SessionKey(wallet, key)` | Scoped temporary session record with expiry |

---

## Guardian Recovery Invariants

- Every policy setter (`set_spend_limit`, `remove_spend_limit`, `set_allow_list_enabled`, `set_allow_list`, `add_guardian`, `remove_guardian`, `set_recovery_threshold`, `set_recovery_timelock`, `cancel_recovery`) calls **`wallet.require_auth()`**, so only the wallet's own passkey can mutate rules.
- `check_spend` also calls `wallet.require_auth()`, blocking any third party from consuming a wallet's allowance.
- `propose_recovery` and `approve_recovery` require `guardian.require_auth()` from an active guardian registered for that specific `wallet`.
- `execute_recovery` validates both active guardian approval count (`>= threshold`) and elapsed timelock (`ledger.timestamp >= proposal.created_at + timelock`) before invoking `wallet.recover_signer`.

---

## Build & Verification

```bash
cargo fmt --all --check
cargo wasm-build
cargo clippy --all-targets -- -D warnings
cargo test --workspace
```
