# Architecture Decisions

Significant design choices that are costly to reverse, recorded here with context and rationale.

---

## ADR-1 — Cross-origin deployment (CORS + SameSite)

**Decision:** Support same-origin (reverse proxy) and cross-origin (separate ports) deployments without code changes. Behaviour is driven by configuration.

**Context:** The UI (`anichron-ui`) and API (`anichron-api`) run as separate containers, typically on different ports. Browsers treat different ports as different origins. `SameSite=Strict` cookies are silently stripped on cross-origin requests, breaking the refresh token flow.

**Chosen approach:**
- CORS middleware with an `AllowedOrigins` whitelist from config (`CORS__ALLOWED_ORIGINS` env var or `appsettings.json`)
- Cookie set to `SameSite=None; Secure` when origins are configured; falls back to `SameSite=Strict` when `AllowedOrigins` is empty (same-origin / reverse proxy deployment)
- `Secure` flag is omitted on `localhost` (browsers treat localhost as a secure context for `SameSite=None`)

**Why this is secure:** `AllowedOrigins` must never contain `*` when credentials (cookies) are involved — the browser rejects that combination. The whitelist is the security boundary; only listed origins can attach the cookie.

**Configuration reference:**
```
CORS__ALLOWED_ORIGINS=http://localhost:3000       ← local dev
CORS__ALLOWED_ORIGINS=https://photos.myhome.net  ← production without reverse proxy
# Leave unset when using a reverse proxy on the same origin
```

---

## ADR-2 — Proxy file path layout

**Decision:** Proxy files are stored under `/data/proxies/{first2}/{rest}/{type}` where `{first2}` and `{rest}` are derived from the asset's UUID (hex representation), and `{type}` is the proxy type slug.

**Example:**
```
/data/proxies/f3/a1b2c4d5e6f7.../thumbnail.jpg
/data/proxies/f3/a1b2c4d5e6f7.../preview.jpg
/data/proxies/f3/a1b2c4d5e6f7.../video_720p.mp4
/data/proxies/f3/a1b2c4d5e6f7.../blurhash.txt
```

**Rationale:** Keeps all proxy types for one asset in the same directory — easy atomic cleanup when an asset is permanently deleted. Two-level sharding (like git objects) prevents any single directory from growing too large on libraries with hundreds of thousands of assets.

**Proxy type slugs:** `thumbnail`, `preview`, `video_720p`, `blurhash`

**`ProxyFile.FilePath`** stores the path relative to `/data/proxies/` (e.g., `f3/a1b2c4d5.../thumbnail.jpg`). The serving endpoint prepends the base path.

---

## ADR-3 — Interaction influence on flashbacks

**Decision:** `AssetInteraction` state affects which assets appear in flashback queries as follows:

| State | Effect |
|-------|--------|
| `hidden = true` | Asset is **always excluded** from all flashback queries. Applied as a global filter alongside the soft-delete filter. |
| `starred = true` | Asset is **always included** and **sorted first** within its year group in the On This Day view. |
| `liked = true` | Asset receives a **higher display weight** — it appears more frequently when the same date has many candidates across years. Weight is stored on `AssetInteraction.DisplayWeight` (float, default `1.0`; liked assets promoted to `2.0`). |

**Implementation note:** `hidden` exclusion is enforced at the query layer (additional global filter on `AssetInteraction`). `starred` and `liked` affect sort order / candidate selection in Epic 5 queries; they do not change the data model structure.

**`AssetInteraction` additions needed before Epic 5:**
- `DisplayWeight float` column (default `1.0`; set to `2.0` when liked)

---

## ADR-4 — Worker crawl schedule

**Decision:** The Worker runs a crawl on a configurable interval, controlled via `appsettings.json` or environment variable. Default: every 4 hours.

**Configuration key:** `Worker:CrawlIntervalHours` (integer). Override via env var `WORKER__CRAWL_INTERVAL_HOURS`.

**Behaviour:** On startup the Worker performs an immediate crawl, then sleeps for the configured interval, then repeats indefinitely. No external scheduler required.

**Rationale:** A configurable interval inside the process is the simplest model for self-hosted deployments. Users can adjust frequency without redeploying. Continuous filesystem watching is unreliable over NFS/SMB network mounts.

---

## ADR-5 — GPU acceleration and multi-architecture support

**Decision:** The Worker detects available hardware acceleration at runtime and selects the best available encoder. A single Docker image is published for each supported architecture; there are no separate "gpu" and "no-gpu" image variants.

**Encoder selection priority:**
1. Intel QuickSync (`h264_qsv`) — if `/dev/dri` is available and the driver responds
2. NVIDIA NVENC (`h264_nvenc`) — if an NVIDIA GPU is present
3. AMD AMF (`h264_amf`) — if an AMD GPU is present
4. Software (`libx264`) — fallback, always available

**Multi-architecture builds:** CI publishes `linux/amd64` and `linux/arm64` manifests under the same image tag. The Worker base image (`noble`) and its dependencies must be available for both architectures.

**Intel media driver note:** `intel-media-va-driver` is only installed on `amd64` builds; it is omitted from the `arm64` layer. The runtime detection path handles this gracefully.

**`/dev/dri` passthrough in `docker-compose.yml`:** Users who want GPU acceleration must add the device passthrough manually; omitting it causes the Worker to fall back to software encode without error.
