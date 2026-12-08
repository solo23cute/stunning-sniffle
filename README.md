# Puffle Rush

**Roll. Collect. Unlock.**

A mobile-first 3D endless runner and Puffle collection game for Android, built with Vite and Three.js inside a Capacitor shell.

## Download

The v1.0 build is committed in this repository at commit [`a15c802`](https://github.com/solo23cute/stunning-sniffle/tree/a15c80214e2929bbbb063cb01eac31e796635c2d):

**[Download `app-release.apk`](https://raw.githubusercontent.com/solo23cute/stunning-sniffle/a15c80214e2929bbbb063cb01eac31e796635c2d/app-release.apk)** — 11,433,676 bytes

The v1.0 GitHub Release has no attached assets, so this committed file is the release build. The link is pinned to that commit rather than to a tag, so the bytes it serves cannot change even if the `v1.0` tag is moved again. Allow installs from this source on your device when asked, then open the downloaded file to install.

| | |
|---|---|
| Release | v1.0 |
| Package | `com.spritehollows.pufflerush` |
| Version | 1.0 (versionCode 1) |
| File | [`app-release.apk`](https://raw.githubusercontent.com/solo23cute/stunning-sniffle/a15c80214e2929bbbb063cb01eac31e796635c2d/app-release.apk) |
| Size | 11,433,676 bytes (11.4 MB) |
| SHA-256 | `859952759fdf5ab44f720ca4a8b0e5de353eb15c1887736ed6f1c0f1187d0c1f` |

Check a download before installing it:

```bash
sha256sum app-release.apk
```

## Signing

The v1.0 build is signed with the **Android debug certificate** (`CN=Android Debug`), not a private release key. The APK carries APK Signature Scheme v1, v2 and v3 signatures. That has two consequences:

- **Sideload only.** Google Play rejects debug-signed uploads, so this build is for direct installs — there is no store listing.
- **Updates must reuse the debug key.** Android only installs an upgrade over an existing app when the signing certificate matches, so later builds have to be signed with the same debug keystore. Otherwise users must uninstall v1.0 first, and uninstalling clears saved progress.

A debug key is also not a secret: anyone holding a standard debug keystore can sign an APK that Android treats as the same app. Before the game goes beyond sideloading, sign with a dedicated release key and keep that keystore backed up.

## Controls

- **Left / right buttons or drag** — steer
- **Jump** — jump (double jump where unlocked)
- **Slide, or drag down** — slide and dive
- **Board** — deploy the board
- **Double-tap** — Puffle special

Progress is saved on device.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history, artifact names and checksums.
