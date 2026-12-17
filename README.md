<p align="center">
  <img src="assets/banner.png" alt="EZALTZ Vault — Official Desktop Releases" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ezworkzz/ezaltz-vault-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/ezworkzz/ezaltz-vault-releases?label=Latest%20Release&color=d4ff00&style=flat-square" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-18181b?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Architectures-ARM64%20%7C%20x64-18181b?style=flat-square" alt="Architectures" />
</p>

<p align="center">
  <strong><a href="https://github.com/ezworkzz/ezaltz-vault-releases/releases/latest">Download Latest Release →</a></strong>
</p>

---

**EZALTZ Vault** is a lightweight native desktop client for administrators to manage EZALTZ Mobile Guard accounts, authenticate with Steam locally, and review or approve pending confirmations in one place.

> This public repository hosts compiled desktop installers, portable ("pocket") archives, checksums, and release notes only. The source repository is private.

## What You Can Do

- **Live Steam Guard Codes** — View auto-refreshing 5-character Steam Guard TOTP codes with a live countdown timer. Your `shared_secret` never leaves EZALTZ.
- **One-Click Automated Steam Login** — Click **Login** on any account to sign in directly with its EZALTZ credentials and Steam Guard code (no QR code scan required).
- **In-App Confirmation Actions** — Inspect pending Steam confirmations and **Confirm** or **Decline** them directly from the list row or inside the review dialog (with security-change warnings highlighted). Requests are signed on EZALTZ (`identity_secret` never leaves the server) and sent to Steam from your device.
- **Password Spoiler & Quick Copy** — Reveal the account password on demand or copy it with one click without unmasking the spoiler.
- **Persistent Sessions & Token Rotation** — Enable **Remember this device** to keep your Vault session and linked Steam refresh tokens across restarts in an encrypted snapshot. Restored accounts stay **Logged in**, refresh short-lived access tokens automatically when you view confirmations, and rotate refresh tokens when Steam issues updates.
- **Fast Search & Filters** — Filter across thousands of synced accounts by username or Steam ID, switch between **All**, **Favorites**, and **Logged in**, and jump straight to the Steam Community profile.
- **Notes & Color Tags** — Read, edit, reload, and save private account notes and attach or remove EZALTZ tags directly from the desktop app.
- **Built-In Update Checker** — Check the current version in the header and click **Check for updates** to see when a newer release is available here.

## Downloads

Every release includes both standard **installers** and **portable ("pocket")** builds alongside a `SHA256SUMS.txt` checksum file.

| Platform | Architecture | Installer | Portable ("Pocket") |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (`arm64`) | `.dmg` | `-macos-arm64-portable.zip` |
| **macOS** | Intel (`x64`) | `.dmg` | `-macos-x64-portable.zip` |
| **Windows** | `x64` | `-setup.exe` / `.msi` | `-windows-x64-portable.zip` |
| **Windows** | `arm64` | `-setup.exe` / `.msi` | `-windows-arm64-portable.zip` |
| **Linux** | `x64` | `.deb` / `.rpm` / `.AppImage` | `-linux-x64-portable.tar.gz` |
| **Linux** | `arm64` | `.deb` / `.rpm` | `-linux-arm64-portable.tar.gz` |

> Note: Linux `arm64` releases provide `.deb`, `.rpm`, and portable `.tar.gz` packages.

## Getting Started

1. **Download & launch** the installer or portable build for your OS and architecture from the [Latest Release](https://github.com/ezworkzz/ezaltz-vault-releases/releases/latest).
2. **Sign in** with your EZALTZ admin API key (optionally check **Remember this device** on a private machine).
3. **Pair your session** by clicking **Authorize Vault in browser**, entering the one-time pairing code in your signed-in EZALTZ browser, and clicking **Continue**.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘ K` / `Ctrl K` | Focus account search |
| `⌘ L` / `Ctrl L` | Lock Vault (`Lock & forget` when saved sessions are enabled) |

## Security & Verification

- **Secrets stay on EZALTZ:** Steam Guard `shared_secret` and `identity_secret` values stay on the server; Vault only receives generated OTP codes, confirmation signatures, and on-demand credentials during an approved session.
- **Encrypted local storage:** When **Remember this device** is enabled, Vault stores only your scoped session and linked Steam refresh tokens in an authenticated `XChaCha20-Poly1305` snapshot (`sessions.v1.enc`) paired with an owner-only `local.key` file (`0600` on macOS/Linux; per-user `%LOCALAPPDATA%` on Windows). **Lock & forget** removes both files and revokes the Vault session.
- **Verify downloads:**
  ```sh
  shasum -a 256 -c SHA256SUMS.txt   # macOS / Linux
  ```
- **macOS unsigned build notice:** If Gatekeeper blocks the app on first open, clear the quarantine attribute once:
  ```sh
  xattr -cr "/Applications/EZALTZ Vault.app"
  ```
