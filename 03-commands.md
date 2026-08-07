# Commands reference

Primary entrypoint: **`state-sentinel`** (TypeScript).  
Underlying binary: **`state-sentinel-engine`** (Rust).

---

## `state-sentinel` (npm CLI)

### `version`

Print CLI and engine versions and resolved binary path.

```bash
state-sentinel version
```

---

### `doctor`

Check platform, binary resolution, API key presence, auth mode.

```bash
state-sentinel doctor
```

Exit code `1` if the engine binary cannot be found.

---

### `init`

Authenticate and take a **baseline snapshot** of the project tree.

```bash
state-sentinel init [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `-p, --path <dir>` | `.` | Project root |
| `--mock` | off | Set `STATE_SENTINEL_AUTH_MODE=mock` for this run |

Prompts for API key if `STATE_SENTINEL_API_KEY` is unset.

**Exit codes:** `0` ok · `2` auth failed · `3` path missing · other = engine error  

---

### `run`

Start the engine and show live status (or native TUI).

```bash
state-sentinel run [options]
```

| Option | Default | Description |
|--------|---------|-------------|
| `-p, --path <dir>` | `.` | Project root |
| `--port <n>` | free port | Fixed loopback RPC port |
| `--mock` | off | Mock auth |
| `--native-tui` | off | Use engine ratatui UI instead of TS status line |

**Live status line fields:**

- **band** — `green` / `yellow` / `red`  
- **composite** — drift score in `[0, 1]`  
- **files** — distinct paths touched this session  
- **intents** — length of intent chain  
- **preview** — active intent text (truncated)  

Stop with `Ctrl+C` (graceful seal).

---

### `health`

Query a running engine.

```bash
state-sentinel health --port 7421
```

JSON: `ok`, `band`, `composite`, `engine_version`, `session_id`, `file_count_touched`, `intent_chain_len`.

---

### `intent`

Push a new user goal (evolution feedback loop).

```bash
state-sentinel intent --port 7421 "fix the signup form"
state-sentinel intent --port 7421 --refines "also validate email format"
```

| Option | Description |
|--------|-------------|
| `--port <n>` | **Required.** Engine RPC port |
| `--refines` | Use `refines` instead of `supersedes` |
| `<text...>` | Intent text (remaining args joined) |

Default relation: **supersedes** (new active intent; previous deactivated).

---

## `state-sentinel-engine` (Rust, advanced)

Usually invoked by the TS CLI. Useful for debugging:

```bash
state-sentinel-engine version
state-sentinel-engine init --path /repo
state-sentinel-engine serve --path /repo --rpc-port 7421
state-sentinel-engine run --path /repo --rpc-port 7421
state-sentinel-engine tui --path /repo
```

| Command | Description |
|---------|-------------|
| `version` | Engine version string |
| `init` | Auth + baseline only |
| `serve` | Headless + loopback RPC (default port 7421) |
| `run` | Same pipeline; RPC optional via `--rpc-port` |
| `tui` | ratatui interactive view |

---

## Exit codes (engine)

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Generic error |
| `2` | **Auth failure** (missing/denied/unreachable/revoked key) |
| `3` | Invalid project path (CLI) |
