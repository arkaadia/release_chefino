# Chefino Public Release Policy

- Every public release published to this repository is built and signed via the manual Chefino Android Release workflow using an explicit semantic version tag (`vX.Y.Z`, `vX.Y.Z-beta.N`, or `vX.Y.Z-rc.N`).
- Every release includes a signed APK, `SHA256SUMS.txt`, release notes, and machine-readable `release.json` / `releases/index.json` / `latest.json` metadata.
- `versionCode` is strictly monotonic and never reused.
- No private source code, credentials, keystores, or internal development artifacts are ever stored in this repository.
