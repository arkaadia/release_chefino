# Chefino Official Android Releases

Welcome to the official public distribution repository for **Chefino** (`com.aistudio.chefino.xkmqzp`).

## Release Channels

- **Beta (`vX.Y.Z-beta.N`)**: Pre-release testing builds for early adopters.
- **Release Candidate (`vX.Y.Z-rc.N`)**: Final pre-production verification builds.
- **Stable (`vX.Y.Z`)**: Production releases recommended for all users.

> Internal `development` (`-alpha`) snapshots are not published here.

## Downloading & Verifying an APK

1. Open the [Releases](https://github.com/arkaadia/release_chefino/releases) page (or use **Profile -> App Updates & Releases** inside Chefino).
2. Download the signed `.apk` and `SHA256SUMS.txt` from the release assets.
3. Verify the SHA-256 checksum locally before installing:
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```

## Upgrading & Downgrading

- **Upgrading**: Install a newer APK signed with the official release key; your existing Chefino recipes, pantry, meal plans, shopping list, and preferences remain intact.
- **Downgrading**: Android blocks directly installing an older `versionCode` over a newer installed version. To revert to a previous release, back up/sync your account first, download and verify the older APK from [Releases](https://github.com/arkaadia/release_chefino/releases), manually uninstall the newer Chefino version, and then install the verified older APK.
