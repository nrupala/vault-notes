# 🛡️ Vault Notes v1.1.9

[![Licence](https://img.shields.io/badge/licence-AGPL--3.0-blue.svg)](LICENSE)

**Zero-Trust. Zero-Knowledge. 100% Private.**

Vault Notes is a premium, local-only productivity suite designed for users who refuse to compromise on privacy. Built with a "Security-First" philosophy, it transforms your browser into a high-performance encryption engine where your notes, tasks, and habits are sealed with military-grade AES-256-GCM.

### 🌐 The Vault Ecosystem
Experience the full suite or use focused mini-apps for specific workflows:
- **[Vault Tracker](https://nrupala.github.io/vault-tracker/)** (Parent App)
- **[Vault Tasks](https://nrupala.github.io/vault-tasks/)** (Tasks & Calendar)
- **[Vault Notes](https://nrupala.github.io/vault-notes/)** (Notes & Research)
- **[Vault Habits](https://nrupala.github.io/vault-habits/)** (Habits & Streaks)
- **[Vault Ledger](https://nrupala.github.io/vault-ledger/)** (Finance & Budget)

![Vault Notes Icon](public/icon-512.png)

## Getting started

**Use it:** open the web app at https://nrupala.github.io/vault-notes/ — it runs
entirely in your browser; your data is encrypted locally (AES-256-GCM) and never
leaves your device. Android and desktop (Electron) builds are produced from this
repository's release workflows.

**Develop:**

```bash
npm install     # install dependencies
npm run dev     # Vite dev server
npm test        # vitest suite (src/tests/)
npm run build   # type-check + production build
```

Full help is in [HELP.md](HELP.md); deployment notes are in [Deploy.md](Deploy.md).

## ✨ New in v1.1.0
- **📱 Mobile Maturity**: High-fidelity PWA support with `viewport-fit=cover` for iOS/Android notch support and standalone native builds.
- **🔄 Universal Data Import**: Seamlessly import data from **JSON**, **Plain Text**, and **iCalendar (.ics)** formats directly into your encrypted vaults.
- **🔢 Version Tracking**: Official versioning now visible in-app (v1.1.0).

## 🛡️ The Trust Manifest: Why Vault Notes?

In an era of "Privacy Theater," Vault Notes is built on **Absolute Privacy by Architecture**. We don't ask for your trust; we make it mathematically irrelevant.

### 💎 Our USP: Unbreakable Sovereignty
1. **Zero-Knowledge by Default**: We never see your password, your keys, or your data. Encryption happens on *your* CPU, before storage.
2. **The "Unbreakable Blob" Philosophy**: At rest on your device, your item payloads are **AES-256-GCM encrypted blobs**—indistinguishable from random noise to outsiders. There is no cloud sync feature: data leaves the device only when you export, share, or copy it, and exports are plaintext files (see the correspondence notes below).
3. **No Account, No Tracking**: No sign-ups, no cookies, no analytics. Your identity is your Master Password.
4. **Local Mastery**: Your database is on your device. You own the hardware, the database, and the keys.

---

## 🔒 The Zero-Trust Model
Vault Notes operates on a **Local-Only** data persistence model:
1. **No Backend**: Your data never touches a server.
2. **PBKDF2 Derivation**: Your master password is used to derive a local encryption key (PBKDF2, SHA-256, 600,000 iterations, 16-byte random salt per vault; the derived key is non-extractable).
3. **AES-GCM Encryption**: Item payloads (note/task/habit/expense content, including attachments) are encrypted *before* they hit the storage layer, each with a fresh random 12-byte nonce. Routing and UI metadata is NOT encrypted: vault name, item type, created/updated timestamps, priority, flag, colour, tags, and the per-vault settings row are stored in plaintext (see the correspondence notes below).
4. **Local Storage**: Data is saved in your browser's IndexedDB, accessible only through your master key.

**Storage standard (decided 2026-10-18):** This app is migrating from IndexedDB (Dexie.js) to SQLite with SQLCipher — the whole database file encrypted with AES-256, keys derived from your master password and never leaving your device. Until the migration lands, the app runs on Dexie/IndexedDB with all content AES-256-GCM encrypted before it reaches the storage layer. Zero-knowledge throughout: we never hold your keys or your data.

## 🛠️ Tech Stack
- **Frontend**: React 19, TypeScript, Vite
- **Styling**: Vanilla CSS, Framer Motion (Animations)
- **Engine**: Web Crypto API, SQLite + SQLCipher (family standard, migration in progress)
- **Tooling**: Capacitor (Mobile), Vitest (Tests)

---
Copyright © 2026 Nrupal Akolkar. Licensed under AGPL-3.0.

## 🛠️ Development

```bash
npm install      # install dependencies
npm run dev      # start the dev server
npm run build    # typecheck + production build (tsc -b && vite build)
npm test         # run tests (vitest run)
npm run lint     # lint the codebase (eslint .)
```

Build, test, and lint commands are verified against `package.json` scripts.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the PR-flow discipline.

## Correspondence notes — the full surface (Gate 49)

Documented here so the documented set matches the artifact exactly:

- **Network surface.** The app code makes no `fetch`, XHR, WebSocket, or
  analytics calls and has no backend or API endpoint. Three network behaviours
  exist: (1) `index.html` loads the Inter typeface from Google Fonts
  (`fonts.googleapis.com` / `fonts.gstatic.com`) on every page load — that
  request carries standard network information (such as your IP address) to
  Google, and no vault data; (2) voice entry (microphone button in the app
  shell) uses the browser/device speech-recognition service
  (`SpeechRecognition` / `webkitSpeechRecognition`) — on browsers whose
  service is cloud-based, audio goes to that vendor under its own policy; the
  app itself records and stores no audio, and only the returned transcript is
  parsed, on-device; (3) outbound links (GitHub repo, Buy Me a Coffee, GitHub
  Sponsors) open only when you tap them. The PWA service worker precaches the
  app's own build output for offline use; its config also carries a
  NetworkFirst runtime rule for URLs containing `/api/`, but the app has no
  API and makes no such requests.
- **Permissions.** The Android manifest declares `android.permission.INTERNET`
  (needed by the WebView/Capacitor shell and the font load above) and an
  exported launcher activity plus a non-exported `FileProvider`. The iOS
  `Info.plist` declares no usage-description permissions. The Electron shell
  runs with `nodeIntegration: false`, `contextIsolation: true`, and
  `sandbox: true`, and its preload exposes exactly one bridge object,
  `vaultDesktop`, carrying only `platform` and `version`.
- **Every storage point.** IndexedDB database `VaultTrackerDB` (Dexie):
  `vaults` (name in plaintext; salt and the encrypted password-verification
  challenge), `items` (payload AES-256-GCM encrypted; metadata listed in the
  Zero-Trust Model above in plaintext; up to 5 prior encrypted payload
  versions kept as history), and `settings` (plaintext). A second IndexedDB
  database, `VaultRescueDB`, receives a snapshot copy of the vaults and items
  tables before a schema migration. The UI theme choice is kept in
  `localStorage`. Nothing is kept in cookies.
- **Exports are plaintext.** Export (JSON, CSV, TXT) writes your decrypted
  items to a file you choose; treat exported files as sensitive. Copy-to-
  clipboard and Web Share likewise hand plaintext to the destination you pick,
  only when you invoke them.
- **Known dead surface.** The settings values for history limit, retention
  purge, and auto-archive are stored and shown in the About screen, but in
  this version the item history is capped at 5 versions by the data layer
  regardless of the history-limit setting, and the retention purge /
  auto-archive actions are not wired to run. They are settings storage only,
  not active behaviour.
