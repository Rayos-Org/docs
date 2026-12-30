---
id: quickstart
title: Quickstart
sidebar_label: "🚀 Quickstart"
---

# Quickstart

> Get the Rayos stack running locally on Stellar Testnet in minutes.

---

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| **Node.js** | `>= 22.13` (LTS `24.x` used in CI) | [nodejs.org](https://nodejs.org/) |
| **pnpm** | `11.x` (`packageManager` field) | `corepack enable` |
| **Rust** | Latest stable + `wasm32v1-none` | [rustup.rs](https://rustup.rs/) |
| **Docker** | Latest (Postgres + Redis for relay) | [docker.com](https://www.docker.com/) |

---

## Step 1 — Start the Relay Backend

```bash
git clone https://github.com/Rayos-Org/relay-backend.git
cd relay-backend
pnpm install
cp .env.example .env

# Start PostgreSQL + Redis
docker compose up -d

# Push database schema
pnpm db:push

# Start API server (http://localhost:3001/api)
pnpm start:dev
```

- Health check: `GET http://localhost:3001/api/health`
- Swagger UI: `http://localhost:3001/api/docs`

---

## Step 2 — Start the Web Dashboard

```bash
git clone https://github.com/Rayos-Org/web-dashboard.git
cd web-dashboard
pnpm install
cp .env.local.example .env.local
```

Configure `.env.local` (or `.env`) with v2.1 Stellar Testnet contracts:

```env
NEXT_PUBLIC_RELAY_BACKEND_URL=http://localhost:3001/api
NEXT_PUBLIC_WEBAUTHN_RP_ID=localhost
NEXT_PUBLIC_FACTORY_CONTRACT_ID=CCO7K4BCHDU2U2VBTHA3WWICUAWWO76SNJMFSVFT2GDRWOZ2RRIMATH7
NEXT_PUBLIC_POLICY_CONTRACT_ID=CBF5XN5B6TZ4ZKWGOAZZMA3SZDE3BAY6Z35VZCMYG75XZ7DZ4XK36JYA
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
NEXT_PUBLIC_STELLAR_NETWORK_PASSPHRASE="Test SDF Network ; September 2015"
SESSION_SECRET=replace-with-a-random-secret-at-least-32-chars
```

Then start the dashboard:

```bash
pnpm dev
# -> http://localhost:3000
```

> Or try the hosted testnet deployment directly at **[rayos-web.vercel.app](https://rayos-web.vercel.app/)**.

---

## Step 3 — Create, Fund & Enforce Policies

1. Open `/create` and register a passkey — `FactoryContract` deploys your wallet bound to `PolicyContract`.
2. On `/wallet`, click **Get testnet XLM** to fund your contract from the relay sponsor account.
3. On `/policies`, set a **Spend Limit** (e.g. `3 XLM`) or configure a **Contract Allow-List**.
4. Send XLM under the cap (`QuickSend` succeeds on-chain), then try sending above the cap (`__check_auth` rejects the transaction on-chain and shows a policy error alert).
5. On `/guardians`, register guardian addresses (`G...` or `C...`), configure recovery threshold and timelock, and test recovery flows at `/recover`.

---

## Running the Demo Checkout App

```bash
git clone https://github.com/Rayos-Org/demo-app.git
cd demo-app
npm ci
cp .env.example .env.local
npm run dev
# -> http://localhost:3000
```

Choose any product at `/shop` and use **Create & Fund Testnet Passkey Wallet** directly inside `/checkout/[itemId]` if you don't already have a wallet passkey on your device.

---

## Running Test Suites

```bash
# Wallet Contracts (Rust / Soroban)
cd wallet-contracts && cargo wasm-build && cargo clippy --all-targets -- -D warnings && cargo test --workspace

# Wallet SDK
cd wallet-sdk && pnpm tsc --noEmit && pnpm lint && pnpm test && pnpm build

# Relay Backend
cd relay-backend && pnpm build && pnpm lint && pnpm test && pnpm run test:e2e

# Web Dashboard
cd web-dashboard && pnpm tsc --noEmit && pnpm lint && pnpm test --run && pnpm build && pnpm test:e2e --project=chromium

# Demo App
cd demo-app && npx tsc --noEmit && npm run lint && npm run build && npx playwright test --project=chromium
```
