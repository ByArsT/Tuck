<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./Welcome.png">
  <img src="./Tuck.webp" width="100%" alt="Tuck for macOS">
</picture>

# Tuck for Mac

Recognize a folder by the photo, report or note inside it. Tuck gives Finder folders a custom icon and keeps your favorite styles on your Mac. Close Tuck when you are done.

**[Download Tuck 0.4.2 for Apple silicon](https://github.com/ByArsT/Tuck/releases/download/v0.4.2/Tuck-0.4.2-arm64.dmg)** · [Release notes and SHA-256](https://github.com/ByArsT/Tuck/releases/tag/v0.4.2) · [简体中文](./README.md)

Requires macOS 14 or later. The app interface is in Simplified Chinese. This public preview is ad hoc signed. It has no Developer ID signature or Apple notarization, so macOS may block it. Keep system security protections enabled.

![Five finishes in Tuck](./Materials.png)

## Try it

1. Open the disk image and drag Tuck to Applications. Eject the disk image.
2. Drag folders into Tuck or press **⌘O**. Choose a color, a symbol and a finish. Press **⌘K** and choose **读取** to preview content from the top level of each folder. Tuck can use an image, the first page of a PDF or text from a Markdown, TXT or DOCX file.
3. Check the preview and press **⌘Return** to apply the icons. Press **⌘E** to export one transparent PNG instead.
4. Press **⌘Z** to undo the last successful operation in this session. Select a folder and press **⌘R** to restore its original icon from the backup on this Mac.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Dark.png">
  <img src="./Light.png" width="100%" alt="Previewing a PDF cover in the Tuck editor">
</picture>

## Faster color changes in 0.4.2

Tuck now continues as soon as Finder replies, removing the fixed 0.9-second wait when replacing a custom icon. On one M4 Mac, median processing time fell from 1.01 seconds to about 0.10 seconds per folder. Finder can still take over a second to show the new color. You may briefly see a blue folder. If Finder times out, Tuck keeps a backup. Select the folder later and press **⌘R** to try restoring the previous icon. See the [timings and test coverage](./CHANGELOG.md).

## Privacy and storage

Tuck runs locally without an account, telemetry or a resident folder monitor. Covers are snapshots. Read and apply them again when the contents change. A folder's custom icon can travel with it when shared or synced. Choose a built-in design for sensitive files.

Local backups and saved styles live in `~/Library/Application Support/FolderHue/`. Backups can include original icon images. Styles that use manually imported pictures can contain thumbnails. Keep your backups if you plan to restore original icons.

This repository contains the public download, documentation and product imagery. Swift source is private. Use the **.dmg** asset in Releases to install Tuck.

[License](./LICENSE) · [Credits](./THIRD_PARTY_NOTICES.md) · [Report an issue](https://github.com/ByArsT/Tuck/issues)
