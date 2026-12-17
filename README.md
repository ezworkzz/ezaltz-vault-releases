# EZALTZ Vault Releases

Official desktop binary releases and checksums for **EZALTZ Vault** (the source repository is private).

➡️ **[Download the Latest Release](https://github.com/code-planet-eu/ezaltz-vault-releases/releases/latest)**

## Available Downloads

| Platform | Architecture | Installer | Portable ("Pocket") |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (`arm64`) | `.dmg` | `-macos-arm64-portable.zip` |
| **macOS** | Intel (`x64`) | `.dmg` | `-macos-x64-portable.zip` |
| **Windows** | `x64` | `-setup.exe` / `.msi` | `-windows-x64-portable.zip` |
| **Windows** | `arm64` | `-setup.exe` / `.msi` | `-windows-arm64-portable.zip` |
| **Linux** | `x64` | `.deb` / `.rpm` / `.AppImage` | `-linux-x64-portable.tar.gz` |
| **Linux** | `arm64` | `.deb` / `.rpm` | `-linux-arm64-portable.tar.gz` |

## Updates & Verification

- **In-app update check:** Click **Check for updates** in the Vault header to check this repository's latest release and open the download page when a newer version is available.
- **Checksums:** Every release includes a `SHA256SUMS.txt` file to verify downloaded installers and portable archives:
  ```sh
  shasum -a 256 -c SHA256SUMS.txt   # macOS / Linux
  ```
- **Unsigned macOS builds:** If macOS Gatekeeper blocks the app on first launch, remove the quarantine attribute once:
  ```sh
  xattr -cr "/Applications/EZALTZ Vault.app"
  ```
