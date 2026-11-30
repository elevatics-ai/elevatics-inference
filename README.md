# elevatics

Cross-platform shell built with Tauri 2, React, TypeScript, and Rust. The home screen renders the word elevatics. The same project builds for Linux, macOS, Windows, Android, and iOS.

## Run on this Mac

```bash
npm install
npm run tauri dev
```

iOS Simulator or a connected iPhone:

```bash
npm run tauri ios init
npm run tauri ios dev
```

Android also needs Android Studio, `ANDROID_HOME`, and `NDK_HOME`. After those are set:

```bash
npm run tauri android init
npm run tauri android dev
```

## Release test packages

The workflow in `.github/workflows/release.yml` builds installers and uploads them to a GitHub Release.

1. Push this repository to GitHub.
2. Open the Actions tab and run the **release** workflow, or push a tag that matches `src-tauri/tauri.conf.json`:

```bash
git tag v0.1.0
git push origin v0.1.0
```

The release will contain:

| Platform | Package | How to try it |
| --- | --- | --- |
| Linux x64 | `.deb`, `.rpm`, `.AppImage` | Install the package, or mark the AppImage executable and run it |
| macOS Apple Silicon and Intel | `.dmg` | Open the disk image and launch the app. It is ad-hoc signed. If macOS blocks it, right-click the app and choose Open |
| Windows x64 | `.exe`, `.msi` | Run the installer. SmartScreen may warn on the first launch |
| Android arm64 | debug `.apk` | Allow unknown sources and install the APK |
| iOS arm64 | `elevatics-ios-unsigned.ipa` | Resign with your Apple ID in Sideloadly, AltStore, or Xcode, then install |

iOS refuses unsigned packages. The IPA is a device build with signing turned off so you can resign it locally. Android is signed with the debug keystore, which is enough for sideloading and is not a Play Store key.

Bump `version` in `src-tauri/tauri.conf.json` and `package.json` before the next release, and tag `v` plus that version.
