<p align="center">
  <img src="https://drive.bt4team.com/static/icon-192.png" width="96" height="96" alt="BT4 Drive icon">
</p>

<h1 align="center">BT4 Drive</h1>

<p align="center">
  Free cloud storage in your own Telegram account.<br>
  <a href="https://drive.bt4team.com">Website</a> ·
  <a href="https://github.com/bt4team/bt4-drive/releases/latest">Download</a> ·
  <a href="https://drive.bt4team.com/home">Web app</a> ·
  <a href="https://github.com/bt4team/bt4-drive/issues">Support</a>
</p>

---

BT4 Drive turns a private channel in your Telegram account into a cloud drive.
Back up your photos, sync folders between your devices and lock private files in a Vault.

- **Free.** No price, no subscription, no ads.
- **Your storage.** Files go only between your device and your own Telegram. There is no BT4 Drive server.
- **Private Vault.** Vault files are encrypted on your device before upload, names included.
- **Every device.** Android, Windows, Linux and the web. macOS and iPhone are coming later.

> This repository holds the released apps only. BT4 Drive is free to use, but it is **not open source**:
> the source code is not published. See [LICENSE](LICENSE).

## Download

Always the newest version:

| Device | File | Needs |
|---|---|---|
| Android (any phone; larger file) | [BT4-Drive-android-universal.apk](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-android-universal.apk) | Android 8 or newer |
| Android (most phones) | [BT4-Drive-android-arm64.apk](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-android-arm64.apk) | Android 8 or newer |
| Android (older 32-bit phones) | [BT4-Drive-android-armv7.apk](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-android-armv7.apk) | Android 8 or newer |
| Windows | [BT4-Drive-windows-x64-setup.exe](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-windows-x64-setup.exe) | Windows 10 or 11, 64-bit |
| Windows on ARM (Snapdragon and similar) | [BT4-Drive-windows-arm64-setup.exe](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-windows-arm64-setup.exe) | Windows 11 on ARM |
| Ubuntu, Debian, Mint | [BT4-Drive-linux-amd64.deb](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-linux-amd64.deb) | Ubuntu 20.04+, Debian 11+, Mint 20+ |
| Fedora, openSUSE | [BT4-Drive-linux-x86_64.rpm](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-linux-x86_64.rpm) | a release from 2021 or newer |
| Other Linux (no installation) | [BT4-Drive-linux-x86_64.AppImage](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-linux-x86_64.AppImage) | a desktop system from 2020 or newer |
| Linux on ARM64: Ubuntu, Debian, Raspberry Pi OS (64-bit) | [BT4-Drive-linux-arm64.deb](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-linux-arm64.deb) | Ubuntu 20.04+, Debian 11+ |
| Linux on ARM64: Fedora, openSUSE | [BT4-Drive-linux-aarch64.rpm](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-linux-aarch64.rpm) | a release from 2021 or newer |
| Linux on ARM64: other | [BT4-Drive-linux-aarch64.AppImage](https://github.com/bt4team/bt4-drive/releases/latest/download/BT4-Drive-linux-aarch64.AppImage) | a desktop system from 2020 or newer |
| Web | [drive.bt4team.com/home](https://drive.bt4team.com/home) | Chrome, Edge, Firefox or Safari |

Each release lists a SHA-256 checksum for every file in `SHA256SUMS.txt`.

### Install

**Android:** open the downloaded APK. If Android asks, allow your browser to install apps, then tap *Install*.

**Windows:** open the installer. If you see "Windows protected your PC", choose *More info*, then *Run anyway*.
No administrator rights are needed.

**Linux:** in the folder with the file, run the line for your system:

```sh
sudo apt install ./BT4-Drive-linux-amd64.deb        # Ubuntu, Debian, Mint
sudo dnf install ./BT4-Drive-linux-x86_64.rpm       # Fedora
sudo zypper install --allow-unsigned-rpm ./BT4-Drive-linux-x86_64.rpm   # openSUSE
chmod +x BT4-Drive-linux-x86_64.AppImage && ./BT4-Drive-linux-x86_64.AppImage   # any other
```

If the AppImage says that FUSE is missing, install `fuse3`, or start it with `--appimage-extract-and-run`.

An installed BT4 Drive is in the app menu, or run `bt4drive`.

## Updates

The Android, Windows and Linux apps check [`update.json`](update.json) in this repository when they start.
When a new version is out, the app shows a message with a button that downloads it. The web app is always up to date.

## Good to know

- BT4 Drive is an unofficial app that uses the Telegram API. It is not made by Telegram.
- Telegram sets its own storage rules and can change them. Keep another copy of files you cannot lose.
- Nobody can open your Vault without your PIN, including BT4 Team.
- Read the [terms](https://drive.bt4team.com/terms/) and the [privacy policy](https://drive.bt4team.com/privacy/).

## Support

Found a problem or have a question? [Open an issue](https://github.com/bt4team/bt4-drive/issues).
Never post your phone number, login codes or Vault PIN.

---

© 2026 BT4 Team. All rights reserved. Free app, not open source.

<details>
<summary>For the BT4 Team: how to publish a new version</summary>

1. Raise the version everywhere it is written (for example `1.0.1`) and build every platform.
2. Rename the files exactly as in the table above (no version in the name), and make `SHA256SUMS.txt`.
3. Create a GitHub release with the tag `v1.0.1` and upload all files. Mark it as the latest release.
4. Then edit `update.json` in this repository:
   - `version`: the new version, for example `"1.0.1"`.
   - `notes`: what changed, in English (`en`) and Bangla (`bn`).
   - **Optional update:** leave `min_version` as it is. Users see "Update available" with *Update*, *Later* and
     *Skip this version*.
   - **Required update:** set `min_version` to the new version (or `"required": true`). Older apps show a page that
     cannot be closed until the user updates.
   - A platform without a link in `downloads` is never asked to update. If one platform's build is late, add
     `"platforms": {"windows": {"version": "1.0.0"}}` until it is uploaded.
5. Publish `update.json` last, after the files are uploaded, so nobody is sent to a missing file.

</details>
