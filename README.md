# be7000-concord-builder

Automated GitHub Actions builder producing size-optimized `aarch64` (`linux-arm64` / `musl` / OpenSSL 1.1.1) packages tailored for **Xiaomi BE7000** stock firmware (`/data` compressed storage + `/tmp` RAM runtime).

> **Note:** The previous `mihomo` (Go slim build without `with_gvisor`) workflow is preserved on the [`mihomo`](../../tree/mihomo) branch.

## Published Artifacts (`latest` Release)

| Artifact | Source | Notes |
| --- | --- | --- |
| `concord.xz` | [concord-net/concord](https://github.com/concord-net/concord) | Official `aarch64-unknown-linux-musl` Rust proxy core verified via upstream `SHA256SUMS` and compressed with `xz -9e` (~10.7 MB) |
| `zashboard.tar.xz` | [Zephyruso/zashboard](https://github.com/Zephyruso/zashboard) | `dist-no-fonts.zip` repackaged as `.tar.xz` (~2.5 MB) |
| `bemfa-wol` | [ca-lun/openwrt-bemfa-wol](https://github.com/ca-lun/openwrt-bemfa-wol) | `aarch64-linux-musl` dynamically linked against OpenSSL 1.1.1 (~42 KB) |
| `dbclient.xz` | Dropbear `2025.87` | Static `aarch64-linux-musl` SSH client with `ed25519` + `BatchMode` (~134 KB) |
| `versions.json` | CI metadata | Tracks upstream tags/commits for incremental rebuilds & router diffing |
| `SHA256SUMS` | CI metadata | SHA-256 checksums for all artifacts |

## Schedule & Manual Trigger

- **Automatic**: Runs daily at `20:00 UTC` (`04:00 CST`), rebuilding/repackaging only components whose upstream version/commit changed.
- **Manual**: Trigger via **Actions → Build BE7000 Packages → Run workflow** (with optional per-component force flags).

## Router Usage (BE7000)

```sh
/data/update.sh check
/data/update.sh all
/data/update.sh concord --force
```
