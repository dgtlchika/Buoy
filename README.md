# Buoy (maintenance fork)
日本語版: [README.ja.md](README.ja.md)

> **Fork notice:** This repository is a maintenance fork of [tytydraco/Buoy](https://github.com/tytydraco/Buoy).
> Upstream development stopped after 2022-07-30, and the project no longer built with current toolchains
> (Gradle 6.8 cannot run on JDK 17, jcenter() is shut down, targetSdk was stuck at Android 11).
> This fork keeps the app buildable and usable on current Android versions.
> All credit for the original app goes to the upstream author; the original README follows below, unchanged.
> Changes here are limited to maintenance so they can be merged back if upstream resumes development.

## Maintenance changes in this fork

- Gradle 6.8.2 → 8.7, Android Gradle Plugin 7.0.0-alpha12 → 8.5.2, Kotlin 1.4.30 → 1.9.24 (builds on JDK 17)
- compileSdk / targetSdk 30 → 34 (Android 14); added AGP 8 `namespace`, removed manifest `package` attribute
- Removed the shut-down `jcenter()` repository and the no-longer-needed Jetifier flag
- Updated dependencies: AndroidX core/appcompat/preference, Material, lifecycle, coroutines, oss-licenses
- Fixed the compile errors those updates surfaced (nullable `SharedPreferences` in preference-ktx 1.2.1, AGP 8 `buildConfig` opt-in)
- versionName 1.0.4 → 1.0.5 (versionCode 5 → 6)
- Verified on 2026-11-29: `assembleDebug` and `testDebugUnitTest` pass; the built APK reports `targetSdkVersion:'34'`

---

# Buoy
An extension to the built in Android Battery Saver

# Description
The built-in Android battery saver mode is actually quite powerful. The only disappointment is that none of it is configurable out of the box. That's where Buoy comes in. Buoy makes using the built-in battery saver feasible in any situation. If you want mild savings during the day without impeding performance, it can be done. If you need to squeeze every last ounce of power out of your device, it can be done. If you want anything in between, it can be done!

# Features
Buoy uses hidden Android settings to specify custom behavior for the built in battery saver. Features include the following toggles:

- Advertising to other apps that low power mode is enabled
- Android's data saver for metered WiFi or mobile data connections
- The built-in dark mode
- Launch boost to accelerate app starts
- Vibration
- Showing window and activity animations
- Allowing apps to use the SoundTrigger HAL
- Deferring full device backups for later
- Deferring app setting backups for later
- Using the built-in web firewall to protect against possibly malicious sites
- Changing the location access mode restrictions for apps
- Reducing the max brightness of the panel
- Forcing all apps into standby mode
- Forcing all apps to not check data in the background
- Disabling unnecessary sensors
- Using the Always-On-Display
- Putting the device into deep sleep as soon as the screen turns off

# Sticky Low Power
Buoy also enables something called "sticky" low power mode. Usually, when the device is plugged in and unplugged, the low power mode is then disabled. However, sticky mode re-applies low power mode afterwards to continue saving battery.

# Disclaimers
Note that this app requires the WRITE_SECURE_SETTINGS permission that can be granted with EITHER a PC using ADB or root. Root is NOT required for this app, it is optional. Android 8.0+ is supported, with more features enabled on Android 10+.

Uninstalling the app will not reset the battery saver configuration. You must click the Reset button to undo all changes made by Buoy.
