![Normaz Screenshot](Normaz0.5.png)

# Normaz: free batch loudness normalizer for Mac

Normaz is a free macOS app that normalizes whole folders of music to EBU R128 loudness. It is made for radio stations, broadcasters and anyone preparing a music library for on-air playback.

Drop a folder, choose a target loudness, and Normaz writes normalized copies. Your original files are never modified.

From the makers of [P-Layer](https://p-layer.app/), radio automation and playout software for Mac.

## Download

- [Download for Apple Silicon](https://github.com/P-Layer-app/normaz/releases/latest/download/Normaz-mac-arm64.dmg)
- [Download for Intel Macs](https://github.com/P-Layer-app/normaz/releases/latest/download/Normaz-mac-x64.dmg)

More about Normaz: [p-layer.app/normaz](https://p-layer.app/normaz/)

## Features

- EBU R128 loudness normalization
- Three targets: **-16 LUFS** Broadcast Safe, **-14 LUFS** Balanced, **-12 LUFS** Modern Loud
- MP3, WAV, FLAC and M4A (AAC and Apple Lossless)
- Trims long silence at the start and end of tracks
- Cleans up problematic variable bitrate MP3 files
- Choose your own output folder, or keep the automatic `Normalized_*` folders
- Simple drag-and-drop workflow
- Local processing, no cloud services

## Supported Formats

- MP3
- WAV
- FLAC
- M4A (AAC or Apple Lossless). Results are saved as AAC at 256 kbps.

## How It Works

1. Launch Normaz.
2. Choose the target loudness.
3. Optionally click **Choose output folder…** at the bottom left.
4. Drag a folder with audio files into the window.

Normaz scans the folder, including subfolders, and writes normalized copies into a folder named for the target inside the source:

```text
YourFolder/Normalized_-14/
```

If you chose an output folder, all files go straight into it, without subfolders. Click **Use default** to return to the automatic folders.

Original files are never modified.

![Normaz Screenshot](normaz2.png)

## Why Normaz

Large music libraries often contain uneven loudness, unstable MP3 encodes and problematic variable bitrate files.

Normaz helps build a cleaner, more predictable library for:

- radio automation and playout software
- internet radio stations
- streaming preparation
- music archive cleanup

Running a station on a Mac? [P-Layer](https://p-layer.app/) plays your normalized library on air, and its Auto Track Gain can also level new tracks during playout.

![Normaz Screenshot](normaz3.png)

## macOS

Normaz runs on Apple Silicon and Intel Macs.

## Website

Normaz: [p-layer.app/normaz](https://p-layer.app/normaz/)
Broadcast tools for macOS: [p-layer.app](https://p-layer.app/)

## License

Freeware.

![Normaz Screenshot](normaz5.png)
