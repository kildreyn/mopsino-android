# Mopsino Account Manager for Android

Signed APK builds of Mopsino for Android phones and tablets. Each release is built by
[GitHub Actions](.github/workflows/build-release.yml) from the tagged Mopsino source and carries a
build-provenance attestation. Windows and Linux builds live in
[mopsino-account-manager](https://github.com/kildreyn/mopsino-account-manager/releases).

## What it does

- Opens each account's Roblox app (the official one or a clone you installed) straight into a game,
  a VIP server or a share link. On devices with free-form windows, clients open side by side.
- Auto-rejoin: when a farming client closes or crashes, Mopsino opens it again.
- Tracker (PRO): farm scripts on the phone post their webhooks to `http://127.0.0.1:3217/mopsino`;
  gold, gems, levels and drops show in the app and sync to the Mopsino Discord bot.

Mopsino does not modify, repackage or install Roblox apps. Without root, each Roblox app keeps its own
login: sign in to every app once yourself.

## Install

Download `MopsinoAccountManager-X.Y.Z.apk` from [Releases](https://github.com/kildreyn/mopsino-android/releases/latest)
on the device and open it. Check a download with:

```
gh attestation verify MopsinoAccountManager-X.Y.Z.apk --repo kildreyn/mopsino-android
```
