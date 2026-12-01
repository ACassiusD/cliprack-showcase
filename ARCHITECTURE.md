# How ClipRack is built

[Project overview](README.md) · [Engineering notes](ENGINEERING.md)

ClipRack has two ways to save content: the main React Native app and an iOS share extension. Both use shared data-access code to work with the user's library.

## The main parts

```mermaid
flowchart TD
    App["Main app: gallery, search and categories"] --> Data["Shared data access"]
    Extension["iOS share extension"] --> Data
    Gate["Account, entitlement and migration state"] --> Data
    Data --> Local["MMKV: local libraries and cache"]
    Data --> Cloud["Supabase: cloud library"]
    Content["Source metadata and thumbnail services"] --> Data
```

| Part | What it does |
| --- | --- |
| **Main app** | Expo Router screens and React Native components provide search, galleries, categories and account management. |
| **Share extension** | Receives content from other apps and saves it using the active account and storage rules. |
| **Storage gate** | Combines account, premium entitlement and migration state to determine local or cloud operation. |
| **Data access** | Provides library operations over MMKV and Supabase, including cached data and migration state. |
| **Migration services** | Move clips and categories between storage modes and reconcile their relationships. |
| **Content services** | Parse supported links, fetch metadata and manage thumbnails or embedded previews. |

## Where a library lives

| User state | Storage |
| --- | --- |
| Guest | Device-local MMKV library |
| Signed in, free | Separate device-local library for that account |
| Premium, migration complete | Supabase library with a local cache |
| Premium, migration pending | Storage routing follows the migration gate until the transition is complete |

Guest and user scopes keep libraries separate when accounts change. RevenueCat supplies purchase entitlements; the app also checks migration state before switching storage behavior.

## What happens on upgrade?

1. Resolve the account's entitlement and migration state.
2. Prepare local clips and categories for transfer.
3. Upload clips in batches, recording progress and reconciling duplicate URLs.
4. Transfer category relationships and complete the migration flow.
5. Use cloud mode once the storage gate allows it.

Downgrade services handle the reverse direction: bringing cloud records back onto the device for local use.

## The extension and interrupted saves

The share extension has a different lifecycle from the main app. When a premium save cannot complete cloud authentication, the code supports retaining pending local records. The main app can flush those records later when the account is ready for cloud access.

[Read the engineering notes](ENGINEERING.md) for retry behavior, category remapping and testing.

*Based on the reviewed private source. Application source and deployment configuration remain private.*
