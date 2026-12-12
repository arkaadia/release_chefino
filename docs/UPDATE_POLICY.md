# Chefino Update & Downgrade Policy

1. **Checksum Verification**: The Chefino Android app verifies SHA-256 on every downloaded APK before launching the Android package installer.
2. **Trusted Hosts Only**: Downloads are only permitted over HTTPS from official GitHub Release hosts (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`).
3. **Optional vs Mandatory Updates**: Releases compare `versionCode` and `minimumSupportedVersionCode` in `latest.json` to decide whether an update is optional or mandatory.
4. **Safe Downgrades**: Android forbids downgrading `versionCode` in place. Users wishing to install an older release must sync/back up data first, manually uninstall the newer app, and install the SHA-256-verified older APK.
