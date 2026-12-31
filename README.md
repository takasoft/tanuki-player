# Tanuki Player

An Android music and video player made for practicing. It plays the songs and videos already on your phone.

This page is for downloads, release notes, and bug reports. The app's code isn't kept here.

## Download

Get the newest version: [tanuki-player.apk](https://github.com/takasoft/tanuki-player/releases/latest/download/tanuki-player.apk)

1. On your phone, download the file above.
2. Open it and allow the install if Android asks.
3. Allow access to music and videos when the app asks, so it can list your songs.

It needs Android 10 or newer. Every version is on the [Releases](https://github.com/takasoft/tanuki-player/releases) page, with notes about what changed. The file with `x86_64` in its name is for emulators.

## Updates

The app can update itself. When there is a new version, a banner in the Library shows what changed. Nothing is downloaded until you tap Update, and the app waits for your music to stop before it installs.

- It looks for a new version at most once a day, when you open it. You can turn that off in the settings, under About.
- Android asks you once to allow the app to install updates. Android 10 and 11 also ask before each update.
- Versions before 2026.12.31-1601 can't update themselves. Install the newest one over yours by hand once. Your playlists, settings, and lyrics stay.

## What it does

- Change the key and tempo while a song plays, and save a copy with the changes.
- Loop a hard part and slowly speed it up.
- See the chords, key, and BPM.
- Turn the vocals, drums, bass, or other parts up, down, or off.
- Follow along with lyrics.
- Turn a video into an audio file.
- Open songs and videos from other apps.

## Privacy

There are no ads, no analytics, and no account. Your music never leaves the phone. The app contacts only these servers:

| Server | When | What it gets |
| --- | --- | --- |
| `lrclib.net` | When you look up lyrics | The song's title, artist, album, and length, or your search words |
| `github.com`, `api.github.com`, and `*.githubusercontent.com` | When the app looks for a new version, loads release notes, or downloads an update | A request for the list of versions, the notes, or the file |
| `huggingface.co` and `*.hf.co` | The first time you split a song into parts | A request for the model file |

Like any server, they also see your IP address. `lrclib.net` and GitHub also see the app's version.

## Problems and ideas

[Open an issue](https://github.com/takasoft/tanuki-player/issues). Issues are public, so please don't post private information.

## License and source code

The versions released so far include FFmpeg through [youtubedl-android](https://github.com/JunkFood02/youtubedl-android), so they are free software under the [GNU General Public License version 3](LICENSE). If you have one of these versions and want its source code, open an issue and ask. You will get it for free.

The app also includes [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT) and AndroidX (Apache-2.0).
