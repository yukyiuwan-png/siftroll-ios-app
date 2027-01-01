# SiftRoll

**Sift your moments, keep what matters. 篩揀時光，留存所惜。**

SiftRoll is a Tinder-style camera-roll cleaner for iPhone. Every photo in your library is shown as a full-screen card: swipe right to keep it, swipe left to move it to *Recently Deleted*. Photos are read straight from the system photo library through `PHPhotoLibrary` - nothing is imported, copied or uploaded.

## Screenshots

| Application | Bulk Delete | Time period choose |
| --- | --- | --- |
| <img src="docs/screenshots/application.jpg" alt="Application" width="260"> | <img src="docs/screenshots/bulk-delete.jpg" alt="Bulk Delete" width="260"> | <img src="docs/screenshots/time-period-choose.jpg" alt="Time period choose" width="260"> |

## Features

- **Pure SwiftUI + PhotoKit**, iOS 17+, no third-party dependencies.
- **Automatic albums**: the library is grouped by year and month from each photo's creation date (no albums are written to Photos). Tap the album pill above the card to sift a single month, a whole year, or everything; your place in each album is remembered, and counts update live as you swipe or as new photos arrive.
- **Bilingual**: English and Traditional Chinese (Hong Kong terminology). The language is detected from the system on first launch and can be toggled from the `EN | 繁中` pill in the navigation bar or from Settings.
- **Safe by design, fast in practice**: swiping left queues a photo instead of deleting it on the spot. A bilingual notice explains this once per session (or never again if *Remember my setting / 記住我的設定* is ticked); after that, swipes are instant and the queue is committed with one tap, producing a single iOS confirmation for the whole batch. Deleted photos land in the iOS *Recently Deleted* album (30-day recovery), exactly like Apple Photos.
- Pinch to zoom (up to 4x, drag to pan while zoomed), double-tap to reset zoom, and round X / check buttons as one-handed or accessibility alternatives to swiping.
- The pending queue is persisted as asset identifiers, so an uncommitted batch survives a relaunch. Photos that fail to load (for example iCloud originals that have not downloaded) show inline Retry and Skip; failed deletions surface a localized alert with the PhotoKit error.

## Privacy

Privacy-first, no upload: SiftRoll reads photos directly from the system photo library through PhotoKit. Nothing is imported, copied, uploaded, or sent to a server. Deletion only happens when you commit the queue, and iOS shows its own confirmation sheet for the batch; deleted photos go to *Recently Deleted* with 30-day recovery.

## Requirements

- Xcode 16 or later (the project uses Xcode 16 folder-synchronized groups).
- iOS 17.0+ device or simulator. A real device with photos gives the best test.

## How to run

```bash
git clone https://github.com/yukyiuwan-png/siftroll-ios-app.git
cd siftroll-ios-app
open SiftRoll.xcodeproj
```

Open the project at the repository root: `SiftRoll.xcodeproj` and the `SiftRoll/` source folder are siblings. In Finder you can also double-click `Open SiftRoll in Xcode.command`.

1. Open the project in Xcode 16+ (synchronized `SiftRoll/` folder; shared scheme `SiftRoll`).
2. Select the `SiftRoll` target, Signing & Capabilities, and pick your team (`DEVELOPMENT_TEAM` is intentionally left blank).
3. Choose a device or simulator and press Run.
4. On first launch the system asks for photo access - choose **Allow Full Access**. If you pick Limit Access or Don't Allow, SiftRoll explains why full access is needed and offers a shortcut to the Settings app.

Note: iOS shows its own "Allow SiftRoll to delete N photos?" sheet every time an app calls `PHAssetChangeRequest.deleteAssets`. No app can suppress it, so SiftRoll batches queued photos into one call: one sheet per batch instead of one per photo. If you decline the sheet, the queue is kept so it can be committed later.

For the internal Cursor/Git sync workflow and troubleshooting (nested clones, duplicate Compile Sources, Xcode project path), see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## How the core flow works

| Gesture / action | Result |
| --- | --- |
| Drag right past the threshold | Card flies off, photo is kept, next card appears |
| Drag left past the threshold (first time in session) | Card holds with the red overlay; a one-time bilingual notice appears with a Remember my setting checkbox. Got It queues the photo, Cancel springs it back. The remembered choice can be reset in Settings, Deletion |
| Drag left past the threshold (afterwards) | Card flies off immediately, photo joins the pending queue (no prompt) |
| Undo button in the pending bar | Puts the last queued photo back on top of the deck |
| Delete N Now (pending bar or finished screen) | One `deleteAssets` call, a single iOS sheet, photos move to Recently Deleted |
| iOS sheet declined | Queue is kept so it can be committed later |
| Release before the threshold | Card bounces back with a spring animation |
| Pinch / double-tap | Zooms the photo (up to 4x; dragging pans while zoomed) / resets zoom |
| Round X / check buttons | Same flows as swiping, for one-handed or accessibility use |
| Album pill above the card | Opens the album picker (All Photos, each year, each month); the deck reloads for that album and resumes where you left off |

If the library changes while you sift, SiftRoll observes it with `PHPhotoLibraryChangeObserver` and counts update live.

## Architecture

```text
SiftRoll.xcodeproj/            Xcode project (iOS 17+, Swift 5 language mode)
SiftRoll/
  App/                         app entry point and theme
  Assets.xcassets/             app icon and assets
  Localization/                Localizable.strings (EN / 繁中)
  Models/                      photo, album and queue models
  Preview Content/             SwiftUI preview assets
  Resources/                   bundled resources
  Services/                    PhotoKit access and image loading
  ViewModels/                  deck, album and settings state
  Views/                       SwiftUI screens and cards
Design/                        app icon and design assets
Scripts/                       helper scripts (see docs/DEVELOPMENT.md)
SupportingFiles/               Info.plist and supporting files
docs/DEVELOPMENT.md            internal workflow and troubleshooting
docs/screenshots/              README screenshots
```

All UI strings live in `Localizable.strings` and are looked up through `LocalizationManager.t(_:)`, which loads the `.lproj` bundle for the selected language at runtime (SwiftUI's built-in `Text("key")` only follows the system language). The one-time deletion notice and the permission alert show both languages via `LocalizationManager.bilingual(_:)`. Hong Kong terminology is used throughout the Chinese strings.

The `Design/` folder contains the 1024 px app icon (film roll and soft swipe line on a blue gradient) and iPhone-framed design assets. Brand colours: `#3478F6`, `#34C759`, `#FF3B30` on `#000000`.

## AI assistance disclosure

SiftRoll was built with AI assistance (Cursor). The owner designed the product, the privacy model (no import, copy or upload; PhotoKit-only access) and the deletion safety flow (queue first, one batched iOS confirmation, Recently Deleted recovery), and tested the app on device.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Niki Wan.
