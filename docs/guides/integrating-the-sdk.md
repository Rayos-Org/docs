---
id: integrating-the-sdk
title: Integrating the SDK
sidebar_label: "🔧 Integrating the SDK"
---

# Integrating the SDK

> Embed passkey-powered Soroban smart wallets into your app with `@rayos/wallet-sdk`.

---

## Installation

```bash
npm install @rayos/wallet-sdk
# or
pnpm add @rayos/wallet-sdk
```

---

## Initialize the SDK

Create a singleton instance in `lib/sdk-client.ts`:

```typescript
import { WalletSdk } from '@rayos/wallet-sdk';

export const walletSdk = new WalletSdk({
  networkPassphrase:
    process.env.NEXT_PUBLIC_STELLAR_NETWORK_PASSPHRASE ?? 'Test SDF Network ; September 2015',
  rpcUrl:
    process.env.NEXT_PUBLIC_SOROBAN_RPC_URL ?? 'https://soroban-testnet.stellar.org',
  relayUrl: process.env.NEXT_PUBLIC_RELAY_URL!, // e.g. '/api' or 'https://.../api'
  factoryContractId:
    process.env.NEXT_PUBLIC_FACTORY_CONTRACT_ID ??
    'CCO7K4BCHDU2U2VBTHA3WWICUAWWO76SNJMFSVFT2GDRWOZ2RRIMATH7',
  policyContractId:
    process.env.NEXT_PUBLIC_POLICY_CONTRACT_ID ??
    'CBF5XN5B6TZ4ZKWGOAZZMA3SZDE3BAY6Z35VZCMYG75XZ7DZ4XK36JYA',
  rpId: typeof window !== 'undefined' ? window.location.hostname : undefined,
});
```

---

## Create a Wallet

Passkey creation has two clear phases (`createWallet` combines both):

```typescript
// 1. Fetch WebAuthn registration options from relay POST /api/webauthn/register/options
const credential = await walletSdk.registerPasskey(registrationOptions);

// 2. Verify attestation via POST /api/webauthn/register/verify, then deploy via relay
const salt = crypto.getRandomValues(new Uint8Array(32));
const { address, txHash } = await walletSdk.deployWallet(credential, salt);

console.log('Deployed wallet contract:', address, txHash);
```

Your browser prompts for biometrics (Face ID, Touch ID, Windows Hello, or security key). The private key stays inside the device hardware enclave.

---

## Sign In (Returning User)

```typescript
// Request challenge from POST /api/webauthn/assert/options
const assertion = await walletSdk.getAssertion({
  challenge: options.challenge,
  rpId: window.location.hostname,
});

// Verify assertion with POST /api/webauthn/assert/verify and resolve wallet via GET /api/wallets/:credentialId
```

---

## Read On-Chain State & Fund on Testnet

```typescript
// Native balance (bigint stroops) + signers + existence flag
const state = await walletSdk.getWalletState(walletAddress);
const balance = await walletSdk.getBalance(walletAddress);

// Testnet faucet via relay
const faucet = await walletSdk.requestFaucet(walletAddress);
```

---

## Send a Passkey-Signed Transfer

`transfer` builds the Soroban SAC transfer invocation, simulates auth entries, triggers the device passkey prompt, and submits the signed transaction to the relay for fee sponsorship:

```typescript
const receipt = await walletSdk.transfer({
  walletAddress,
  to: recipientAddress,
  amount: 10_000_000n, // 1 XLM in stroops (bigint)
  credentialId,
});

console.log('Transaction hash:', receipt.txHash, receipt.status);
```

---

## Spend Limits, Allow-Lists, and Guardians

All policy mutations are signed by the wallet's own passkey via `invokeWithPasskey` and enforced on-chain by `PolicyContract`:

```typescript
// Set a rolling 100 XLM limit over 24 hours (86400s)
await walletSdk.setSpendLimit({
  walletAddress,
  tokenAddress: 'CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC', // Native XLM SAC
  amount: 1_000_000_000n,
  windowSecs: 86_400n,
  credentialId,
});

// Read limit & guardians directly from Soroban RPC
const limit = await walletSdk.getSpendLimit(walletAddress, tokenAddress);
const guardians = await walletSdk.getGuardians(walletAddress);

// Add a guardian and configure 1-of-1 recovery threshold
await walletSdk.addGuardian({
  walletAddress,
  guardianAddress,
  credentialId,
});
await walletSdk.setRecoveryThreshold({
  walletAddress,
  threshold: 1,
  credentialId,
});
```

---

## Error Handling

Contract simulation and auth errors map to typed `PolicyError` and `WalletError` classes:

```typescript
import { PolicyError, WalletError, SdkError } from '@rayos/wallet-sdk';

try {
  await walletSdk.transfer(params);
} catch (err) {
  if (err instanceof PolicyError || err instanceof WalletError || err instanceof SdkError) {
    switch (err.code) {
      case 'SPEND_LIMIT_EXCEEDED':
      case 'POLICY_CALL_FAILED':
      case 'AUTH_REJECTED':
        console.error('Blocked by spend limit or allow-list:', err.message);
        break;
      case 'NOT_ALLOW_LISTED':
        console.error('Target contract is not allow-listed.');
        break;
      case 'TIMELOCK_NOT_EXPIRED':
        console.error('Recovery timelock is still active.');
        break;
      default:
        console.error(err.code, err.message);
    }
  }
}
```

---

## Custom `PasskeyProvider` (React Native / Hardware Adapters)

Non-browser runtimes can inject a custom `PasskeyProvider`:

```typescript
const walletSdk = new WalletSdk({
  ...config,
  passkeyProvider: {
    createCredential: async (options) => nativeCreateCredential(options),
    getAssertion: async (options) => nativeGetAssertion(options),
  },
});
```

---

## Environment Variables (Stellar Testnet v2.1)

| Variable | Value (Testnet v2.1) |
|---|---|
| `NEXT_PUBLIC_STELLAR_NETWORK_PASSPHRASE` | `Test SDF Network ; September 2015` |
| `NEXT_PUBLIC_SOROBAN_RPC_URL` | `https://soroban-testnet.stellar.org` |
| `NEXT_PUBLIC_FACTORY_CONTRACT_ID` | `CCO7K4BCHDU2U2VBTHA3WWICUAWWO76SNJMFSVFT2GDRWOZ2RRIMATH7` |
| `NEXT_PUBLIC_POLICY_CONTRACT_ID` | `CBF5XN5B6TZ4ZKWGOAZZMA3SZDE3BAY6Z35VZCMYG75XZ7DZ4XK36JYA` |
