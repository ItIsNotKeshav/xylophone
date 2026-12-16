# xylophone

The starting point for a xylophone app from a Flutter course. The template's counter demo has been cleared out, and so far the app shows only an empty screen: there are no keys, sounds or audio packages yet. It is a learning project.

## What is there

- `lib/main.dart` a `MaterialApp` whose `Scaffold` body is an empty `Container`.
- `test/widget_test.dart` the default counter test from `flutter create`. It no longer matches the app, so `flutter test` fails until it is updated or removed.

## Running

With a Flutter SDK of the right era (see below) and an emulator or device connected:

```sh
flutter pub get
flutter run
```

## Flutter and Dart version

This app was written in May 2020 with the Flutter 1.x stable toolchain of that time (Flutter 1.12 to 1.17 were current then) and Dart 2, before null safety. The project files pin that era:

- Dart SDK constraint `>=2.7.0 <3.0.0` in `pubspec.yaml`
- Android Gradle Plugin 3.5.0, Gradle 5.6.2, Kotlin 1.3.50
- `compileSdkVersion` and `targetSdkVersion` 28, `minSdkVersion` 16
- Flutter revision `e6b34c2b5c96bb95325269a29a84e83ed8909b5f` in `.metadata`

A current Flutter SDK (Dart 3) will not build it as is: Dart 3 requires null-safe code and an SDK constraint of at least 2.12, and today's Android tooling needs a much newer Gradle and Android Gradle Plugin. Two ways to run it:

- **As it is:** install a Flutter 1.x release from 2020 (for example with a Flutter version manager such as FVM) and use JDK 8 or 11, which Gradle 5.6.2 supports.
- **Updated:** on a current Flutter, set the SDK constraint to `'>=3.0.0 <4.0.0'`, delete the `android/` and `ios/` folders and regenerate them with `flutter create --project-name xylophone .`, and fix any null-safety errors the analyzer reports. The Dart code is small, so this is a short job.
