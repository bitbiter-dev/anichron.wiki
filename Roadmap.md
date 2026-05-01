# Anichron — Roadmap

This document defines the Epics and Work Items required to deliver a fully functional Anichron system. Work Items within each Epic are roughly ordered by dependency — complete earlier items before later ones.

---

## Epic 1: Foundation & Infrastructure

Establish the skeleton that every other Epic builds on.

| # | Work Item | Notes |
|---|-----------|-------|
| 1.1 | Set up solution structure (`Core`, `API`, `Worker`, `Infrastructure` projects) | Follow clean architecture layout from `solution-overview.txt` |
| 1.2 | Define all domain entities with Fluent API configuration in `AnichronDbContext` | `MediaAsset`, `Metadata`, `ProxyFile`, `Burst`, `AssetInteraction`, `UserStorageConfig`, `User` — no data annotations |
| 1.3 | Configure EF Core with PostgreSQL + NodaTime | Use `Npgsql.EntityFrameworkCore.PostgreSQL.NodaTime`; never use `DateTime` |
| 1.4 | Apply all database indexes | Composite `(month, day)`, filtered `is_soft_deleted`, unique `content_hash`, composite `(user_id, asset_id)` on interactions |
| 1.5 | Add EF Core migrations for initial schema | |
| 1.6 | Configure `appsettings.json` and environment variable wiring for DB connection | Read from `POSTGRES_CONNECTION__*` env vars / Docker secrets |
| 1.7 | Set up `docker-compose.yml` with `anichron-db`, `anichron-api`, `anichron-worker` | Volume mounts: `/data/originals` (`:ro`), `/data/proxies` (`:rw`/`:ro`) |
| 1.8 | Add multi-stage Dockerfiles for API (Alpine) and Worker (Noble + FFmpeg + intel-media-va-driver) | Worker must not use Alpine — QuickSync requires Noble |
| 1.9 | Configure GitHub Actions CI/CD to build and tag API + Worker images in parallel | `.github/workflows/ci.yml`; see [Versioning and Releases](Versioning-and-Releases) for the tagging scheme |
| 1.10 | Add `Anichron.UI` project scaffold (Next.js / React) | Connect to API container only |

---

## Epic 2: User Management & Authentication

Enable multiple self-hosted users with isolated state.

| # | Work Item | Notes |
|---|-----------|-------|
| 2.1 | Implement user registration with hashed passwords | bcrypt or Argon2 |
| 2.2 | Implement login and session/token management | JWT or cookie-based auth |
| 2.3 | Protect all API endpoints with authentication middleware | |
| 2.4 | Implement `UserStorageConfig` assignment — new user picks from unassigned NAS paths | Enforce unique constraint on `(StorageConfigId, FilePath)` |
| 2.8 | Add CORS middleware with configurable `AllowedOrigins` whitelist | Env var: `CORS__ALLOWED_ORIGINS`; cookie falls back to `SameSite=Strict` when empty; see [ADR-1](Architecture-Decisions#adr-1) |
| 2.9 | Implement admin-invite registration flow | `Invite` entity; admin creates single-use token; register endpoint validates and consumes token; see [ADR-6](Architecture-Decisions#adr-6) |
| 2.5 | Allow multiple Worker instances, each bound to one `UserStorageConfig` | |
| 2.6 | Ensure `AssetInteraction` records are always scoped to a single user | Never leak one user's interactions to another |
| 2.7 | Add user settings page (UI) | Change password, manage storage paths |

---

## Epic 3: Media Ingestion Pipeline (Worker)

Crawl the NAS, extract metadata, compute hashes, generate all proxy types.

| # | Work Item | Notes |
|---|-----------|-------|
| 3.1 | Implement NAS folder crawler — discover new and changed files | Configurable interval via `Worker:CrawlIntervalHours` (default 4 h); immediate crawl on startup; bounded-concurrency pipeline via `Channel<T>`; see [ADR-4](Architecture-Decisions#adr-4), [ADR-8](Architecture-Decisions#adr-8) |
| 3.2 | Extract EXIF metadata via ImageSharp / ExifLib | Populate `Metadata`: dimensions, GPS, camera make/model, orientation (degrees), color space |
| 3.3 | Normalise image orientation from EXIF tag to `0 / 90 / 180 / 270` degrees | Store on `Metadata.orientation_degrees` |
| 3.4 | Compute XXHash64 `content_hash` for each file | Used for move tracking and deduplication |
| 3.5 | Detect Live Photo pairs (`.HEIC` + `.MOV`) and link via `live_photo_pair_id` | `.HEIC` is parent; `.MOV` is child |
| 3.6 | Detect burst sequences (rapid-fire photos) and group into a `Burst` record | Set `primary_asset_id` as cover photo |
| 3.7 | Generate JPEG thumbnail proxy (ImageSharp) | Write to `/data/proxies/{id[0:2]}/{id[2:]}/thumbnail.jpg`; record as `ProxyFile` with type `thumbnail`; see [ADR-2](Architecture-Decisions#adr-2) |
| 3.8 | Generate JPEG preview proxy (full-width, compressed) | Path: `.../preview.jpg`; record as `ProxyFile` with type `preview` |
| 3.9 | Generate blurhash string | Path: `.../blurhash.txt`; record as `ProxyFile` with type `blurhash` |
| 3.10 | Transcode video to 720p H.264 via FFmpeg | Runtime GPU detection: QuickSync → NVENC → AMF → libx264; path: `.../video_720p.mp4`; see [ADR-5](Architecture-Decisions#adr-5) |
| 3.11 | Persist `MediaAsset` + `Metadata` + `ProxyFile` records in a single DB transaction | Worker is the only writer |
| 3.12 | Skip already-ingested files (match on `content_hash`) | |

---

## Epic 4: NAS Reconciliation & Data Health (Worker)

Keep the database consistent with the physical state of the NAS.

| # | Work Item | Notes |
|---|-----------|-------|
| 4.1 | Implement periodic reconciliation scan — compare DB records against current NAS filesystem | |
| 4.2 | Soft-delete `MediaAsset` records whose files are missing from NAS | Set `is_soft_deleted = true`; preserve all `AssetInteraction` records |
| 4.3 | Detect moved/renamed files via `content_hash` match and update `file_path` instead of re-ingesting | |
| 4.4 | Implement periodic deduplication scan — flag duplicate hashes across storage configs | |
| 4.5 | Restore soft-deleted record when file reappears at any path | Clear `is_soft_deleted`; update `last_seen_on_nas` |

---

## Epic 5: API — Queries & File Serving

Expose read-optimised endpoints consumed by the UI.

| # | Work Item | Notes |
|---|-----------|-------|
| 5.1 | Implement "On This Day" endpoint — return assets matching today's `month` and `day` across all prior years | Leverage composite `(month, day)` index; hidden assets excluded; starred assets always included and sorted first per year; see [ADR-3](Architecture-Decisions#adr-3) |
| 5.2 | Implement Calendar endpoint — list days that have memories for a given month/year | |
| 5.3 | Implement Monthly Recap endpoint — aggregate assets for a given month | |
| 5.4 | Implement Seasonal Recap endpoint — aggregate assets for a given season | |
| 5.5 | Implement Yearly Recap endpoint — aggregate assets for a given year | |
| 5.6 | Implement proxy file serving endpoint (thumbnail, preview, video) | Serve from `/data/proxies` SSD |
| 5.7 | Implement on-demand original file serving endpoint | Stream from `/data/originals` NAS |
| 5.8 | Implement DTO mapping for all response types | Never expose internal EF entities directly |
| 5.9 | Implement user interaction endpoints: star, like, hide | Write to `AssetInteraction`; scoped to authenticated user; liking sets `DisplayWeight = 2.0`; hiding excludes asset from all flashback queries; see [ADR-3](Architecture-Decisions#adr-3) |
| 5.10 | Implement soft-deleted asset listing and cleanup endpoint | Allow users to view and permanently delete soft-deleted items |
| 5.11 | Apply global soft-delete query filter to all asset-returning queries | Hidden by default via EF Core global filter |

---

## Epic 6: Flashback UI — Core Experience

The central user-facing feature: Instagram Story-style memory navigation.

| # | Work Item | Notes |
|---|-----------|-------|
| 6.1 | Implement "On This Day" landing screen — group memories by year | |
| 6.2 | Implement story player: tap right/left to advance/rewind | |
| 6.3 | Implement hold-to-pause gesture | Pause auto-advance; reveal metadata overlay |
| 6.4 | Display Live Photo: auto-play `.MOV` on hold | |
| 6.5 | Display star / like / hide action buttons within story player | Send interaction to API on tap |
| 6.6 | Pre-fetch next memory in sequence for seamless playback | Client-side fetch queue |
| 6.7 | Show blurhash placeholder while full proxy loads | Decode blurhash client-side |
| 6.8 | Handle burst groups as a single story card with swipeable sub-frames | |

---

## Epic 7: Recaps & Calendar

Surfaces memories beyond the daily flashback.

| # | Work Item | Notes |
|---|-----------|-------|
| 7.1 | Implement Calendar view — monthly grid with dots on days that have memories | Tap day to enter Flashback story for that date |
| 7.2 | Implement Monthly Recap view — scrollable gallery of the month's memories | |
| 7.3 | Implement Seasonal Recap view — Spring / Summer / Autumn / Winter groupings | |
| 7.4 | Implement Yearly Recap view — highlight reel for a full year | |
| 7.5 | Add navigation between recap types from a unified "Memories" hub screen | |

---

## Epic 8: Notifications

Proactively surface flashbacks to users.

| # | Work Item | Notes |
|---|-----------|-------|
| 8.1 | Design email template — "You have memories from X years ago" with thumbnail grid | |
| 8.2 | Implement notification scheduler — trigger daily at a configurable local time per user | |
| 8.3 | Generate deep-link URL to today's flashback in the email | |
| 8.4 | Implement email sending (SMTP / transactional email service) | |
| 8.5 | Add opt-in/opt-out toggle per user | |
| 8.6 | Skip notification if user has no memories for today | |
