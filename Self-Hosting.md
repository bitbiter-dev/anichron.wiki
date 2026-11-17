# Self-Hosting

## Prerequisites

- Docker and Docker Compose
- A folder of photos and videos accessible as a host path
- Optional: Intel, NVIDIA, or AMD GPU for hardware-accelerated video transcoding

---

## Quick start

```bash
# 1. Copy the environment template
cp src/.env.example src/.env

# 2. Fill in your values (see Configuration reference below)
#    Required: DB_PW, WORKER_USER, TZ, BOOTSTRAP_ADMIN_PASSWORD

# 3. Edit docker-compose.yml — replace the placeholder NAS path:
#    /path/to/your/nas  →  your actual mount path

# 4. Start all containers
docker-compose -f src/docker-compose.yml up -d
```

`up` runs the one-shot `anichron-migrate` service first. It migrates the database, creates the [bootstrap admin](#bootstrap-admin) and exits; the API and the Worker start only once it has succeeded. The API itself never touches the database at start-up.

The API is available on port `8080`.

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

## Rate limiting

The API applies a built-in sliding-window rate limit (10 requests / 60 seconds per IP) to the login and registration endpoints. For stronger protection — especially against distributed attacks — configure rate limiting at your reverse proxy as well.

---

## Cross-origin deployment

If your UI and API run on **different origins** (e.g. UI on `app.example.com`, API on `api.example.com`), configure the allowed origins on the API container. The API uses [indexed ASP.NET Core array binding](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/#environment-variables):

```yaml
environment:
  - Cors__AllowedOrigins__0=https://app.example.com
  - Cors__AllowedOrigins__1=https://localhost:3000   # optional second origin
```

When at least one origin is configured:
- The API sends the correct `Access-Control-Allow-Origin` header
- The refresh token cookie switches from `SameSite=Strict` to `SameSite=None` automatically (required for cross-origin cookie sending; still `HttpOnly` and `Secure`)
- `AllowCredentials` is enabled on the CORS policy so the browser attaches the cookie

**Leave all `Cors__AllowedOrigins__*` unset** when using a reverse proxy on the same origin — the API defaults to `SameSite=Strict` which provides stronger CSRF protection and does not require a CORS policy.

---

## Bootstrap admin

When the database contains no users, the `anichron-migrate` step creates a bootstrap admin account. The username and password are read from environment variables on the `anichron-migrate` service, not the API:

| Variable | Default | Notes |
|----------|---------|-------|
| `BOOTSTRAP_ADMIN_USERNAME` | `admin` | Stored lowercased |
| `BOOTSTRAP_ADMIN_PASSWORD` | *(none)* | Required while no user exists; must meet the password policy |

If `BOOTSTRAP_ADMIN_PASSWORD` is unset while no user exists, `anichron-migrate` fails and the API and the Worker do not start. The account is created with `MustChangePassword = true`, so the password must be changed on first login.

**Recommended setup:**

```yaml
anichron-migrate:
  environment:
    - BOOTSTRAP_ADMIN_USERNAME=yourname
    - BOOTSTRAP_ADMIN_PASSWORD=a-strong-random-password
```

Both variables are read only when no users exist, so you can remove them once the admin account is created.

---

## Admin password reset

If you lose access to the admin account, run the migrate step once with `ADMIN_RESET_PASSWORD`:

```bash
docker-compose -f src/docker-compose.yml run --rm -e ADMIN_RESET_PASSWORD=new-password anichron-migrate
```

The step resets the password, sets `MustChangePassword = true`, logs a warning and exits. The password is passed only to that one run, so it does not stay in any container's environment. (Setting the variable on the `anichron-migrate` service in `docker-compose.yml` instead applies it on every `up` until you remove it.)

**If exactly one admin account exists**, it is reset automatically.

**If multiple admin accounts exist**, you must also set `ADMIN_RESET_USERNAME` to identify the target. Without it the step logs an error and skips the reset entirely:

```bash
docker-compose -f src/docker-compose.yml run --rm \
  -e ADMIN_RESET_PASSWORD=new-password -e ADMIN_RESET_USERNAME=alice anichron-migrate
```

---

## Configuration reference

### `app.ini` and environment variables

On first startup the API generates `configuration/app.ini` inside the container's working directory. The JWT signing secret is auto-generated and written there — **no manual secret generation is required.**

Any setting listed below can be placed in `app.ini` instead of (or alongside) environment variables. Environment variables always take precedence over `app.ini` values.

### Required variables

| Variable | Description |
|----------|-------------|
| `DB_PW` | PostgreSQL password for the `anichron_admin` database user |
| `WORKER__USER` | Email or username of the user this Worker instance processes |
| `TZ` | The library's time zone, an IANA id such as `Pacific/Auckland`. It sets "today" for On This Day, and the zone a video recorded only in UTC (most Android phones and cameras) is read in when it has no GPS position. The API and every Worker must have the same value; `docker-compose.yml` passes one `${TZ}` to all of them. Unset, both run in UTC |

### API environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `Cors__AllowedOrigins__0` | *(unset)* | First allowed UI origin (e.g. `https://app.example.com`). Add `__1`, `__2`, … for additional origins |
| `Jwt__AccessTokenMinutes` | `15` | Access token lifetime in minutes |
| `Jwt__RefreshTokenDays` | `60` | Refresh token lifetime in days |

### Migrate step environment variables

`anichron-migrate` runs the API image with the `migrate` argument. Besides the PostgreSQL connection, it reads:

| Variable | Default | Description |
|----------|---------|-------------|
| `BOOTSTRAP_ADMIN_USERNAME` | `admin` | Username for the bootstrap admin (empty DB only) |
| `BOOTSTRAP_ADMIN_PASSWORD` | *(none)* | Password for the bootstrap admin; required while no user exists. Sets `MustChangePassword = true` |
| `ADMIN_RESET_PASSWORD` | *(unset)* | Resets the target admin's password on each run of the step while set |
| `ADMIN_RESET_USERNAME` | *(unset)* | Required when multiple admin accounts exist; identifies which admin to reset |

### Worker environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `WORKER__USER` | *(required)* | Email or username of the user this Worker belongs to |
| `WORKER__ROOT` | `/data/originals` | Root path inside the container to scan for media |
| `WORKER__CRAWL_INTERVAL_HOURS` | `4` | How often to run a full NAS crawl, in hours |
| `WORKER__MAX_CONCURRENT_FILES` | `4` | Maximum number of files to process in parallel |
