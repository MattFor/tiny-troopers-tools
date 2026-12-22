# Tiny Troopers Tools

[![CI](https://github.com/MattFor/tiny-troopers-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/tiny-troopers-tools/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Verified Android installer and setup guide for Tiny Troopers 1 and Tiny Troopers 2: Special Ops on 64-bit-only phones.

![Tiny Troopers 2: Special Ops on a 64-bit Android phone: the title screen and the mission map](docs/images/showcase.png)

## Features

- Install Tiny Troopers 2: Special Ops natively on 64-bit Android. Superhit Games' Play Store release (`com.superhit.tinytroopers2`) ships native `arm64-v8a` libraries with 16 KB page alignment, ETC2 textures, and no ad SDKs.
- Stage Tiny Troopers 1 (`com.chillingo.tinytroopersfree.android.aja`, 32-bit only) into `/sdcard/armbat/` for [dima-xd/armbat](https://github.com/dima-xd/armbat).
- Verify official SHA-256 digests before touching the device.
- The repository holds no game files.

## Requirements

- Linux with `bash`, `sha256sum`, and `adb`
- Your own official APKs (plus [dima-xd/armbat](https://github.com/dima-xd/armbat) for Tiny Troopers 1)

## Install

```sh
git clone https://github.com/MattFor/tiny-troopers-tools
cd tiny-troopers-tools
./install
```

`./install` links `tiny-troopers-install` into `~/.local/bin`. Keep the clone: the link points into it.

## Usage

```sh
tiny-troopers-install 2 com.superhit.tinytroopers2_1.5.4.apk
tiny-troopers-install 1 com.chillingo.tinytroopersfree.android.aja_1.0.6.apk
```

[docs/details.md](docs/details.md) lists the verified hashes, signing certificates, ABI notes, and offline audit.

## Removal

```sh
./install --remove
```

This removes the link. Installed games and saves stay on the phone.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
