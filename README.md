# Video Live Wallpaper

A lightweight Android app that turns a video or animated GIF from your device into a live wallpaper.

<p align="center">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.jpg" width="260" alt="Main screen: choose media and playback options">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.jpg" width="260" alt="Android's live wallpaper preview screen">
</p>

## Features

- Pick a video or animated GIF with the system file picker
- Preview your selected video or GIF before setting it
- Choose whether videos loop continuously or play once and hold the final frame
- Optional one-shot video animation each time the phone is unlocked
- Adjustable playback speed (0.25x–2.0x)
- Always-on Fill scaling: the wallpaper covers the display edge to edge
- Portrait phone videos display the right way up
- Set the wallpaper through Android's system live-wallpaper confirmation screen
- No ads, no analytics, no network access of any kind

## What's New in v1.4.1

- **Release Signing:** Release APKs are configured to use a persistent release keystore supplied through GitHub Actions secrets.
- **Download Link:** The download link now opens this fork's latest GitHub release.

## What's New in v1.4.0

- **Play on Unlock:** Optional one-shot video animation each time the phone is unlocked.
- **Loop Control:** Video looping is disabled by default and can be enabled with the loop checkbox.
- **One-Shot Playback:** When looping is disabled, the video plays once and holds its final frame.
- **First-Frame Preview:** Shows the video's first frame while the phone is locked when unlock animation is enabled.
- **Playback Lifecycle:** Improved playback lifecycle and frame transitions.
- **Fill Scaling:** Removed the crop-mode selector; wallpapers fill the display edge to edge.

## Download and Install

Download the latest APK from this fork's [GitHub Releases](https://github.com/AnkitNayak-dev/video-live-wallpaper/releases/latest) page.

1. Open the latest release.
2. Download the APK asset attached to the release (not the source-code ZIP).
3. Open the downloaded APK on your Android device and approve installation if Android asks.

If Android reports that the app cannot be installed, check whether an existing copy of the app is installed with a different signing key. Android may require you to uninstall that copy before installing this APK; uninstalling removes its local data.

Requires Android 8.0 (API 26) or newer.

## How it works

The app implements an Android `WallpaperService` that plays the chosen video using `MediaPlayer`. Video looping is optional; when disabled, playback stops at the end and the final frame remains visible. The optional unlock animation prepares the first frame while the screen is off, then plays the video after the phone is unlocked. Decoded frames go to a `SurfaceTexture` and are drawn with a small OpenGL ES 2.0 renderer (`VideoFrameRenderer.kt`), which applies the video's rotation and always uses Fill scaling to cover the display.

GIFs (version 1.3.0) don't go through `MediaPlayer`. `GifDecoder.kt` is a small pure-Kotlin GIF89a decoder written for this app, and `GifPlayer.kt` shows one frame at a time, timed by each frame's own delay divided by your speed setting. Frames are uploaded as textures to the same renderer, so GIFs also use the same edge-to-edge Fill scaling. GIF playback remains animated and looping. The app recognises GIFs by their file header rather than their file name. Transparent areas of a GIF are drawn black, and GIF files over 50 MB are not supported.

Setting the wallpaper opens Android's own system live-wallpaper picker. Android displays a system preview and asks the user to confirm the wallpaper.

Android applies a live wallpaper to the home screen and lock screen together, and the live wallpaper API has no per-screen setting. Some devices' system pickers may still offer extra choices; if yours does, the video plays on whichever screens you select.

## Privacy

The app has no internet permission and contains no analytics, tracking or advertising code. The only thing it stores is a reference (URI) to the video or GIF you picked, kept locally in `SharedPreferences` on your device.

## Building

Open the project in Android Studio, or build from the command line:

```bash
./gradlew assembleDebug
./gradlew assembleRelease
```

Release builds are signed only when the release keystore environment variables are configured. For GitHub Actions releases, configure these repository secrets:

- `ANDROID_KEYSTORE_BASE64`: Base64-encoded JKS/PKCS12 keystore
- `ANDROID_KEYSTORE_PASSWORD`: Keystore password
- `ANDROID_KEY_ALIAS`: Signing key alias
- `ANDROID_KEY_PASSWORD`: Signing key password

Keep the keystore and passwords private, and back up the keystore securely. The same signing key must be used for future updates.

Unit tests for the GIF decoder run with `./gradlew test`.

Requires JDK 17 and Android SDK 34 (`compileSdk`/`targetSdk` 34, `minSdk` 26).

## Changelog

Per-version release notes are in [`fastlane/metadata/android/en-US/changelogs`](fastlane/metadata/android/en-US/changelogs), named by version code.

## Contributing

Bug reports and suggestions are welcome via [issues](https://github.com/AnkitNayak-dev/video-live-wallpaper/issues).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

See [ATTRIBUTION.md](ATTRIBUTION.md) for a full list of the open-source libraries this app depends on, and a note about the source code.
