# Release Metadata Schema (`latest.json` & `releases/index.json`)

Each published release updates `latest.json` at the root of `main` and appends to `releases/index.json`:

```json
{
  "app": "Chefino",
  "packageName": "com.aistudio.chefino.xkmqzp",
  "versionName": "0.5.0-beta.1",
  "versionCode": 6,
  "channel": "beta",
  "releaseDate": "2026-12-12T00:00:00Z",
  "minimumSupportedVersionCode": 5,
  "mandatory": false,
  "releaseNotes": "https://github.com/arkaadia/release_chefino/releases/tag/v0.5.0-beta.1",
  "changelogSummary": "Summary of release changes",
  "apkUrl": "https://github.com/arkaadia/release_chefino/releases/download/v0.5.0-beta.1/chefino-v0.5.0-beta.1-release.apk",
  "sha256": "<64-char lowercase hex>",
  "previousReleasesUrl": "https://github.com/arkaadia/release_chefino/releases",
  "status": "published"
}
```

> `latest.json` is intentionally created on the first real signed Beta/RC/Stable release so no unverified or placeholder download URLs ever exist in this repository.
