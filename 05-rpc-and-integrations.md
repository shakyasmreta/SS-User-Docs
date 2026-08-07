# RPC and integrations

The engine exposes a **loopback-only** HTTP API (default bind `127.0.0.1`).  
The TS CLI starts it automatically on `run` / `serve`.

Base URL example: `http://127.0.0.1:7421`

---

## HTTP endpoints

### `GET /v1/health`

```json
{
  "ok": true,
  "band": "green",
  "composite": 0.12,
  "engine_version": "0.1.0",
  "session_id": "sess:…",
  "file_count_touched": 3,
  "intent_chain_len": 2
}
```

### `GET /v1/snapshot`

Full session snapshot: active intent, timeline, band, composite, etc.

### `POST /v1/intent`

```bash
curl -s -X POST http://127.0.0.1:7421/v1/intent \
  -H 'content-type: application/json' \
  -d '{
    "text": "refactor payment module without changing public API",
    "relation": "supersedes"
  }'
```

| Field | Required | Values |
|-------|----------|--------|
| `text` | yes | Goal / prompt text |
| `relation` | no | `supersedes` (default) · `refines` |
| `actor_id` | no | Optional subagent id |

Response:

```json
{ "intent_accepted": true, "session_id": "sess:…", "relation": "supersedes" }
```

Intent application is async on the engine writer; the TS client waits briefly until `intent_chain_len` grows.

### `POST /v1/shutdown`

Requests graceful process exit (seal + stop). Prefer this over kill -9.

---

## Unix domain socket (intent)

On Unix, the engine may listen on:

```text
$STATE_SENTINEL_DATA/projects/<id>/intent.sock
```

Protocol: **one JSON object per line** (same shape as HTTP intent body):

```bash
echo '{"text":"from uds","relation":"supersedes"}' | socat - UNIX-CONNECT:/path/to/intent.sock
```

---

## Integrating with agent harnesses

State Sentinel has **no hard harness dependency**. Optional glue:

1. **On each user message** → `POST /v1/intent` with that text  
2. **On subagent start** → optional `actor_id` (schema-ready; precision best-effort)  
3. Keep agent write path unchanged  

Example (pseudo):

```js
// After user sends a prompt in your harness:
await fetch(`http://127.0.0.1:${port}/v1/intent`, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ text: userPrompt, relation: "supersedes" }),
});
```

Or use:

```bash
state-sentinel intent --port $PORT "$userPrompt"
```

---

## What Sentinel does *not* do

- Intercept or deny `Write` / `Edit` tools  
- Auto-revert git  
- Require Cursor / Claude Code / Codex plugins  

You always review and revert yourself.
