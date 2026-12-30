---
id: architecture-sdk
title: Wallet SDK
sidebar_label: "📦 Wallet SDK"
---

# Wallet SDK

> The TypeScript library that makes Rayos usable from any frontend app.

**Repository:** [`wallet-sdk`](https://github.com/Rayos-Org/wallet-sdk)  
**Package:** `@rayos/wallet-sdk`

---

## What Is It?

The `wallet-sdk` is a TypeScript npm package. Every frontend app (web dashboard, mobile app, demo app) installs it as a dependency. It is the **single abstraction layer** between apps and the underlying passkeys + smart contracts.

Without the SDK, a developer would need to:
- Understand WebAuthn API calls
- Build and sign Soroban XDR transactions manually
- Talk to the relay backend directly
- Handle session key caching

With the SDK, it's just:
```typescript
const receipt = await walletSdk.transfer({
  walletAddress,
  to,
  amount: 10_000_000n,
  credentialId,
});
```

---

## Module Structure

```mermaid
graph TD
    APP["App (web / mobile / demo)"] --> WS["WalletSdk class\nsrc/index.ts"]

    WS --> PM["Passkey Module\nsrc/passkey/"]
    WS --> CC["Contract Clients\nsrc/contracts/"]
    WS --> RC["Relay Client\nsrc/relay/"]
    WS --> SM["Session Manager\nsrc/session/"]

    PM --> WA["WebAuthn API\n(browser) or native adapter\n(mobile)"]
    CC --> GEN["Generated Bindings\nsrc/contracts/generated/"]
    RC --> RELAY["relay-backend API"]
```

| Module | File(s) | What It Does |
|---|---|---|
| **Passkey** | `src/passkey/` | Register and sign with WebAuthn credentials |
| **Contract Clients** | `src/contracts/` | High-level wrappers for wallet + policy contracts |
| **Relay Client** | `src/relay/client.ts` | Submit and sponsor transactions via the relay |
| **Session Manager** | `src/session/` | Create, cache, expire, and revoke session keys |

---

## Key Flows

### Wallet Creation

```mermaid
sequenceDiagram
    participant APP as App
    participant SDK as wallet-sdk
    participant WA as WebAuthn (Browser)
    participant RELAY as relay-backend
    participant STELLAR as Stellar Testnet

    APP->>SDK: createWallet(options)
    SDK->>WA: createCredential() — biometric prompt
    WA-->>SDK: PasskeyCredential
    SDK->>RELAY: sponsorTx() — request fee-bump
    RELAY-->>SDK: fee-bump XDR
    SDK->>RELAY: submitTx()
    RELAY->>STELLAR: Submit to network
    STELLAR-->>RELAY: transaction hash
    RELAY-->>SDK: {hash, status}
    SDK-->>APP: {address, credentialId}
```

### Transfer & Generic Passkey Invocations

```mermaid
sequenceDiagram
    participant APP as App
    participant SDK as wallet-sdk
    participant WA as WebAuthn
    participant RELAY as relay-backend

    APP->>SDK: transfer(params) or invokeWithPasskey(params)
    SDK->>WA: getAssertion() — biometric prompt
    WA-->>SDK: signedXdr
    SDK->>RELAY: submitTransaction(signedXdr)
    RELAY-->>SDK: SubmitTransactionResponse
    SDK-->>APP: SubmitTransactionResponse
```

---

## The PasskeyProvider Interface

This is the SDK's seam for cross-platform compatibility.

The SDK defines:
```typescript
interface PasskeyProvider {
  createCredential(options: PasskeyRegistrationOptions): Promise<PasskeyCredential>;
  getAssertion(options: PasskeyAssertionOptions): Promise<PasskeyAssertion>;
}
```

- **Web browsers** use `@simplewebauthn/browser` — the default, works out of the box
- **Mobile apps** inject `native/passkey-adapter.ts` — uses `react-native-passkeys` for native biometrics (`mobile-app` upgrade to v0.3.0 is queued separately)

---

## Generated Bindings — Never Edit These!

The `src/contracts/generated/` folder contains auto-generated TypeScript type bindings for all three Soroban contracts. They are produced by:

```bash
bash scripts/regenerate-bindings.sh
# Runs: stellar contract bindings typescript against deployed WASMs
```

> **Rule:** Never hand-edit files in `src/contracts/generated/`. They are regenerated when contracts change. Any manual edits will be overwritten.

---

## Session Keys

On-chain `PolicyContract` supports per-wallet scoped `SessionKey` entries (`add_session_key` / `revoke_session_key`), while client apps currently use relay-backed session metadata records (`/api/sessions`). Typed passkey-signed on-chain session-key helpers in `WalletSdk` are planned for a future SDK release.

---

## Error Hierarchy

```
Error
└── SdkError (code: string, contractCode?: number)
    ├── WalletError
    │   ├── UNAUTHORIZED
    │   └── INVALID_SIGNATURE
    └── PolicyError
        ├── SPEND_LIMIT_EXCEEDED
        └── INVALID_SESSION
```

All errors carry a typed `code` string so you can handle them predictably:
```typescript
try {
  await walletSdk.transfer(params);
} catch (err) {
  if (err instanceof PolicyError && err.code === 'SPEND_LIMIT_EXCEEDED') {
    showToast('You have hit your spending limit for this window.');
  }
}
```

---

## Further Reading

- [`wallet-sdk` repository](https://github.com/Rayos-Org/wallet-sdk)
- [Integrating the SDK guide](../guides/integrating-the-sdk.md)
