# Self-Hosting

## Prerequisites

- **Docker** and **Docker Compose** (v2)
- A NAS or local folder containing your photos and videos, mountable as a host path
- A host directory for proxy cache (SSD recommended)
- Optional: Intel, NVIDIA, or AMD GPU for hardware-accelerated video transcoding

---

## Quick start

```bash
# 1. Copy the environment template
cp src/.env.example src/.env

# 2. Fill in your values (see Configuration reference below)
#    Required: DB_PW, JWT_SECRET, DOCKERHUB_USERNAME, WORKER_USER

# 3. Edit docker-compose.yml — replace the placeholder NAS path:
#    /path/to/your/nas  →  your actual NAS mount path

# 4. Start all containers
docker-compose -f src/docker-compose.yml up -d
```

The API is available on port `8080`. The first user to register becomes the bootstrap admin and does not need an invite token. All subsequent users must be invited by an admin.

---

## Multi-user setup

**A single Worker handles all users by default.** No extra configuration is needed — the Worker discovers all registered users and their NAS paths from the database on startup, then crawls each in round-robin order.

Each user's NAS folder must be mounted into the single Worker container. If all users share one NAS root, one mount is enough:

```yaml
anichron-worker:
  volumes:
    - /nas:/data/originals:ro          # all users' folders under one root
    - ${BASE_PATH}/anichron/proxy_cache:/data/proxies:rw
```

If users have separate NAS roots, mount them as subdirectories:

```yaml
anichron-worker:
  volumes:
    - /nas/alice:/data/originals/alice:ro
    - /nas/bob:/data/originals/bob:ro
    - ${BASE_PATH}/anichron/proxy_cache:/data/proxies:rw
```

**Dedicated Worker for one user (optional):** Set `WORKER__USER` on a Worker container to pin it to a specific user. This is useful when one user has a very large library and needs a dedicated processor:

```yaml
anichron-worker-alice:
  environment:
    - WORKER__USER=alice@example.com
  volumes:
    - /nas/alice:/data/originals:ro
    - ${BASE_PATH}/anichron/proxy_cache:/data/proxies:rw
```

Each NAS path must belong to exactly one user — sharing a path between users is not supported. See [Deployment Decisions](Deployment-Decisions#adr-11) and [ADR-12](Deployment-Decisions#adr-12) for the rationale.

---

## GPU acceleration

The Worker detects available hardware at startup and selects the best encoder automatically:

1. Intel QuickSync (`h264_qsv`) — requires `/dev/dri` passthrough
2. NVIDIA NVENC (`h264_nvenc`) — requires NVIDIA runtime
3. AMD AMF (`h264_amf`) — requires AMD GPU
4. Software (`libx264`) — always available, no hardware required

If you have no Intel GPU, remove the `devices` block from the worker service in `docker-compose.yml`. The Worker falls back to software encoding without error. See [Deployment Decisions](Deployment-Decisions#adr-5) for details.

---

## Cross-origin deployment

If your UI and API run on **different origins** (e.g. UI on port 3000, API on port 8080), set `CORS__ALLOWED_ORIGINS` on the API container:

```yaml
environment:
  - CORS__ALLOWED_ORIGINS=http://localhost:3000
```

Leave it unset when using a **reverse proxy** on the same origin — the API defaults to `SameSite=Strict` cookies which are more restrictive but do not require a CORS whitelist. See [Deployment Decisions](Deployment-Decisions#adr-1) for the full explanation.

---

## Configuration reference

### `.env` file (required secrets)

| Variable | Required | Description |
|----------|----------|-------------|
| `DB_PW` | Yes | PostgreSQL password for the `anichron_admin` database user |
| `DOCKERHUB_USERNAME` | Yes | Docker Hub username used to pull the API and Worker images |
| `JWT_SECRET` | Yes | Long random string used to sign JWT access tokens. Generate with: `openssl rand -base64 64` |
| `WORKER_USER` | Yes | Email or username of the user this Worker instance processes |
| `BASE_PATH` | Yes | Host base path for volume mounts (e.g. `/mnt/data`) |

### API environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CORS__ALLOWED_ORIGINS` | *(empty)* | Comma-separated list of allowed UI origins. Leave empty for same-origin / reverse proxy deployments |
| `Jwt__AccessTokenMinutes` | `15` | Access token lifetime in minutes |
| `Jwt__RefreshTokenDays` | `30` | Refresh token lifetime in days |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | *(unset)* | Set to enable OpenTelemetry traces and metrics export |

### Worker environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `WORKER__USER` | *(required)* | Email or username of the user this Worker belongs to |
| `WORKER__ROOT` | `/data/originals` | Root path inside the container to scan for media |
| `WORKER__CRAWL_INTERVAL_HOURS` | `4` | How often to run a full NAS crawl, in hours |
| `WORKER__MAX_CONCURRENT_FILES` | `4` | Maximum number of files to process in parallel |
