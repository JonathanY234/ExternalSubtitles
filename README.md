## External Subtitles

An app to play .srt subtitle files on an android for use alongside videos on another device that have no built-in subtitles. Made for people with hearing loss or anyone simply prefers to watch content with subtitles.

<table>
  <tr>
    <td rowspan="2">
      <img src="Screenshots/home.png" width="220">
    </td>
    <td>
      <img src="Screenshots/subtitles.png" width="480">
    </td>
  </tr>
  <tr>
    <td>
      <img src="Screenshots/subtitles_nav-bar.png" width="480">
    </td>
  </tr>
</table>

## Usage

1. Download subtitle data from an external source such as opensubtitles.com
2. Open the file with this app.
3. Start both the video content and the subtitle playback and use the alignment features to align timing.
4. Place the phone at a comfortable viewing position and enjoy the content.

## Requirements

- Android 7.0 or later


## Building from Source

### Prerequisites

- JDK 21
- Android SDK with API level 36
- Android SDK Build Tools

### Build the debug APK

```bash
git github.com/JonathanY234/ExternalSubtitles
cd ExternalSubtitles
./gradlew assembleDebug
```

The APK will be at `app/build/outputs/apk/debug/app-debug.apk`. Transfer it to your device and install.

### Build the release APK

```bash
./gradlew assembleRelease
```

Note: Release builds need to be signed before installation.
See the [Android signing documentation](https://developer.android.com/studio/publish/app-signing) for details.