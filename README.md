# Sol Sweeper

**An Android foreground service that monitors a Solana wallet across multiple RPCs in parallel and auto-sweeps incoming SOL to a destination address—with Keystore-backed key encryption and zero third-party Solana SDKs.**

[![Platform](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](app/build.gradle.kts)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](build.gradle.kts)
[![Stars](https://img.shields.io/github/stars/Osaka-Research/solana-sweeper?style=flat-square)](https://github.com/Osaka-Research/solana-sweeper/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Osaka-Research/solana-sweeper?style=flat-square)](https://github.com/Osaka-Research/solana-sweeper/commits/master)

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [Features](#features) · [Configuration](#configuration) · [Architecture](#architecture)

```mermaid
flowchart LR
    Config["EncryptedSharedPreferences<br/>(Android Keystore AES-256)"] --> Service["SweeperService<br/>(Foreground DataSync)"]
    Service -->|"Refresh every 15s"| BH["Cached Blockhash<br/>(processed commitment)"]
    Service -->|"Poll every 400ms"| Poll["Parallel getBalance<br/>(HTTP / SOCKS Proxy)"]
    Poll -->|"balance > feeReserve"| Tx["SolanaTx + Ed25519 Sign<br/>(amount = balance - reserve)"]
    BH --> Tx
    Tx -->|"Broadcast in parallel<br/>(skipPreflight = true)"| RPCs["Configured Solana RPCs<br/>(First to land wins)"]
```

---

## Why This Exists

Running a wallet sweeper usually means keeping a desktop script alive in a terminal, storing private keys in plaintext `.env` files, and pulling in heavy Solana client dependencies you have to trust with signing authority. **Sol Sweeper** runs natively on Android 8.0+ as a persistent foreground service, encrypts secrets with Android Keystore, and builds raw System Program transfers in under 100 lines of auditable Kotlin.

| Capability | Sol Sweeper (Android) | Typical Node/Python Bot | Web / Custodial Sweeper |
| :--- | :--- | :--- | :--- |
| **Execution** | Android Foreground Service (`START_STICKY`) | Requires VPS or always-on desktop | Browser tab or remote server |
| **Secret Storage** | Android Keystore `EncryptedSharedPreferences` (`allowBackup=false`) | Plaintext `.env` or local JSON keyfile | Browser storage or third-party server |
| **Transaction Builder** | Hand-rolled legacy System Program transfer + Bouncy Castle Ed25519 | Large `@solana/web3.js` / SDK dependency tree | Opaque backend signing |
| **RPC Strategy** | Parallel `getBalance` + `sendTransaction` race across all URLs | Usually single RPC with sequential retries | Provider-locked endpoint |
| **Blockhash Latency** | Pre-cached every 15s in background | Fetched on demand during sweep | Managed remotely |

---

## Features

- **Zero-SDK Transaction Signing**: Hand-rolled legacy Solana wire serializer ([`SolanaTx.kt`](app/src/main/java/com/harvest/solsweep/SolanaTx.kt)) and Ed25519 signing via Bouncy Castle (`bcprov-jdk18on:1.78.1`), avoiding third-party wallet or Solana SDK dependencies.
- **Parallel Multi-RPC Racing**: Polls `getBalance` concurrently across every configured RPC endpoint and broadcasts signed transfers (`skipPreflight: true`, `maxRetries: 0`) to all endpoints simultaneously so the fastest node lands the transaction.
- **Pre-Cached Recent Blockhash**: A background coroutine refreshes `getLatestBlockhash` every 15 seconds so sweeps skip an extra RPC round-trip when funds arrive.
- **Flexible Key Import with Address Preview**: Accepts 64-byte Base58 secret keys, Solana CLI JSON byte arrays (`[12,34,...]`), or 12/15/18/21/24-word BIP39 mnemonics derived via SLIP-0010 along `m/44'/501'/0'/0'` (Phantom/Solflare default), displaying the derived source address in the UI before saving.
- **Hardware-Backed Local Encryption**: All settings—including secret keys and proxy credentials—are stored only on-device in `EncryptedSharedPreferences` (`AES256_GCM` master key, `AES256_SIV` keys, `AES256_GCM` values) with cloud backups disabled (`android:allowBackup="false"`).
- **Optional HTTP & SOCKS Proxy Routing**: Route all JSON-RPC traffic through an `HTTP` proxy (with optional Basic auth) or `SOCKS` proxy directly from the app UI.
- **Built-In Devnet Testing Mode**: Includes a one-tap devnet RPC preset (`https://api.devnet.solana.com`) and an optional `requestAirdrop` loop for safe end-to-end testing on devnet/testnet.

---

## Quick Start

> **Prerequisites:** Android Studio (or Gradle + Android SDK Platform 34, JDK 17) and a device or emulator running Android 8.0+ (`minSdk 26`).

### 1. Clone and Build

```bash
git clone https://github.com/Osaka-Research/solana-sweeper.git
cd solana-sweeper
```

Open the project in **Android Studio** and run the `app` configuration, or build a debug APK with your local Gradle installation:

```bash
gradle assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

### 2. Configure & Verify on Devnet

1. Launch **Sol Sweeper** on your Android device (grant notification permission when prompted on Android 13+).
2. Tap **Use devnet RPC instead (for testing)** to populate `https://api.devnet.solana.com` (or enter your own mainnet/devnet RPC URLs, one per line).
3. Paste a test **Source wallet** key/seed phrase—verify that the blue **source address** line below the field matches the public key you expect—and enter a **Destination wallet address**.
4. Tap **Save config**, then tap **Start**.

### 3. Verify the Sweep Loop

Enable **Auto-collect devnet faucet tokens** (or send devnet SOL to the source address manually) and watch the live monospace log in the app:

```text
[12:00:01.120] service started · source=... · dest=... · 1 rpc(s)
[12:00:02.450] balance 1000000000 lamports seen via https://api.devnet.solana.com → sweeping 999995000 lamports
[12:00:02.890] accepted by https://api.devnet.solana.com → signature ...
```

A persistent notification displays the latest swept amount and transaction signature prefix, with a **Stop** action button.

---

## How It Works

1. **Background Blockhash Refresh**: [`SweeperService`](app/src/main/java/com/harvest/solsweep/SweeperService.kt) launches `blockhashRefreshLoop()`, polling `getLatestBlockhash` (`commitment: "processed"`) every `15,000 ms` across configured RPCs until one succeeds.
2. **Parallel Balance Polling**: `pollLoop()` queries `getBalance` concurrently across all RPC URLs (4,000 ms timeout per request), sleeping `pollIntervalMs` between rounds.
3. **Mutex-Guarded Sweep & Cooldown**: When any RPC reports `lamports > feeReserveLamports`, `maybeSweep()` acquires a coroutine `Mutex`, computes `amount = lamports - feeReserveLamports`, serializes and signs a legacy System Program `Transfer` instruction using [`SolanaTx`](app/src/main/java/com/harvest/solsweep/SolanaTx.kt), and races `sendTransaction` across every RPC (6,000 ms timeout). A 3,000 ms cooldown prevents duplicate sweeps while the balance settles.

---

## Configuration

All fields are edited in [`MainActivity`](app/src/main/java/com/harvest/solsweep/MainActivity.kt) and persisted via [`WalletConfigStore`](app/src/main/java/com/harvest/solsweep/WalletConfigStore.kt):

| Setting | Default | Description |
| :--- | :--- | :--- |
| **RPC URLs** | — | One JSON-RPC endpoint per line; polled and broadcast to in parallel |
| **Source wallet** | — | Base58 64-byte secret key, JSON byte array `[...]`, or 12/15/18/21/24-word mnemonic (`m/44'/501'/0'/0'`) |
| **Destination wallet address** | — | Base58 32-byte Solana public key receiving swept SOL |
| **Poll interval (ms)** | `400` | Delay between parallel `getBalance` polling rounds |
| **Fee reserve (lamports)** | `5000` | Lamports kept in the source wallet (`swept = balance - reserve`) |
| **Proxy type / host / port** | `NONE` | Optional `HTTP` (supports username/password Basic auth) or `SOCKS` proxy for all RPC calls |
| **Auto-collect devnet faucet** | `false` | Periodically calls `requestAirdrop` on configured RPCs (devnet/testnet only) |
| **Faucet interval (ms)** | `60000` | Delay between `requestAirdrop` attempts when faucet mode is enabled |
| **Amount/request (lamports)** | `1000000000` | Lamports requested per `requestAirdrop` call (`1 SOL`) |

> **Security Note:** [`Bip39Slip10.kt`](app/src/main/java/com/harvest/solsweep/Bip39Slip10.kt) validates mnemonic word count (`12`, `15`, `18`, `21`, or `24` words) without embedding the 2,048-word BIP39 checksum wordlist. Always confirm the derived **source address** displayed in the UI matches your wallet before saving.

---

## Architecture

```text
app/src/main/java/com/harvest/solsweep/
├── MainActivity.kt       # Config UI, derived address preview, service controls, live log view
├── SweeperService.kt     # Foreground service: blockhash cache, parallel poll/send, faucet loop
├── WalletConfigStore.kt  # Keystore-backed EncryptedSharedPreferences persistence
├── RpcClient.kt          # Minimal JSON-RPC client (getBalance, getLatestBlockhash, sendTransaction, requestAirdrop)
├── SolanaTx.kt           # Legacy Solana System Program Transfer serializer + signer
├── SolanaKeypair.kt      # Key parsing (Base58, JSON byte array, mnemonic) + Ed25519 signing
├── Bip39Slip10.kt        # PBKDF2-HMAC-SHA512 & SLIP-0010 Ed25519 hardened path derivation
├── Base58.kt             # Bitcoin/Solana Base58 encoder/decoder
└── SweepLog.kt           # Thread-safe 200-line in-memory ring buffer for UI log updates
```

---

## Contributing

Issues and pull requests are welcome. Because [`SolanaTx.kt`](app/src/main/java/com/harvest/solsweep/SolanaTx.kt) and [`Bip39Slip10.kt`](app/src/main/java/com/harvest/solsweep/Bip39Slip10.kt) handle real private keys and raw transaction bytes, please keep dependencies minimal and document any changes to cryptographic or wire-format logic clearly.

If this saved you time, consider starring the repo so others can find it.
