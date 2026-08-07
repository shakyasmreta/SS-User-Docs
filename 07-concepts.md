# Concepts

## Why State Sentinel exists

Long agent sessions accumulate **agentic entropy**: local edits look fine, but global intent and architecture drift. Humans cannot read every tool dump. Sentinel turns sessions into **scannable signals** — not another agent that fights your tools.

## Visualize only

Sentinel:

- **Observes** content hashes and diffs  
- **Scores** intent vs execution  
- **Shows** band, composite, timeline  

It does **not**:

- Block writes  
- Auto-revert  
- Require a specific IDE  

You keep git as the recovery path.

## Sessions as first-class objects

Each `run`/`serve` creates a **session** with:

- Baseline (t0 hashes)  
- Intent chain  
- File changes  
- Score ticks  
- Graph projection (project, session, files, intents, scores)  

## Intent evolution (feedback loop)

Human goals change mid-session. New prompts are first-class:

| Relation | Meaning |
|----------|---------|
| `supersedes` | New active goal; previous intent deactivated |
| `refines` | Soft update edge; still becomes active tip |

Scores re-anchor to the **active** intent. This is the product feedback loop (not automatic agent re-planning).

## Ground truth

| Source | Role |
|--------|------|
| File content hashes | What actually changed |
| Stated prompts / intents | What you asked for |
| Embeddings | Semantic comparison (MiniLM or hashing) |

No mind-reading: if you do not send intents, scope/churn still work; semantic geom/IT are weaker.

## Multi-agent

Concurrent writers on one repo are supported (settle + single DB writer).  
**Actor** identity is optional; without correlation IDs, changes are unattributed but still verified.

## Security (practical)

- Auth: remote allowlist (or mock for dev)  
- Data at rest: DEK seals SQLite + vectors after clean shutdown  
- RPC: loopback only  
- Project tree: engine is **read-only** on your source  

Client binaries can be reverse-engineered; **server allowlist + short-lived tokens** are the real license control.
