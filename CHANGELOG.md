## Unreleased

* Add Swift Package Manager support for iOS and macOS. Sources moved to `ios/ios_color_picker/Sources/ios_color_picker/` and `macos/ios_color_picker/Sources/ios_color_picker/`; the podspecs are repointed so CocoaPods keeps working.
* Fix `Unsupported operation: Cannot add to an unmodifiable list` when adding a colour to the history on a fresh install: the default palette is a `const` list and was assigned to the mutable history field by reference.
* Fix the custom picker overflowing the bottom of the screen in landscape on small devices: the sheet is now clamped to the available height and its content scrolls.
* Update `smooth_page_indicator` to 3.0.0. The picker sets `dotColor` and `activeDotColor` explicitly, so the release's theme-derived default colours do not change its appearance.

## 3.0.1

* Fix web builds: point the `web` plugin declaration at `native_picker/ios_color_picker_web.dart`, the path the file has had since 3.0.0.

## 3.0.0

* Update the package for Flutter 3.41 / Dart 3.11.
* Raise Android requirements to AGP 8.11.1, Kotlin 2.2.20, Java 17, compileSdk 36, and minSdk 24.
* Align the macOS example and plugin podspec with Flutter's current macOS 10.15 minimum.
* Update dependencies, including `smooth_page_indicator` 2.x, `super_tooltip` 2.1.x, and `flutter_lints` 6.x.
* Modernize the native iOS color picker presenter and bundle Apple privacy manifests.
* Replace placeholder tests with platform interface and method-channel coverage.

## 2.0.2

* Add Native iOS for iOS only
* Dynamic UI

## 1.0.0

* First Build, iOS Color Picker cloned UI for all platforms
