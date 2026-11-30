# Sad Trombone Button

Enjoy your failures by playing the classic *womp womp womp womp* sound effect.

A simple app written in **Flutter**.

## Download
* **[Google Play Store](https://play.google.com/store/apps/details?id=com.davidegironi.sadtrombonebutton)**

## Android release

The app compiles against and targets Android 16 (API 36). The minimum Android
version remains unchanged and is supplied by Flutter.

Use Flutter 3.50.1 or later, Android SDK Platform 36, and JDK 17 or 21.
The Gradle wrapper uses Gradle 9.5.0 with Android Gradle Plugin 9.3.1 and
Kotlin 2.4.20, matching Flutter 3.50.1's recommended Android toolchain.
AGP's legacy Kotlin/DSL compatibility settings are retained for the existing
Flutter plugins. Kotlin incremental compilation is disabled to avoid cache
registration failures observed on Windows with this toolchain.
Configure the release signing key in `android/key.properties`, then run:

```sh
flutter pub get
flutter build appbundle --release
```

Upload `build/app/outputs/bundle/release/app-release.aab` to Google Play and roll
out the release to address the target API warning. The release version is
`1.0.3+5`; its build number must be higher than every previously uploaded build
(increase it in `pubspec.yaml` if necessary).

Before rollout, test audio playback, sharing, dialogs/back navigation, and
system-bar insets on Android 16, including landscape and tablet layouts.

## License

Copyright (c) Davide Gironi, 2020.  
Sad Trombone Button is an open source software licensed under the [GPLv3 license](http://opensource.org/licenses/GPL-3.0)