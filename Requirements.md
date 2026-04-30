# Requirements

## User

- Flashback: "On This Day" view
- Calendar: view past "On This Day" events
- Monthly recap
- Season recap
- Yearly recap
- Notification: email with deep link
- UI: Story navigation — tap/swipe left/right, hold to pause and reveal metadata
- UI: Live Photos support (`.HEIC` + `.MOV` pair)
- Allow user to star, like, or hide photos in the slideshow (influences flashbacks)

## Core

- Ingestion: extract EXIF metadata
- Ingestion: compute XXHash64 of file for identity and move tracking
- Ingestion: create proxies (HEIC/RAW → JPEG, 4K HEVC → 720p H.264)
- Periodic deduplication scans
- Detect bursts → handle rapid-fire sequences as one image
- Detect image orientation from EXIF if possible

## System

- Regularly reconcile the DB with the NAS → soft-delete missing files (allow users to view and clean up soft-deleted items)
- Login mechanism
- Multiple users: assign NAS root paths per user; new users can choose from unassigned paths
- Read-only safety: originals are never modified
