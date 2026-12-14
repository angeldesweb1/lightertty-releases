# LighterTTY™ — Official Releases

Official public distribution mirror for **LighterTTY™** desktop installers (First Release of the **Enlighter™** suite).

> This repository hosts signed release binaries, checksums, and updater manifests only. Application source code is maintained privately.

## Downloads

- **Website (EN):** https://lightertty.com/en/downloads
- **Sitio Web (ES):** https://lightertty.com/es/downloads
- **GitHub Releases:** See the [Releases](../../releases) tab for all published versions.

## Supported Platforms

| OS | Architecture | Installers |
| :--- | :--- | :--- |
| **Windows** | `x86_64` | `.msi`, `-setup.exe` |
| **Linux** | `x86_64` | `.AppImage`, `.deb`, `.rpm` |

*macOS builds are not yet included in this release channel.*

## Release Channels

- **Stable (`vX.Y.Z`):** Production-ready builds.
- **Beta (`vX.Y.Z-beta.N`):** Early preview builds marked as GitHub Prereleases.

Each release also includes `latest.json` and `.sig` files for verified in-app updates.

## Verify Download Integrity (SHA-256)

Every release ships with `SHA256SUMS.txt`.

### Linux
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

### Windows (PowerShell)
```powershell
Get-FileHash .\LighterTTY_*_x64_en-US.msi -Algorithm SHA256
```

Compare the output hash against the corresponding line in `SHA256SUMS.txt`.

---

LighterTTY™, Enlighter™, EnlighterCORE™, EnlighterCLI™, and IRIS™ are trademarks of Ángel Zamora.

