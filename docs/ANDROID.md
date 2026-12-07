# Android app: run, build, sign, install

The Android app is built from the same code as the web version. The `android/` folder is **not** in git: Expo
generates it from `app.json` and the config plugins (`npx expo prebuild`). Never edit `android/` by hand; change
`app.json` or a config plugin instead. App id: `com.mahikshith.gymbuddy`. Minimum Android: 8.0 (API 26).

What was checked on 2026-12-07: `npx expo prebuild --platform android --no-install` generates the native project
cleanly, and the last CI build on `main` produced the APK. A local Gradle build and installing on a phone were
**not** run (no Android SDK on the machine used), so the local steps below follow the Expo docs and the CI workflow.

## Option 1: let GitHub build it (easiest)

Every push to `main` runs `.github/workflows/build.yml`. Its `android` job builds a release APK and publishes it as
`gym-buddy.apk` on the [`latest` release](https://github.com/mahikshith/workout/releases/tag/latest).

To build any other branch: Actions, **Build**, Run workflow, pick the branch. The APK is attached to that run as the
`gym-buddy-apk` artifact (only `main` updates the release). In a fork, enable Actions first (Actions tab, "I
understand my workflows").

## Option 2: build on your computer

### Prerequisites

- Node.js 22 and `npm install --legacy-peer-deps` done (see [WEB.md](WEB.md))
- JDK 17 (CI uses Temurin 17)
- Android Studio, with the Android SDK, SDK Platform-Tools and an emulator or a phone
- `ANDROID_HOME` set to the SDK folder (for example `~/Android/Sdk` on Linux, `~/Library/Android/sdk` on macOS,
  `%LOCALAPPDATA%\Android\Sdk` on Windows), and `platform-tools` on your `PATH` so `adb` works

Expo's setup page walks through this: https://docs.expo.dev/get-started/set-up-your-environment/ (choose Android,
"Development build", "Build locally").

### Debug build on a phone or emulator (for development)

```bash
npx expo run:android
```

This runs prebuild, builds a debug APK, installs it on the connected phone or running emulator, and starts the dev
server, so code changes reload on the phone. For a phone: turn on Developer options, then USB debugging, plug it in
and accept the prompt; `adb devices` should list it.

Expo Go is not a good fit: the app uses native modules Expo Go does not include (Health Connect, Bluetooth) and Expo
Go must match SDK 54. The app may start in Expo Go with those features unavailable, but use a development build
(`npx expo run:android`) to test anything phone-specific.

### Release APK (what CI builds)

```bash
npx expo prebuild --platform android --no-install
cd android
./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a,armeabi-v7a     # gradlew.bat on Windows
```

The APK is `android/app/build/outputs/apk/release/app-release.apk`. Leaving out `-PreactNativeArchitectures` builds
for all four CPU types (bigger APK, also runs on x86 emulators).

`npx expo prebuild` rewrites the `android` script in `package.json` (to `expo run:android`) and adds an `ios` script.
Undo that with `git checkout package.json` unless you mean to change them. After changing `app.json` or adding a
native package, run `npx expo prebuild --clean` to regenerate `android/`.

## Signing

Right now the release APK is signed with the **debug key** that Expo's template puts in `android/app/debug.keystore`.
That is fine for sideloading and testing, and it is why every CI build installs over the previous one. It is not
accepted by Google Play, and anyone can sign an APK with that key.

For a real release:

1. Make an upload key once and keep it out of git (`*.jks` and `*.keystore` files must never be committed;
   `.gitignore` already ignores `*.jks`):
   ```bash
   keytool -genkeypair -v -storetype JKS -keystore gymbuddy-upload.jks -alias gymbuddy -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Pick one way to use it:
   - **EAS Build** (no local Android SDK needed): `npx eas-cli@latest build -p android --profile production`. The
     first run creates `eas.json` and can create and store the key for you. Needs a free Expo account.
     Docs: https://docs.expo.dev/build/setup/ and https://docs.expo.dev/app-signing/app-credentials/
   - **Gradle**: put the keystore path, alias and passwords in `~/.gradle/gradle.properties` (not in the repo) and add
     a release `signingConfig` with a config plugin, so prebuild keeps it. Docs:
     https://reactnative.dev/docs/signed-apk-android
   - **CI**: store the keystore (base64) and passwords as repository secrets and sign in the workflow. Never print or
     commit them.
3. An APK signed with a new key will not install over one signed with the debug key: uninstall the old app first
   (this erases the app's data on that phone, so export it from You, Your data first).

For Google Play, build an app bundle instead: `./gradlew bundleRelease` or EAS Build's default `production` profile.

## Install on a phone

- From the release page or a CI artifact: download `gym-buddy.apk` on the phone, open it, and allow installs from that
  app when Android asks.
- From a computer: `adb install -r android/app/build/outputs/apk/release/app-release.apk` (`-r` keeps the data).

## Phone features to test by hand

These cannot be checked on the web or in CI: Health Connect reading and writing, Bluetooth heart rate and Colmi rings,
notifications (including the rest timer channel), haptics, the Android back button, and the live 3D figure in the
Android web view (speed, touch, falling back to the clip on weak phones). As of December 2026 they have not been
verified on a real phone.

## iOS

Parked. The code is cross-platform and `app.json` has a bundle id, but the iOS build was never set up or tested.
Health Connect and the Colmi ring are Android-only.
