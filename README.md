# ClipRack

Save videos, posts and links into one searchable library on iPhone and iPad.

**[App Store](https://apps.apple.com/ca/app/cliprack/id6753157631) · [Website](https://www.cliprack.app/) · [How it's built](ARCHITECTURE.md) · [Privacy](https://www.spoonfedbytes.com/cliprack/privacy/)**

<a href="https://apps.apple.com/ca/app/cliprack/id6753157631"><img src="assets/app-store.webp" alt="ClipRack library, search and categories" width="280"></a>

## The app in 30 seconds

- **Save:** capture supported content from the iOS share sheet or inside the app.
- **Organize:** add categories, notes and custom titles.
- **Find:** search your library and filter by platform.
- **Sync:** keep a local free library or use premium cloud sync across devices.

## Technical overview

| Part | Built with / purpose |
| --- | --- |
| App | React Native, Expo and TypeScript |
| Capture | iOS share extension |
| Device storage | MMKV with separate guest and account libraries |
| Cloud | Supabase authentication and library storage |
| Subscriptions | RevenueCat premium entitlements |
| Content previews | URL parsing, metadata and thumbnail handling |

**Engineering focus:** keeping the app and share extension consistent, moving libraries between local and cloud storage, and preserving categories during account changes.

[Read the architecture overview →](ARCHITECTURE.md)

---

Available on the App Store for iPhone and iPad. Embedded content depends on the source platform. This repository showcases the product and technical design; application source remains private. Screenshot from the official App Store listing.
