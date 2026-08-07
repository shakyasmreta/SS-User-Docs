# Configuration

## Environment variables

| Variable | Used by | Description |
|----------|---------|-------------|
| `STATE_SENTINEL_API_KEY` | Engine | License key (required). Mock: any non-empty; `deny` rejects. |
| `STATE_SENTINEL_AUTH_MODE` | Engine | `remote` (default) or `mock` |
| `STATE_SENTINEL_AUTH_URL` | Engine | License API base URL (remote mode) |
| `STATE_SENTINEL_DATA` | Engine | Data root (default `~/.state-sentinel`) |
| `STATE_SENTINEL_MODEL` | Engine | MiniLM ONNX dir or `.onnx` path |
| `STATE_SENTINEL_ENGINE` | TS CLI | Absolute path to engine binary |
| `STATE_SENTINEL_DEBUG` | TS CLI | If set, pipe engine stdout/stderr to parent |
| `RUST_LOG` | Engine | e.g. `info`, `ss_engine=debug` |

---

## Data directory layout

Default: `~/.state-sentinel/projects/<project-id>/`

| Path | Contents |
|------|----------|
| `state.db` | Working SQLite (plaintext only while engine runs) |
| `state.db.sealed` | DEK-encrypted SQLite after clean shutdown |
| `lance/intent.jsonl.sealed` | Sealed intent embeddings |
| `lance/exec.jsonl.sealed` | Sealed execution embeddings |
| `lance/meta.json` | Vector store metadata |
| `intent.sock` | Unix domain socket for intent JSONL (Unix only) |

`<project-id>` is a stable hash of the canonical project root.

Also: `~/.state-sentinel/device_id` for install identity.

---

## Scoring (what the numbers mean)

Composite in `[0, 1]` (higher = more drift):

| Component | Meaning |
|-----------|---------|
| **Scope** | Paths outside allow list / sensitive touches |
| **Geom** | Embedding distance between active intent and recent file-change evidence |
| **IT** | kNN-style divergence between intent and exec vector clouds |
| **Churn** | Burst of recent file events |

| Band | Default threshold |
|------|-------------------|
| green | composite &lt; 0.33 |
| yellow | 0.33 – 0.66 |
| red | ≥ 0.66 |

With MiniLM loaded, semantic (geom/IT) terms are more meaningful. Without it, hashing embeddings still run; scope/churn still apply.

---

## Ignore rules (high level)

Not watched / heavily filtered:

- `.git`, `node_modules`, `target`, `dist`, `.venv`, `__pycache__`, `.state-sentinel`  
- Secret-like names: `.env`, `*.pem`, `*.key`  

Respects `.gitignore` where practical.

---

## MiniLM model layout

```text
models/all-MiniLM-L6-v2/
  model_quantized.onnx
  tokenizer.json
```

```bash
cd state-mg-en && ./scripts/download-minilm.sh
export STATE_SENTINEL_MODEL=$PWD/models/all-MiniLM-L6-v2
```
