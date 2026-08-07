# State Sentinel — User documentation

**Make agentic coding drift legible.**

State Sentinel watches your project while AI coding agents work, scores how file changes line up with your stated intent, and shows a live summary. It **never blocks or rewrites** agent tools — you stay in control of git reverts.

| Component | What it is |
|-----------|------------|
| **`state-sentinel`** (npm) | TypeScript CLI you install and run |
| **`state-sentinel-engine`** (Rust) | Background engine (auth, FS watch, scores, storage) |

## Docs in this folder

| Doc | Contents |
|-----|----------|
| [01-install.md](./01-install.md) | Install engine + CLI (dev and production paths) |
| [02-quickstart.md](./02-quickstart.md) | First session in five minutes |
| [03-commands.md](./03-commands.md) | Every CLI command and flag |
| [04-configuration.md](./04-configuration.md) | Environment variables and data layout |
| [05-rpc-and-integrations.md](./05-rpc-and-integrations.md) | HTTP RPC, UDS intent, harness tips |
| [06-troubleshooting.md](./06-troubleshooting.md) | Common errors and fixes |
| [07-concepts.md](./07-concepts.md) | Drift, sessions, visualize-only model |

## Source repos

| Repo / folder | Purpose |
|---------------|---------|
| `state-mg-en` | Rust engine |
| `state-sentinel-ts` | npm package `state-sentinel` |
| `ss-stack-deploy` | GitHub Actions packaging & release |
| `ss-design-core` | Design: `algo-research/` + technical `docs/` |

## Requirements

- **Node.js 18+** (for the CLI)
- **Rust engine binary** (bundled via platform package, or built from source)
- Optional: **MiniLM ONNX** model for richer semantic scores

## License / auth

The engine requires an API key at start (`STATE_SENTINEL_API_KEY`).  
For local development use `STATE_SENTINEL_AUTH_MODE=mock` with any non-empty key.
