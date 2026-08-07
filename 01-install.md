# Install

## Option A — Development (monorepo / from source)

### 1. Build the Rust engine

```bash
cd state-mg-en
cargo build -p ss-cli --release
# binary: target/release/state-sentinel-engine
```

Optional MiniLM (better semantic drift):

```bash
./scripts/download-minilm.sh
export STATE_SENTINEL_MODEL="$PWD/models/all-MiniLM-L6-v2"
```

### 2. Install the TypeScript CLI

```bash
cd state-sentinel-ts
npm install
npm run build
npm link          # puts `state-sentinel` on your PATH
```

The CLI auto-finds the engine in:

1. `STATE_SENTINEL_ENGINE`
2. Published platform npm package (when available)
3. Sibling `state-mg-en/target/{release,debug}/state-sentinel-engine`
4. `PATH`

Override explicitly:

```bash
export STATE_SENTINEL_ENGINE=/absolute/path/to/state-sentinel-engine
```

### 3. Dev auth

```bash
export STATE_SENTINEL_API_KEY=dev-key
export STATE_SENTINEL_AUTH_MODE=mock
```

---

## Option B — Production (npm + release binaries)

> After `ss-stack-deploy` publishes releases.

### 1. Install CLI

```bash
npm install -g state-sentinel
# or: npx state-sentinel doctor
```

### 2. Engine binary

**Preferred (when platform packages ship):** install is automatic via `postinstall`.

**Manual:** download from the GitHub Release created by `ss-stack-deploy` (tag `engine-v*` or `stack-v*`):

| Platform | Asset name |
|----------|------------|
| Linux x64 | `state-sentinel-engine-linux-x64` |
| Linux arm64 | `state-sentinel-engine-linux-arm64` |
| macOS Apple Silicon | `state-sentinel-engine-darwin-arm64` |
| macOS Intel | `state-sentinel-engine-darwin-x64` |
| Windows x64 | `state-sentinel-engine-win32-x64.exe` |

```bash
chmod +x state-sentinel-engine-linux-x64
export STATE_SENTINEL_ENGINE=$PWD/state-sentinel-engine-linux-x64
```

Verify checksums against `checksums-engine-SHA256.txt` on the same release.

### 3. Production auth (ss-auth-cloud)

Host **`ss-auth-cloud`** on your server. Admin UI creates keys for friends.

```bash
export STATE_SENTINEL_AUTH_MODE=remote
export STATE_SENTINEL_AUTH_URL=https://YOUR_AUTH_HOST:8787/v1
export STATE_SENTINEL_API_KEY='ss_live_…'   # from admin UI (shown once)
```

Local full stack (auth + engine):

```bash
cd ss-stack-deploy
./local/run-stack.sh --project /path/to/repo
# Admin: http://127.0.0.1:8787/admin  (admin / changeme-ss-admin by default)
```

---

## Verify install

```bash
state-sentinel version
state-sentinel doctor
```

Expected:

- CLI version printed  
- Engine binary path found  
- `engine: state-sentinel-engine 0.x.x`  

---

## Uninstall

```bash
npm unlink -g state-sentinel   # if linked from source
# or
npm uninstall -g state-sentinel
```

Engine data lives under `~/.state-sentinel/` (or `STATE_SENTINEL_DATA`) — remove manually if desired.
