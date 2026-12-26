# vaultwarden-arm64-builder

Private GitHub Actions builder that compiles official [`dani-garcia/vaultwarden`](https://github.com/dani-garcia/vaultwarden) releases into static `aarch64-unknown-linux-musl` binaries (SQLite only) + matching pinned `web-vault.tar.gz` + `SHA256SUMS` for Android/Termux.

- **Runner:** `ubuntu-24.04-arm` (native ARM64, no QEMU)
- **Schedule:** Checks upstream daily at `03:17 UTC` (skips instantly if already released)
- **Manual build:** Actions → *Build Vaultwarden ARM64 (static musl)* → *Run workflow*
