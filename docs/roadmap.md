---
id: roadmap
title: Roadmap
sidebar_label: "🗺️ Roadmap"
---

# Roadmap

> Honest implementation status across all Rayos repositories on **Stellar Testnet**.

---

## Live Stellar Testnet Deployment (v2.1)

| Artifact | Stellar Testnet Address / Hash | Explorer |
|---|---|---|
| **FactoryContract** | `CCO7K4BCHDU2U2VBTHA3WWICUAWWO76SNJMFSVFT2GDRWOZ2RRIMATH7` | [View Contract](https://stellar.expert/explorer/testnet/contract/CCO7K4BCHDU2U2VBTHA3WWICUAWWO76SNJMFSVFT2GDRWOZ2RRIMATH7) |
| **PolicyContract** | `CBF5XN5B6TZ4ZKWGOAZZMA3SZDE3BAY6Z35VZCMYG75XZ7DZ4XK36JYA` | [View Contract](https://stellar.expert/explorer/testnet/contract/CBF5XN5B6TZ4ZKWGOAZZMA3SZDE3BAY6Z35VZCMYG75XZ7DZ4XK36JYA) |
| **Wallet WASM Hash** | `025cbeb61a58a412866c2b526f298c7a77bcac2a80347878badc3aa14aed7d93` | [Upload Tx](https://stellar.expert/explorer/testnet/tx/e14566d475abcfb1c751d2a58023ded79d2099a1f2ecf5729dd19d32c3ffa702) |
| **Web Dashboard** | `https://rayos-web.vercel.app/` | Live App |

---

## Current Status (Testnet v2.1)

| Capability | Status | Repo(s) | Notes |
|---|---|---|---|
| Passkey wallet creation & deployment | ✅ Done | `wallet-contracts`, `wallet-sdk`, `relay-backend`, `web-dashboard` | `FactoryContract` atomically binds `PolicyContract` during `wallet.init` |
| Passkey-signed Soroban transfers (`__check_auth`) | ✅ Done | `wallet-contracts`, `wallet-sdk`, `relay-backend` | Real P-256 `secp256r1_verify` + UP/type assertion checks |
| On-chain spend limits | ✅ Done | `wallet-contracts`, `wallet-sdk`, `web-dashboard` | Enforced inside `__check_auth` via `PolicyContract::check_spend` |
| On-chain contract allow-list | ✅ Done | `wallet-contracts`, `wallet-sdk`, `web-dashboard` | Enforced inside `__check_auth` via `PolicyContract::check_allow_list` |
| Guardian management, threshold & timelock | ✅ Done | `wallet-contracts`, `wallet-sdk`, `web-dashboard` | Per-wallet isolated guardian registry, threshold, and timelock settings |
| Recovery lifecycle (`propose` / `approve` / `execute` / `cancel`) | ✅ Done | `wallet-contracts`, `wallet-sdk`, `relay-backend`, `web-dashboard` | Backed by on-chain `PolicyContract` queries & BullMQ timelock orchestration |
| Gasless fee sponsorship & `/api/health` | ✅ Done | `relay-backend` | Live fee-bump sponsorship + password-protected `/admin` telemetry API |
| Merchant checkout demo + 1-click onboarding | ✅ Done | `demo-app` | Single-page testnet wallet provisioning + CDP Playwright E2E coverage |
| Developer docs & broken-link CI gate | ✅ Done | `docs` | Docusaurus strict build (`onBrokenLinks: 'throw'`) |
| Session keys | 🚧 Partial | `wallet-contracts`, `relay-backend`, `web-dashboard` | Per-wallet session keys exist on-chain; UI currently records relay metadata (`Relay Records`) |
| Mobile app (iOS & Android) | 🧊 Frozen (Experimental / Alpha) | `mobile-app` | Deliberately frozen during Phases 1–3 testnet stabilization; SDK v0.3.0 parity is queued for a dedicated follow-up release |

---

## Mobile App Decision Gate

`mobile-app` currently targets pre-`0.3.0` SDK/contract interfaces and is explicitly marked **Experimental / Alpha (Frozen)** for the current testnet release milestone. Rather than diluting end-to-end verification across core web, SDK, relay, and Soroban contracts, `mobile-app` will be upgraded to `@rayos/wallet-sdk@0.3.0` and v2.1 contract parity in a dedicated post-release milestone.

---

## Near-Term (v1.0 — Mainnet Readiness)

Before deploying Rayos to Stellar Mainnet:

### 🔒 Security & Audits
- Independent security audit of `wallet-contracts` (`wallet`, `policy`, `factory`)
- Bug bounty / responsible disclosure dry run via `SECURITY.md`
- Relay sponsor key management & automated rotation procedures

### 📱 Client & SDK Parity
- Bring `mobile-app` up to `@rayos/wallet-sdk@0.3.0` and v2.1 `PolicyContract` parity
- Expose typed passkey-signed session-key helpers in `@rayos/wallet-sdk`
- Publish `@rayos/wallet-sdk@0.3.0`+ to npm from CI release workflow

### 🌐 Infrastructure
- Mainnet contract deployment gated by audited release tags
- Production relay and PostgreSQL/Redis HA deployment

---

## How Enforcement Evolved

Earlier prototypes checked policies off-chain or in separate preflight steps. In **v2.1**, `FactoryContract` atomically binds `PolicyContract` to every deployed `WalletContract`, and `WalletContract::__check_auth` directly enforces `PolicyContract::check_allow_list` and `PolicyContract::check_spend` on Soroban during transaction authorization—so even raw transactions bypassing the UI cannot exceed spend limits or invoke non-allow-listed contracts.

---

## Contributing

- Browse repositories under [Rayos-Org](https://github.com/Rayos-Org)
- Look for `good first issue` labels
- Follow the [Quickstart](./guides/quickstart.md) guide to run any component locally
