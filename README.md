# Tanuki Player

An Android music and video player made for practicing. It plays the songs and videos already on your phone.

This page is for downloads, release notes, and bug reports. The app's code isn't kept here.

## Download

Get the newest version from [Releases](https://github.com/takasoft/tanuki-player/releases/latest).

1. On your phone, download the file with `arm64-v8a` in its name. The `x86_64` file is for emulators.
2. Open it and allow the install if Android asks.
3. Allow access to music and videos when the app asks, so it can list your songs.

It needs Android 10 or newer. The app doesn't update itself. New versions appear on the same page and install over the old one.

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
| `huggingface.co` and `*.hf.co` | The first time you split a song into parts | A request for the model file |

Like any server, they also see your IP address.

## Problems and ideas

[Open an issue](https://github.com/takasoft/tanuki-player/issues). Issues are public, so please don't post private information.

## License and source code

The versions released so far include FFmpeg through [youtubedl-android](https://github.com/JunkFood02/youtubedl-android), so they are free software under the [GNU General Public License version 3](LICENSE). If you have one of these versions and want its source code, open an issue and ask. You will get it for free.

The app also includes [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT) and AndroidX (Apache-2.0).
