# Details

Both Tiny Troopers 1 and Tiny Troopers 2: Special Ops were delisted from Google Play, but they have different architecture support on modern 64-bit-only phones.

## Tiny Troopers 2: Special Ops (native `arm64-v8a`)

Superhit Games acquired publishing rights from Chillingo/EA and released a Unity 2019 LTS IL2CPP `arm64-v8a` build (`com.superhit.tinytroopers2`, `1.5.4`, `targetSdkVersion 29`) before later delisting it.

- Ships `arm64-v8a` libraries (`libil2cpp.so`, `libunity.so`, `libmain.so`) with 64 KB `LOAD` alignment (16 KB compatible).
- Uses ETC2/ETC1/RGBA32 textures and sets `androidRenderOutsideSafeArea=1`.
- Removes legacy Chillingo/EA ad networks, Flurry, `getDeviceId()`, `org.apache.http`, and Play Licensing (`LVL`).
- Works offline; optional Google Play Games sign-in and remote CSV config fail cleanly.

| Field               | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Package             | `com.superhit.tinytroopers2` (`1.5.4`, versionCode `20201230`)     |
| APK SHA-256         | `fddf07050c7a1f3c6617eace247140dd3c143e8bf64a5274d34f0a32182f3542` |
| Signing certificate | Google Play App Signing + SourceStamp (`80236a65...`)              |

## Tiny Troopers 1 (32-bit via Armbat)

No 64-bit Android build of Tiny Troopers 1 was ever released. The final release (`com.chillingo.tinytroopersfree.android.aja`, `1.0.6`, standalone APK with no OBB) is `armeabi-v7a` only and runs through [dima-xd/armbat](https://github.com/dima-xd/armbat) (use [juggernaut-revenge-of-sovering-tools](https://github.com/MattFor/juggernaut-revenge-of-sovering-tools) for the Android 17 `getDisplayNoVerify` patch if needed).

| Field               | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Package             | `com.chillingo.tinytroopersfree.android.aja` (`1.0.6`)             |
| APK SHA-256         | `3769bfbcee922ef515e0bee565614ef2de4af505bea9400b7cc59804e83dc61c` |
| Signing certificate | Chillingo / Electronic Arts (`98ebba3b...`)                        |
