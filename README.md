# Puffle Rush

**Roll. Collect. Unlock.**

A mobile-first 3D endless runner and Puffle collection game for Android, built with Vite and Three.js inside a Capacitor shell.

## Download

Android builds are published on the [Releases](../../releases) page. Download the APK, allow installs from this source on your device, and open the file to install.

| | |
|---|---|
| Release | v1.0 |
| Package | `com.spritehollows.pufflerush` |
| Version | 1.0 (versionCode 1) |
| File | `puffle-rush-v1.0.apk` |
| Size | 11,433,676 bytes (11.4 MB) |
| SHA-256 | `859952759fdf5ab44f720ca4a8b0e5de353eb15c1887736ed6f1c0f1187d0c1f` |

Check a download before installing it:

```bash
sha256sum puffle-rush-v1.0.apk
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
