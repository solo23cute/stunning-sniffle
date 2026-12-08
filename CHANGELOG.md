# Changelog

All notable changes to Puffle Rush are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html) for `versionName`, with a monotonically increasing `versionCode` for every uploaded build.

Each released version lists the exact artifact, its size and its SHA-256, so a tag can be checked against the file it shipped. Full notes live on the matching GitHub Release.

## [Unreleased]

## [1.0] - 2026-12-08

First Android release.

### Added

- Endless 3D runner core: steer, jump and double jump, slide, dive, and deploy the board
- Puffle roster with colour and rarity variants, plus special variants
- Trail, biome and achievement galleries, milestones, and Plinko
- Shop for Puffles, trails, and boards paid with stars or crystals
- Daily gift, seasonal reward, and day / sunset / night skies
- Three steering styles — drag, on-screen arrows, and tilt — saved with progress
- Progress persistence on device

### Release

| | |
|---|---|
| Package | `com.spritehollows.pufflerush` |
| Version | 1.0 (versionCode 1) |
| Requires | Android 8.0+ (minSdk 26) |
| File | `app-release.apk` |
| Size | 11,433,676 bytes |
| SHA-256 | `859952759fdf5ab44f720ca4a8b0e5de353eb15c1887736ed6f1c0f1187d0c1f` |
| Signing | Android debug certificate (`CN=Android Debug`), APK Signature Scheme v1 + v2 + v3 |

### Known limitations

- Signed with the Android debug key: sideload-only. Google Play rejects debug-signed uploads, and later builds must be signed with the same key to install over this one.
- No store listing; the build is distributed from this repository only.

[Unreleased]: https://github.com/solo23cute/stunning-sniffle/compare/v1.0...main
[1.0]: https://github.com/solo23cute/stunning-sniffle/releases/tag/v1.0
