# Hardware Decision: Collective AI Cluster (Mac Mini M5 Ultra)

**Date:** 2026-12-11

## Decision

Start with a **deterministic private engine** (no small LLM for metabolization) on **24GB Mac Mini M5 Ultra nodes** to prove the loop. Upgrade to 64GB/128GB nodes only for roles that earn it.

Small-model governance is an **optimization added after measurement**, not a purchase made on faith.

## Architecture Notes

- Same private-engine codebase deployed per node; isolation via process/permissions (dedicated system user, mode 600 SQLite), **not** disk partitions.
- Hash-chained append-only SQLite ledger, **not** blockchain.
- Private engine runs as separate process from MLX inference; communicates over local socket/shared memory.
- Governance layer (private engine, ledger, watchdog) sits one privilege level above the model — enforced by OS, not model cooperation.
- Model controls cognitive layer only: generation loop, prompt context, external speech. No root, no sudo, no access to private-engine user home directory.

## Why Deterministic First

- 24GB is sufficient for a ~19GB quantized model + OS footprint + modest KV cache.
- Adding a small metabolization model (7-8B at 4-bit ≈ 4-5GB) forces sequential loading/unloading on 24GB, eating into alone-time budget every cycle.
- Deterministic governance means budget math, ledger writes, threshold checks — no generation required, no second model to supervise.
- If small-model governance is later proven valuable, upgrade individual nodes rather than buying headroom upfront.

## Cluster Topology

- 3 model nodes (one per open-source model) + 1 coordinator node (10th Mac Mini) tracking relationship gaps.
- Scale to 9 model nodes + coordinator when proven.
- Rotating manager role among the models (circular), no permanent 4th referee model.
- Networking: TCP between nodes; coordinator speaks only to public faces, never private engines.

## Open Questions

- Whether private engine eventually gets its own small model for metabolization phase (measure first).
- Latency impact of inter-node consensus rounds on collective continuity.
- Cross-node hash-commitment exchange for tamper-evidence without exposing ledger content.
