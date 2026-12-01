# ClipRack

Save videos, posts and links into one searchable library on iPhone and iPad. ClipRack brings content saved across different platforms into a gallery you can organize and return to later.

**[App Store](https://apps.apple.com/ca/app/cliprack/id6753157631) · [Website](https://www.cliprack.app/) · [How it's built](ARCHITECTURE.md) · [Privacy](https://www.spoonfedbytes.com/cliprack/privacy/)**

<p>
  <img src="assets/library.png" alt="ClipRack home library and categories" width="240">
  <img src="assets/search.png" alt="ClipRack search results across platforms" width="240">
  <img src="assets/clip-details.png" alt="ClipRack clip details, categories and notes" width="240">
</p>

*Library and categories · Search results · Clip details and notes*

## Features

- **Save from other apps:** send supported links to ClipRack through the iOS share sheet, or add them inside the app.
- **Organize your library:** create color-coded categories, add notes and choose titles that make saved content easier to recognize.
- **Search and filter:** find content by title, description, notes or category, and narrow the gallery by source platform.
- **Browse visually:** use thumbnail grids, list view and clip details, with embedded playback where the source supports it.
- **Multiple sources:** collect content from YouTube, TikTok, Instagram, Facebook, Reddit, Pinterest, X, web links and Photos.
- **Local or cloud storage:** guest and free libraries stay on the device; premium adds cloud sync and cross-device access.

## Technical overview

| Part | Built with / purpose |
| --- | --- |
| App and navigation | React Native, Expo, TypeScript and Expo Router |
| Capture | iOS share extension |
| Device storage | MMKV with separate guest and account libraries |
| Cloud | Supabase authentication and library storage |
| Subscriptions | RevenueCat premium entitlements |
| Content previews | Source-specific URL parsing, metadata, thumbnails and WebView embeds |
| Verification | Vitest tests for migration, merge and utility behavior; Expo lint |

## Engineering decisions

**Share storage rules across entry points.** The main app and share extension use the active account and storage mode to decide where a save belongs.

**Treat subscription changes as data migrations.** Upgrading involves more than enabling a flag: clips, categories and their relationships must move to cloud storage without creating duplicate records. Downgrades bring the library back to the device.

**Handle interrupted work.** Migration uploads track progress, retry transient failures and reconcile duplicates. Deferred extension saves can be uploaded when the main app reconnects.

## Further reading

- [Architecture](ARCHITECTURE.md) — how the app, extension, storage and subscriptions fit together.
- [Engineering notes](ENGINEERING.md) — migration retries, deferred saves, content previews and testing.

---

Available on the App Store for iPhone and iPad. Embedded content depends on the source platform. This repository showcases the product and technical design; application source remains private. Screenshots supplied by the app's creator.
