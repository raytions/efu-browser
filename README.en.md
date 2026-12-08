# Everything File Browser

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://raytions.github.io/efu-browser/"><img src="https://img.shields.io/badge/demo-GitHub%20Pages-2088FF?logo=github&logoColor=white" alt="Online demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow.svg" alt="MIT License"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/node-%3E%3D20-339933?logo=nodedotjs&logoColor=white" alt="Node.js >= 20"></a>
  <a href="Dockerfile"><img src="https://img.shields.io/badge/docker-ready-2496ED?logo=docker&logoColor=white" alt="Docker"></a>
  <img src="https://img.shields.io/badge/frontend-zero%20build-lightgrey" alt="Zero-build frontend">
</p>

<p align="center">
  <strong>A zero-build static web browser for Everything <code>.efu</code> file lists</strong><br>
  Self-host it as a Linux / NAS filename search tool, with dual Scans modes (demo / real).
</p>

<p align="center">
  <img src="docs/screenshots/overview.png" alt="EFU Browser light / dark UI preview" width="92%">
</p>

<p align="center">
  <a href="https://raytions.github.io/efu-browser/">Live demo</a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#security-and-snapshot-boundaries">Security</a> ·
  <a href="#license">MIT</a>
</p>

---

EFU is a platform-neutral interchange format. On Linux, indexes are produced by the `gdu` scan pipeline. On Windows, keep using Everything or EFUtool to export `.efu` files, then import them in the browser or drop them into a protected index directory. GitHub Pages static hosting and local `.efu` import remain fully supported.

```text
Local Linux directory / mounted SMB or NFS share
  → gdu (open-source disk usage scanner, verified v5.39.0)
  → scripts/efu-scan.mjs (validation, path-prefix mapping, EFU conversion, atomic publish)
  → same-origin HTTP: /indexes/*.efu, config.json (and optional controlled /api/scans)
  → efu-browser parses, searches, sorts, paginates, and browses directories
```

## Contents

- [Features](#features)
- [Quick start](#quick-start)
  - [Option 1: Scheduled CLI scan + static web](#option-1-scheduled-cli-scan--static-web)
  - [Option 2: Self-hosted real mode](#option-2-self-hosted-real-mode)
- [Environment variables](#environment-variables)
- [Controlled Scans API](#controlled-scans-api)
- [Scheduled scans](#scheduled-scans)
- [`efu-scan.mjs` CLI](#efu-scanmjs-cli)
- [Mode comparison](#mode-comparison)
- [GitHub Pages and Windows](#github-pages-and-windows)
- [Security and snapshot boundaries](#security-and-snapshot-boundaries)
- [Development](#development)
- [License](#license)

---

## Features

### Zero-build static frontend

Plain HTML / CSS / JS. Works at the site root and under the GitHub Pages `/efu-browser/` subpath. Theme follows system / light / dark (neutral dark palette inspired by [freellmapi](https://github.com/tashfeenahmed/freellmapi)). Search supports fuzzy, glob, and regex, plus `file:` / `path:` / `!` syntax, column visibility, and double-click to copy a path.

### Optional server indexes

Declare one or more same-origin `.efu` snapshots in `config.json` without rebuilding the frontend. Supports switching, reload, HTTP `Last-Modified` snapshot timestamps, keeping the previous result on failure, and race-safe fast switching. An empty default config requests neither `.efu` files nor `/api/scans`.

### Dual Scans modes (`SCANS_MODE=demo|real`)

| Mode | When to use | Behavior |
| --- | --- | --- |
| **Demo (`demo`)** | Default / GitHub Pages | In-browser mock only. Prominently labeled: “Demo mode: this is a simulated scan and will not access your device, server, or NAS.” Uses fictional snapshots `demo/demo-before.efu` (5 rows) and `demo/demo-after.efu` (6 rows, adds `demo-slide-003.svs`). **Never requests** `/api/scans` or `/api/scan-roots`. |
| **Real (`real`)** | Self-hosted Docker / Node | Talks to a separate controlled scan API (`scripts/scans-service.mjs`). Browse and pick scan directories under admin-authorized `allowedRoots`, and configure excludes / export prefix / EFU filename. Saving or deleting tasks requires `SCANS_ALLOW_MANAGE=true`; triggering a scan requires `SCANS_ALLOW_TRIGGER=true`. If the backend is unavailable, the UI shows a readable error and **never falls back to demo mode**. |

### Linux / NAS → EFU adapter (`scripts/efu-scan.mjs`)

- Reuses `gdu` (verified `v5.39.0`) for apparent file size (`Size`) and mtime (`Date Modified`, Windows FILETIME).
- Strictly checks exit code, stderr, `gdu` logs, and JSON `read_error` flags. Permission errors or truncated output are never published as a snapshot.
- Directory-prune excludes (`--exclude`), dual mount-point checks via `/proc/self/mountinfo` (`--require-mount`), boundary-safe export path prefix rewrite (`--export-prefix`), and atomic publish (same-directory tempfile + `fsync` + `rename`).

---

## Quick start

### Option 1: Scheduled CLI scan + static web

Default `SCANS_MODE=demo`. Use this when a scheduler produces snapshots and the web UI only searches them.

#### 1. Install `gdu` (v5.39.0+) and Node.js (>= 20)

```bash
curl -fsSL https://github.com/dundee/gdu/releases/download/v5.39.0/gdu_linux_amd64_static.tgz \
  | tar -xz -C /tmp
sudo install -m 0755 /tmp/gdu_linux_amd64_static /usr/local/bin/gdu
gdu --version
```

> [!NOTE]
> From `gdu v5.39.0`, JSON export natively marks unreadable directories with `"read_error": true`. The adapter also checks the `gdu` log file, exit code, and JSON structure so a partial scan cannot silently replace a good snapshot.

#### 2. Scan a directory and atomically publish an EFU snapshot

Example for `/mnt/nas/projects`:

```bash
mkdir -p ./indexes

node scripts/efu-scan.mjs \
  --root /mnt/nas/projects \
  --output ./indexes/projects.efu \
  --exclude .snapshot \
  --exclude @eaDir \
  --require-mount /mnt/nas \
  --export-prefix '\\nas\projects'
```

#### 3. Prepare runtime web config

No frontend rebuild required. Start from [`deploy/config.example.json`](deploy/config.example.json):

```json
{
  "defaultIndex": "projects",
  "indexes": [
    {
      "id": "projects",
      "name": "NAS projects",
      "url": "indexes/projects.efu"
    }
  ]
}
```

#### 4. Start the same-origin web container

```bash
EFU_INDEX_DIR=./indexes \
EFU_CONFIG_FILE=./deploy/config.example.json \
  docker compose -f docker-compose.env.yml up -d --build
```

Listens on `127.0.0.1:8080` by default. Open <http://127.0.0.1:8080> (or the URL behind an authenticating reverse proxy) to search the NAS projects index.

---

### Option 2: Self-hosted real mode

> [!IMPORTANT]
> Scans can still be driven by the system scheduler. In real mode, an authenticated web UI can also pick server directories, create / trigger tasks, and open results — but only inside admin-authorized `allowedRoots`. GitHub Pages demo mode **never** touches a real filesystem.

#### 1. Enable `SCANS_MODE=real` and `allowedRoots`

```bash
mkdir -p ./config ./indexes
cp deploy/scans.example.json ./config/scans.json
cp .env.example .env
```

Set the following in `.env` (see [`.env.example`](.env.example) for the full list):

```bash
SCANS_MODE=real
SCANS_API_BASE=/api/scans
SCANS_ALLOWED_ROOTS=/mnt/nas          # admin-authorized scan-root allowlist
SCANS_ALLOW_TRIGGER=true              # default false (backend forces 403)
SCANS_ALLOW_MANAGE=true               # default false (enables web task CRUD)
SCANS_CONFIG_DIR=./config
SCANS_CONFIG_MOUNT_MODE=rw            # keep ro for read-only viewing; use rw when manage is on
SCANS_TASKS_FILE=/config/scans.json
SCANS_INDEX_DIR=/app/indexes
EFU_GDU_BIN=/usr/local/bin/gdu
NAS_SOURCE_DIR=/mnt/nas
```

```bash
docker compose -f docker-compose.env.yml --profile real-scans up -d --build
```

#### 2. Controlled task config (`/config/scans.json`)

See [`deploy/scans.example.json`](deploy/scans.example.json):

```json
{
  "allowedRoots": ["/mnt/nas"],
  "tasks": [
    {
      "id": "projects",
      "name": "NAS projects",
      "root": "/mnt/nas/projects",
      "allowedRoot": "/mnt/nas",
      "mountPoint": "/mnt/nas",
      "excludes": [".snapshot", "@eaDir"],
      "exportPrefix": "\\\\nas\\projects",
      "outputName": "projects.efu",
      "enabled": true
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `allowedRoots` / `SCANS_ALLOWED_ROOTS` | Admin-authorized scan-root allowlist. Precedence: env var > top-level `allowedRoots` in `scans.json` > initial task `allowedRoot`. The env var is a read-only authority boundary and cannot be changed via the web API. |
| `id` | Stable, URL-safe identifier (letters, digits, `.`, `_`, `-`). If omitted on create, derived from `outputName` without `.efu`. |
| `name` | Display name in the UI. |
| `root` | Absolute path with no `..` traversal, under or equal to an authorized `allowedRoot`. Enforced on create / update and before every run, with `realpath` to block symlink escape. |
| `mountPoint` | Optional absolute path, passed to `efu-scan.mjs --require-mount` (checked before scan and before publish via `/proc/self/mountinfo`). |
| `excludes` | String array, forwarded to repeatable `--exclude`, pruned during the `gdu` walk. |
| `exportPrefix` | Optional. Rewrites EFU path prefixes only (e.g. `\\nas\projects`). Does not change where the scan runs. |
| `outputName` | Safe `.efu` filename only (no path separators or `..`). Output is strictly confined to `SCANS_INDEX_DIR`. Defaults to `${id}.efu` if `id` is set and this field is omitted. |
| `enabled` | Boolean. Disabled tasks are rejected by the backend (`403`). |

#### 3. Pick a directory, create a task, and open the result

1. Open <http://127.0.0.1:8080/#/scans> (in production, only after reverse-proxy auth).
2. The page header clearly shows “Real mode” and the current `SCANS_ALLOW_TRIGGER` / `SCANS_ALLOW_MANAGE` state.
3. When `SCANS_ALLOW_MANAGE=true`, click “Add scan target” in the top-right:
   - Choose a root from authorized `allowedRoots` (`GET /api/scan-roots`);
   - Click into subdirectories (or “Up one level”) to locate the scan target (`GET /api/scan-roots/:rootId/entries?path=...` lists the next directory level only — no regular files or file contents);
   - Fill in name, EFU filename, excludes, and optional export prefix, then “Save as scan task” (`POST /api/scans`, atomically writes `scans.json` after validation).
4. Each task card shows name, `root`, excludes, status, last success time, entry count, and a redacted error summary. “Scan now” → `POST /api/scans/:id/run` → the backend runs `node scripts/efu-scan.mjs` with an argument array (a second trigger while running returns `409`).
5. A finished scan **does not** overwrite the index currently open in Browser. Click “Open result” to jump back and load the new snapshot from same-origin `/indexes/{outputName}` (default `/indexes/{id}.efu`).
6. “Delete task” → confirm → `DELETE /api/scans/:id`. Only the task definition is removed; **historical `.efu` snapshots are kept**.
7. If the scan backend is down, the page shows a readable error and **does not fall back to demo mode or synthetic data**.

#### 4. `/api/*` trust boundary and reverse-proxy protection

**Container and network isolation**

- `efu-browser` (Web / Nginx) mounts `./indexes:/app/indexes:ro` and `/config/config.json:ro` only. It **does not** mount the raw NAS directory, and binds to `127.0.0.1:8080` by default.
- `efu-scanner` (scan API) runs as non-root `node`. NAS is `/mnt/nas:ro`; indexes are `/app/indexes:rw`. The config directory is `/config:rw` only when `SCANS_ALLOW_MANAGE=true`. **No host port is published**; Nginx proxies it on the internal network.
- Directory listing returns only the next subdirectory level under `allowedRoots`. Absolute paths, `..` traversal, and out-of-bound symlinks are rejected. File contents are never returned.
- Failed-scan error responses are always redacted: no raw `gdu` stderr, no environment variables, no paths outside `allowedRoots`.

**Reverse-proxy auth example (Nginx)**

In production, authenticate the entire site at the ingress proxy — including `/config.json`, `/indexes/`, `/api/scans`, and `/api/scan-roots` (Basic Auth / Authelia / Authentik / Tailscale):

```nginx
server {
    listen 443 ssl;
    server_name nas-search.internal.example;

    auth_basic "EFU Browser";
    auth_basic_user_file /etc/nginx/.htpasswd_efu;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### 5. Scheduled scans and on-demand triggers together

- `scripts/efu-scan.mjs` publishes with a same-directory random tempfile + `fsync` + atomic `rename`.
- Keep unattended updates on `systemd timer` or `cron`. Use the web “Scan now” button as an on-demand supplement. Concurrent writes to the same `/indexes/*.efu` will not leave a half-written snapshot. Stagger windows so the same tree is not scanned twice and burning NAS I/O.

---

## Environment variables

The Docker entrypoint merges `SCANS_MODE` into runtime `/config.json` and enables Nginx reverse-proxy for `/api/scans` and `/api/scan-roots` only in `real` mode (both return `404` in `demo`).

| Variable | Default | Description |
| --- | --- | --- |
| `SCANS_MODE` | `demo` | `demo` (in-browser mock, no `/api/*` requests) or `real` (controlled scan API). |
| `SCANS_API_BASE` | `/api/scans` | `real` mode only. Same-origin API prefix for the frontend and the server. Directory browsing is derived as `/api/scan-roots`. |
| `SCANS_ALLOWED_ROOTS` | (from `scans.json`) | Admin scan-root allowlist (comma-separated or JSON array). Read-only authority boundary; the web API cannot change it. |
| `SCANS_ALLOW_TRIGGER` | `false` | Whether `POST /api/scans/:id/run` may start a scan. `false` → backend `403`. |
| `SCANS_ALLOW_MANAGE` | `false` | Whether web `POST` / `PATCH` / `DELETE` may manage tasks. `false` → backend `403`. |
| `SCANS_TASKS_FILE` | `/config/scans.json` | Controlled task file the scan service reads and (when manage is on) persists. |
| `SCANS_INDEX_DIR` | `/app/indexes` | Controlled EFU output directory. Every `outputName` must be a safe filename strictly inside this directory. |
| `EFU_GDU_BIN` | `gdu` (`/usr/local/bin/gdu` in the container) | Path to the `gdu` binary, resolved the same way as `scripts/efu-scan.mjs`. |

---

## Controlled Scans API

Implemented in `scripts/scans-service.mjs`.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/scan-roots` | Authorized roots `{ mode: "real", roots: [{ id, name, path }] }`. |
| `GET` | `/api/scan-roots/:rootId/entries?path=...` | Next subdirectory level under that allowed root. Rejects absolute paths, `..` traversal, and out-of-bound symlinks. No regular files or file contents. |
| `GET` | `/api/scans` | `{ mode: "real", allowTrigger, allowManage, tasks }` (name, `root`, excludes, status, last success, entry count, redacted error summary, same-origin `indexUrl`). |
| `POST` | `/api/scans` | Create a task. `SCANS_ALLOW_MANAGE=false` → `403`. Validates `root` is inside `allowedRoots` with no traversal / symlink escape. Atomically writes `scans.json`. |
| `PATCH` | `/api/scans/:id` | Update a task. Returns `409` while running. |
| `DELETE` | `/api/scans/:id` | Delete the task definition. Returns `409` while running. Does not delete historical `.efu` snapshots. |
| `POST` | `/api/scans/:id/run` | Run an enabled task. Unauthorized or disabled → `403`; already running → `409`; accepted → `202`. |
| `GET` | `/api/scans/:id/status` | Single-task run status. |
| `GET` | `/api/scans/:id/index-url` | Same-origin EFU URL and whether the snapshot exists. |

**Restart recovery**: run state is persisted at `${SCANS_INDEX_DIR}/.scans-state.json` (Nginx allows `*.efu` only and denies this file). After a restart, leftover `running` status is recovered as `failed` so the task can be triggered again.

---

## Scheduled scans

Prefer the system scheduler for unattended updates. In self-hosted real mode you can also trigger configured tasks through the protected Scans API. GitHub Pages demo mode does not access a real filesystem.

### systemd timer (recommended)

Minimal-privilege templates live in [`deploy/efu-scan.service`](deploy/efu-scan.service) and [`deploy/efu-scan.timer`](deploy/efu-scan.timer) (`ReadOnlyPaths=/mnt/nas/projects`, `ReadWritePaths=/srv/efu-browser/indexes`):

```bash
sudo cp deploy/efu-scan.service deploy/efu-scan.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now efu-scan.timer
sudo systemctl start efu-scan.service
journalctl -u efu-scan.service -n 20 --no-pager
```

### cron

```cron
0 3 * * * /usr/bin/node /opt/efu-browser/scripts/efu-scan.mjs --root /mnt/nas/projects --output /srv/efu-browser/indexes/projects.efu --exclude .snapshot --exclude @eaDir --require-mount /mnt/nas --export-prefix '\\nas\projects' >> /var/log/efu-scan.log 2>&1
```

---

## `efu-scan.mjs` CLI

| Flag | Description |
| --- | --- |
| `--root <dir>` | **Required.** Scan root. |
| `--output <file>` | **Required.** Destination `.efu` path. A tempfile is created in the same directory and atomically replaced with `fsync` + `rename` after validation. |
| `--exclude <pattern>` | Repeatable. Without `/`, matches a directory name at any depth (e.g. `.snapshot`, `@eaDir`). With `/`, matches a directory path relative to `--root` (e.g. `sub/cache`). Matching trees are pruned during the `gdu` walk. |
| `--require-mount <path>` | Optional. Uses `/proc/self/mountinfo` to assert the path is a real mount and `--root` is under it (before scan and before publish). Does not cover every mid-scan network blip; I/O errors during the walk are caught by `gdu` `read_error` and log checks. |
| `--export-prefix <prefix>` | Optional. Rewrites only the `Filename` prefix in the exported EFU (e.g. `\\nas\projects`) by joining the relative path on directory boundaries. Does not change the scan location. |
| `--gdu-bin <path>` | Optional. Path to the `gdu` binary (defaults to `EFU_GDU_BIN` or `PATH`). |

**Output and limits**

- **Columns**: `Filename,Size,Date Modified` (UTF-8, RFC 4180 CSV escaping; apparent bytes, `0` for empty files; symlinks are not followed and sizes are not invented; mtime is Windows FILETIME — `ctime` is never faked as creation time).
- **Empty directories**: the `gdu` backend emits file entries only, so empty dirs are not rows. A legitimate empty root still produces a header-only EFU.
- **Memory**: `gdu` builds the full tree in memory before JSON export, and the adapter parses that tree before writing EFU. Peak memory is linear in entry count `O(N)`, not constant.

---

## Mode comparison

| Dimension | GitHub Pages / `SCANS_MODE=demo` | Self-hosted `SCANS_MODE=real` | Scheduled CLI (`efu-scan.mjs`) |
| --- | --- | --- | --- |
| Where it runs | In-browser memory mock | Isolated `scans-service.mjs` container / process | `cron` / `systemd timer` |
| Filesystem / NAS | **No access** to any device or NAS (fictional tree) | Read-only inside `allowedRoots` | Read-only metadata of `--root` |
| `/api/*` | **Never requested** | Same-origin `/api/scans` and `/api/scan-roots` (localhost / LAN or behind auth) | No HTTP API |
| Data source | Static fictional `demo/demo-*.efu` | Real scans atomically published to `/indexes/*.efu` | Real scans atomically published to `/indexes/*.efu` |

---

## GitHub Pages and Windows

- **GitHub Pages**: default `config.json` is `{"indexes": []}`. Opening Browser issues no `.efu` or `/api/*` requests, and local `.efu` import still works. Visit [`/efu-browser/#/scans`](https://raytions.github.io/efu-browser/#/scans) for the interactive mock (fictional directory picker and simulated scan; survives refresh).
- **Windows / macOS EFU export**: on Windows, use Everything (`File → Export → EFU`) or the official `EFUtool`, then import locally or sync into a protected self-hosted `/indexes/` directory.

---

## Security and snapshot boundaries

> [!WARNING]
> Anyone who can download an `.efu` file can see every filename and path in it. Split indexes along permission boundaries, and protect `config.json`, `/indexes/*.efu`, `/api/scans`, and `/api/scan-roots` at the HTTP / reverse-proxy layer. **Do not treat frontend filtering as access control.**

1. **Snapshots, not a live filesystem**: Browser searches the **last successfully published EFU snapshot**. A failed scan keeps the previous good snapshot and does not clear results already loaded in Browser.
2. **Metadata leak boundary**: put the whole site (indexes and APIs) behind authentication (Basic Auth / Authelia / Authentik / Tailscale).
3. **Never leak private snapshots**: do not commit private NAS `.efu` files or a real `scans.json` to git (`.gitignore` already ignores `*.efu` and `indexes/`), and do not publish them on public GitHub Pages.

---

## Development

Node.js >= 20 (zero external npm dependencies). Full end-to-end tests also need `gdu` (verified `v5.39.0`) and Chromium:

```bash
npm run lint
npm test
```

---

## License

[MIT License](LICENSE) © 2025 asweare
