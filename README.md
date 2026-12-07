<p align="center">
  <img src="assets/banner.png" alt="macshotX — screenshots. nothing else." width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-E11D2E?style=flat-square" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/macOS-12.3%2B-0B0B0B?style=flat-square" alt="macOS 12.3+">
  <img src="https://img.shields.io/badge/network-none-E11D2E?style=flat-square" alt="No network access">
</p>

# macshotX

**Unofficial light fork of [macshot](https://github.com/sw33tLie/macshot)**, maintained by [therealstein](https://github.com/therealstein), based on v4.4.0 and licensed under GPL-3.0. Original macshot by sw33tLie. Not affiliated with or endorsed by the upstream author.

macshotX keeps the part that matters — the best screenshots — and removes everything else. No video recording, no GIF/webcam/microphone, no uploads or cloud, no Google Translate, no auto-updater. Everything runs on-device.

## Status

Personal light fork maintained by [therealstein](https://github.com/therealstein). Upstream changes are not merged automatically; security and compatibility fixes are cherry-picked manually. No prebuilt binaries are published.

<p align="center">
  <img src="assets/preview.png" alt="macshotX annotation overlay" width="100%">
</p>

## Features

- **Capture** — region, window and full-screen capture; the area-capture hotkey defaults to `Ctrl+Shift+X`; multi-monitor, capture delay, quick capture
- **Annotate** — arrows, shapes, text, pencil, marker, highlight, pixelate/blur, numbering, stamps, measure, loupe
- **Copy and save** — the clipboard receives PNG + TIFF image data only (no file URL), so it pastes as an image everywhere; saved files are named with the UTC timestamp by default (e.g. `2026-12-07T11-53-00Z.png`)
- **On-device extras** — OCR, Apple translation, scroll capture, Vision-based redaction, history and thumbnails, beautify
- **Native and light** — menu bar app, Swift/AppKit, English and German UI, no network entitlement

## Permissions

macshotX asks for **Screen Recording only**. Its entitlements are limited to the app sandbox, user-selected files and app-scope bookmarks. There is no camera, microphone or network entitlement.

## Build from source

Requires Xcode. The `OFFLINE` compile condition is set in the project.

```bash
xcodebuild -project macshot.xcodeproj -scheme macshot \
  -configuration Release -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

The app is produced at `build/Build/Products/Release/macshotX.app`. Sign it with your own identity and `macshot/macshot.entitlements`. No prebuilt binaries are published.

## Differences from upstream

| Removed | Kept |
| --- | --- |
| Screen recording, video editor, GIF export | Screenshots and annotation |
| Webcam, microphone, audio capture | OCR and Apple on-device translation |
| Uploads: S3, Google Drive, ImgBB | Scroll capture and redaction |
| Google Translate (online) | History, thumbnails, beautify |
| Sparkle updater, Swift-WebP | English and German UI |

38 upstream localizations and the pin-window feature were removed as well. UI, icon and README use a red/black theme.

## License

GPL-3.0. The original work is © sw33tLie and contributors; macshotX changes are © therealstein and released under the same license. See [LICENSE](LICENSE).
