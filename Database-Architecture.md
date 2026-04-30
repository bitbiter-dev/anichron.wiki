# Database Architecture

## Architectural Decisions

### Temporal Query Optimisation

To avoid expensive `EXTRACT` functions at runtime, the `MediaAsset` table stores `month` and `day` as separate integer columns. This allows the "On This Day" feature to run as a direct index lookup rather than a full table scan.

### Self-Referencing Pairs (Live Photos)

`live_photo_pair_id` is a self-referencing foreign key within the `MediaAsset` table.

- **Design:** The high-res photo (`.HEIC`) acts as the parent, pointing to its video counterpart (`.MOV`).
- **Benefit:** Ensures data integrity — the system knows an asset is a Live Photo only if its valid video pair exists.

### Burst Encapsulation

A dedicated `Burst` table decouples group logic from individual assets.

- **Primary Asset:** `primary_asset_id` identifies the "cover" photo shown in the UI.
- **Scalability:** Prevents property duplication across 10+ photos in a single burst.

### Soft-Delete Strategy

The `is_soft_deleted` flag combined with `last_seen_on_nas` enables a reconciliation workflow. If a file is missing during a NAS scan it is marked soft-deleted rather than purged, preserving all user interactions (likes/stars) if the file is later restored.

---

## Indexing Strategy

| Index Type | Columns | Purpose |
|------------|---------|---------|
| **Composite** | `month`, `day` | Powers the core "On This Day" flashback query. |
| **Filtered** | `is_soft_deleted = false` | Excludes trashed files from all active gallery queries. |
| **Unique** | `storage_config_id`, `file_path` | Prevents duplicate records for the same file per user root. |
| **B-Tree** | `content_hash` | Move tracking — identifies renamed/moved files instantly via hash. |
| **Unique** | `user_id`, `asset_id` (on `AssetInteraction`) | Enforces one interaction record per user per asset. |

---

## Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ USER_STORAGE_CONFIG : "has"
    USER ||--o{ ASSET_INTERACTION : "performs"

    USER_STORAGE_CONFIG ||--o{ MEDIA_ASSET : "contains"

    MEDIA_ASSET ||--|| METADATA : "describes"
    MEDIA_ASSET ||--o{ PROXY_FILE : "has"
    MEDIA_ASSET ||--o{ ASSET_INTERACTION : "receives"
    MEDIA_ASSET ||--o| MEDIA_ASSET : "paired with (Live Photo MOV)"

    BURST ||--o{ MEDIA_ASSET : "groups"

    BURST {
        guid id PK
        guid primary_asset_id FK
        datetime created_at
    }

    MEDIA_ASSET {
        guid id PK
        guid storage_config_id FK
        guid burst_id FK
        guid live_photo_pair_id FK
        string file_path "UQ per StorageConfig"
        string content_hash "IX"
        datetime date_captured
        int month "IX_Composite"
        int day "IX_Composite"
        int year
        string media_type
        boolean is_soft_deleted "IX_Filtered"
        datetime last_seen_on_nas
    }

    METADATA {
        guid asset_id PK "FK to MEDIA_ASSET"
        int width
        int height
        int orientation_degrees
        float latitude
        float longitude
        string camera_make
        string camera_model
        float duration_seconds
        string color_space
    }

    PROXY_FILE {
        guid id PK
        guid asset_id FK
        string proxy_path
        string proxy_type
        int size_bytes
    }

    ASSET_INTERACTION {
        guid id PK
        guid user_id FK
        guid asset_id FK
        boolean is_starred
        boolean is_liked
        boolean is_hidden
        datetime last_viewed
        int view_count
    }

    USER_STORAGE_CONFIG {
        guid id PK
        guid user_id FK
        string root_path
        boolean is_active
    }

    USER {
        guid id PK
        string username "UQ"
        string email "UQ"
        string password_hash
    }
```

---

## Storage & Interaction Design

- **Hash-Based Identity:** `content_hash` (XXHash64) is the primary identifier for file identity, making the system resilient to NAS renames and moves.
- **Interaction Isolation:** `AssetInteraction` stores user-specific state (likes/stars). Multiple users can share the same NAS root while keeping their "Favourites" lists completely private.
- **Proxy Decoupling:** `ProxyFile` entries allow the system to serve small, web-ready assets (JPEG/H.264) from fast local SSD, keeping the NAS idle until high-res access is explicitly requested.
