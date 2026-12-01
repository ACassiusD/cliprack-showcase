# ClipRack engineering notes

[Project overview](README.md) · [Architecture](ARCHITECTURE.md)

These notes describe implementation choices in the reviewed source, which can differ from the currently distributed release.

## Account state is not just a premium flag

Storage depends on whether the user is a guest, signed in, entitled to premium, and finished migrating.

The app resolves those decisions through a shared storage gate and cache. Navigation and data access can ask the same question rather than each implementing their own version of the rules.

For example, a successful purchase does not mean a local library has already been uploaded. The migration state still matters before cloud storage becomes authoritative.

## Uploading a library in batches

The migration upload module accepts storage and network operations as dependencies. It prepares clip payloads, chunks pending records into batches and wraps uploads with retry behavior.

A partial upload creates an important case: the server may already contain some rows when the device retries. Treating every duplicate as a fatal error would prevent progress.

The implementation supports reconciling a duplicate batch, with a per-clip fallback when that operation is unavailable. Successful work is recorded in local migration state so the process can distinguish completed records from pending work.

**Example:** a connection drops during an upgrade. On retry, some clip URLs already exist in the cloud. Duplicate handling reconciles those records instead of requiring the user to remove them manually.

## Categories need their own migration

A clip's category relationships must survive a change of storage. Local category identifiers cannot simply be assumed to match cloud identifiers.

Dedicated category and relationship services handle that work. Deferred extension sync also keeps category aliases and remaps a clip's category identifiers when the corresponding cloud records are available.

This is why library migration is separate from normal gallery rendering: it has ordering and recovery concerns that a screen should not own.

## Saving from the share extension

The extension may run without a fresh cloud session. For supported authentication-degraded saves, pending clips and categories can be retained in shared MMKV storage.

When the main app resumes with a usable cloud session, the deferred-sync service checks storage mode and uploads pending work. It shares an in-flight flush promise to avoid starting overlapping flushes in the same process.

This is a targeted recovery path for extension saves, not a claim that every cloud operation has full offline synchronization.

## Content previews are external dependencies

Different platforms expose different metadata, thumbnails and playback options. ClipRack separates URL handling and source-specific metadata work from library storage.

A saved link can remain useful even when an embed is unavailable. Expired thumbnails, inaccessible posts and platform changes need refresh or fallback behavior rather than assuming every source behaves like a hosted video file.

## Testing approach

Vitest tests exercise migration uploads, interrupted runs, duplicate handling, category remapping and merge utilities. Network and storage dependencies in the upload module can be replaced with test implementations, allowing error cases to be reproduced without a device or live backend.

These tests complement native testing of the share sheet, account changes and purchase flows. No throughput benchmark or current passing test count is claimed here.
