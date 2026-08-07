# Quickstart

## Five-minute first session

### 1. Environment

```bash
export STATE_SENTINEL_API_KEY=dev-key
export STATE_SENTINEL_AUTH_MODE=mock   # local only
# export STATE_SENTINEL_ENGINE=...    # if needed
```

### 2. Initialize a project

```bash
cd /path/to/your/repo
state-sentinel init --path . --mock
```

What happens:

- License check (mock or remote)  
- Baseline content hashes of project files (ignores `node_modules`, `.git`, etc.)  
- Creates encrypted local state under the data directory  

### 3. Start watching

```bash
state-sentinel run --path . --mock
```

You should see:

- Engine starting on a free loopback port  
- A live status line: **band** · **composite** · files · intents  

Keep this terminal open. In another terminal (or your agent), work as usual.

### 4. Tell Sentinel your intent (evolution feedback)

While `run` is active, note the RPC port printed (or use a fixed port):

```bash
state-sentinel run --path . --mock --port 7421
```

In another shell:

```bash
state-sentinel intent --port 7421 "fix login button layout"
# later, when the goal shifts:
state-sentinel intent --port 7421 "also harden auth rate limits"
```

Or with curl:

```bash
curl -s -X POST http://127.0.0.1:7421/v1/intent \
  -H 'content-type: application/json' \
  -d '{"text":"fix login button layout","relation":"supersedes"}'
```

### 5. Watch drift as agents edit files

When agents write files, Sentinel:

1. Waits for writes to settle  
2. Re-hashes content  
3. Embeds change evidence vs your active intent  
4. Updates **scope / geometric / IT / churn** composite  

Live line updates. **Nothing is blocked** — use git to revert if needed.

### 6. Stop

`Ctrl+C` in the `run` terminal. The engine:

- Flushes events  
- Seals SQLite + vector stores with your DEK  
- Leaves no plaintext `state.db` on disk  

### 7. Optional: native TUI

```bash
state-sentinel run --path . --mock --native-tui
# or from engine:
# state-sentinel-engine tui --path .
```

Keys: `q` quit · `j`/`k` move timeline · see on-screen help.

---

## Mental model

```
You / agents edit the repo
        │
        ▼
  Engine watches hashes  ←  your prompts as Intent (SUPERSEDES)
        │
        ▼
  Scores + timeline + graph (local)
        │
        ▼
  TS CLI shows band / composite
        │
        ▼
  You decide: new prompt or git revert
```
