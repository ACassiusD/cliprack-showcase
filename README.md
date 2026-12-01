# ClipRack

### Save the clip. Keep the context. Find it again.

**[Download on the App Store](https://apps.apple.com/ca/app/cliprack/id6753157631) · [Product website](https://www.cliprack.app/) · [Technical architecture](ARCHITECTURE.md) · [Privacy policy](https://www.spoonfedbytes.com/cliprack/privacy/)**

An iPhone and iPad app for saving videos, posts and web links into one searchable library. Capture from the iOS share sheet, organize by category and source, and return to useful content without searching across apps.

React Native · Expo · TypeScript · MMKV · Supabase · RevenueCat · iOS share extension

## At a glance

| | |
| --- | --- |
| Product | A searchable, categorized library of saved content |
| Platform | iPhone and iPad · publicly listed on the App Store |
| Core engineering | Share extension, account-scoped storage, local/cloud migration and metadata pipelines |
| Explore | [Architecture and tradeoffs](ARCHITECTURE.md) |

## See the app

<a href="https://apps.apple.com/ca/app/cliprack/id6753157631"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/bd/25/d0/bd25d06a-ce6c-3f73-6e51-917a29a691e0/IMG_3716.png/300x650bb.webp" alt="ClipRack searchable library and categories — official App Store screenshot" width="280"></a>

*Official App Store screenshot, linked from Apple's public listing. Tap the image to see the full store gallery. Store artwork may change independently of this repository.*

## What you can do

- **Capture:** save supported links from the iOS share sheet or inside the app.
- **Organize:** use color-coded categories, notes and custom titles.
- **Find:** search saved content and filter by platform.
- **Choose storage:** local free libraries or premium cloud sync across devices.

## Engineering at a glance

| Area | Design focus |
| --- | --- |
| Account isolation | Guest and signed-in libraries use separate scopes; storage routing follows account state. |
| Tier transitions | Upgrade and downgrade flows move library records while preserving category relationships and handling duplicates. |
| Extension consistency | Capture follows the active account, storage mode and limits shared with the main application. |
| External content | URL normalization, metadata extraction, thumbnail refresh and embed fallbacks address differences between sources. |

**[Explore the architecture →](ARCHITECTURE.md)** — system diagram, component responsibilities, data flow, tradeoffs and validation boundaries.

## Availability and scope

ClipRack is publicly available on the App Store for iPhone and iPad. The listing showed version 1.0.7 when reviewed. Source documentation and the distributed release can differ; this showcase has not independently tested the current store build.

Free libraries are device-local. Premium sync depends on account and subscription status. Playback, metadata and thumbnails depend on third-party platforms and content availability. Photos import support does not imply cloud backup of every original media file.

Public listing and links reviewed December 1, 2026. Availability can vary by region.

## About this showcase

This is a public portfolio overview of a private-source application. It contains curated documentation and public store imagery, without application source code, user records, credentials, deployment identifiers or private repository links.
