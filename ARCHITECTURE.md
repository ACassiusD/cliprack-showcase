# ClipRack architecture

This conceptual summary follows the private project's feature and storage documentation. Operational identifiers, storage keys and deployment instructions are intentionally omitted.

```mermaid
flowchart TD
    App[Main React Native app] --> Data[Shared data access layer]
    Share[iOS share extension] --> Data
    State[Account and entitlement state] --> Mode[Storage mode selection]
    Mode --> Data
    Data --> Local[Scoped MMKV local libraries]
    Data --> Cloud[Authenticated cloud library]
    Cloud --> Cache[Per-user local cache]
    Local --> Migration[Migration and reconciliation]
    Migration --> Cloud
    Cloud --> Return[Downgrade transfer to device]
    Return --> Local
    Sources[Supported content sources] --> Metadata[URL and metadata pipeline]
    Metadata --> Data
```

## Responsibilities

| Component | Responsibility |
| --- | --- |
| Main app | Gallery, categories, source filters, account and storage management |
| Share extension | Capture supported content using the active account and storage rules |
| State services | Resolve account state, subscription entitlement and storage mode |
| Data access | Route reads/writes, paginate results and maintain local caches |
| Migration services | Move libraries, deduplicate records and preserve category relationships |
| Metadata pipeline | Normalize links, resolve previews and refresh source thumbnails |

## Storage model

Guest and free-account libraries are local, with separate scopes to avoid mixing users' records. In premium mode, the cloud library is authoritative and local storage provides a per-user cache. Subscription status determines eligibility for cloud operations.

Transitions need explicit handling: guest data can be merged into a signed-in local library; upgrades transfer local records and category relationships into cloud storage; downgrades bring records back to local storage. Resubscription must reconcile changes made during local use rather than blindly replacing them with an older cloud snapshot.

## Engineering tradeoffs

- **Scope isolation:** guest and signed-in libraries have different ownership boundaries.
- **Duplicate handling:** normalized URLs and relationship merging reduce duplicate records during migration.
- **Safe tier transitions:** over-limit local libraries should retain existing records while restricting new saves; limits are not a reason to delete a user's library.
- **Extension consistency:** capture and main-app access use shared storage-mode rules.
- **Responsive loading:** pagination, batched migration work, retry helpers and lifecycle refresh reduce unnecessary loading work.
- **External dependencies:** platform metadata and embed behavior can change independently of the app.

## Validation boundary

The app has a verified public App Store listing. The engineering validation notes below describe the reviewed source documentation, not a current audit of the distributed release.

This summary describes documented architecture and intended migration behavior. Some source documents mix implementation details with recommended flows. It does not establish that every transition has passed current end-to-end testing, nor does it claim measured performance or complete offline cloud synchronization.
