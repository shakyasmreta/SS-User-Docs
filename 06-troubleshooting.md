# Troubleshooting

## `Could not find engine binary`

**Cause:** CLI cannot locate `state-sentinel-engine`.

**Fix:**

```bash
# Build from source
cd state-mg-en && cargo build -p ss-cli --release
export STATE_SENTINEL_ENGINE=$PWD/target/release/state-sentinel-engine

# Or put it on PATH
export PATH="$PWD/target/release:$PATH"

state-sentinel doctor
```

---

## `error: STATE_SENTINEL_API_KEY not set` (exit 2)

```bash
export STATE_SENTINEL_API_KEY=dev-key
export STATE_SENTINEL_AUTH_MODE=mock   # local dev
```

Remote mode needs a real allowlisted key and reachable `STATE_SENTINEL_AUTH_URL`.

---

## `error: API key not allowed` (exit 2)

- Mock mode: do not use the literal key `deny`  
- Remote mode: key not on allowlist or revoked  

---

## Engine starts but status never updates

1. Confirm RPC: `state-sentinel health --port <port>`  
2. Send an intent: `state-sentinel intent --port <port> "test goal"`  
3. Edit a file under the project (not in ignored dirs)  
4. Wait ~100–300ms for settle/debounce  
5. Enable debug: `STATE_SENTINEL_DEBUG=1 state-sentinel run ...`  

---

## File changes not detected

- Path under `node_modules`, `.git`, `target`, `.venv`? Ignored.  
- Very rapid rewrite still settling? Wait a moment.  
- Watching wrong `--path`? Use absolute path.  

---

## Semantic scores always near zero / flat

- MiniLM not loaded → hashing fallback is weaker for semantics.  
- Run `./scripts/download-minilm.sh` and set `STATE_SENTINEL_MODEL`.  
- Logs should show `loading ONNX MiniLM` or `embedder=hashing-v1`.  

---

## Port already in use

```bash
state-sentinel run --path . --port 7430
```

Or omit `--port` to pick an ephemeral free port (printed at start).

---

## After crash, weird DB errors

Working DB may be half-written. Prefer clean stop (`Ctrl+C` or `POST /v1/shutdown`).

If needed, remove project data dir:

```bash
# Default layout
rm -rf ~/.state-sentinel/projects/<id>
# or entire data root (loses all sessions)
# rm -rf ~/.state-sentinel
```

Then `state-sentinel init` again.

---

## UDS intent not working

- Windows: UDS not used; use HTTP.  
- Socket path only exists while engine is running.  
- Ensure JSON is one line + newline.  

---

## npm install postinstall message about missing binary

Expected until platform packages are published. Use monorepo engine or `STATE_SENTINEL_ENGINE`. See [01-install.md](./01-install.md).
