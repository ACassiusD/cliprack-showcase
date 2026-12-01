# ClipRack

### Save the clip. Keep the context. Find it again.

ClipRack is an iOS-focused React Native app for collecting video and web links in a categorized library. Its share extension captures supported links from other apps, while a thumbnail gallery, platform filters and color-coded categories help users return to what they saved.

This repository is a public portfolio showcase. Application source code remains private.

## Product experience

- **Capture from the share sheet:** save supported links without opening the main app first.
- **Organize a personal library:** create categories, assign colors and filter clips by category or source.
- **Browse visually:** thumbnail grids, clip details and supported embedded playback.
- **Multiple sources:** documented support includes YouTube, TikTok, Instagram, Facebook, Reddit, X, Pinterest, generic web links and Photos imports. Availability varies by source and content.
- **Local and cloud modes:** guest/free libraries use device-local storage; premium mode adds authenticated cloud storage and cross-device access.
- **Account transitions:** migration flows address guest sign-in, upgrades, downgrades and resubscription while preserving library relationships.

## Engineering highlights

**Storage follows account state.** A common data layer routes operations to local storage or cloud storage, with separate guest and user scopes.

**Migration is part of the product.** Moving between tiers requires duplicate handling, category relationship preservation and recovery from partial work. Downgrade flows are designed to bring cloud records back onto the device before local operation resumes.

**The extension participates in the same rules.** Capture must respect the active account, storage mode and device limits, even when the main app is not in the foreground.

**External content needs fallbacks.** URL normalization, metadata extraction, thumbnail refresh and lifecycle reconciliation handle differences between platforms.

## Technology

React Native · Expo · TypeScript · Expo Router · MMKV · Supabase · RevenueCat · iOS share extension · WebView

See [Architecture](ARCHITECTURE.md) for data flow and design tradeoffs.

## Status and limitations

Reviewed December 1, 2026. The private project contains TestFlight/build instructions, App Store screenshot assets and version 1.0.2 release notes. These demonstrate release preparation, **not verified public App Store availability**. No GitHub releases were present when checked; no public download link is claimed.

- Feature descriptions reflect project documentation, not a fresh end-to-end test of a distributed build.
- Local/free libraries are device-scoped and do not provide cross-device synchronization.
- Premium behavior depends on account, subscription and cloud configuration.
- Embeds, metadata and thumbnails depend on third-party availability, content access and platform restrictions. Universal playback or permanent thumbnail availability is not guaranteed.
- Photos import support does not imply that every original media file is backed up to the cloud.

## Screenshots

Existing captures were located, but their contents could not be visually verified through the current connection. They are omitted to avoid publishing account information, personal libraries or other private content. No replacement screenshots have been fabricated.

## About this repository

This showcase contains a curated product description and a high-level architecture summary. It excludes application source, account data, private URLs, project identifiers, credentials and internal deployment procedures.
