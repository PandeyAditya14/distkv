# distkv

A distributed, consistent, in-memory key-value store — built from scratch in Go as a learning project.

**Status:** design phase. No code yet — that's deliberate. Every line here will be written by hand as part of a structured distributed-systems curriculum; AI is used for learning concepts, never for writing the code.

## What this will be

- **In-memory KV store** speaking a subset of the Redis protocol (RESP2), so `redis-cli` and `redis-benchmark` work against it out of the box
- **Low latency by design:** sharded engine chosen by benchmark (not vibes), bounded memory with TTL + LRU eviction
- **Durable:** write-ahead log with configurable fsync policy, snapshots, crash recovery that survives `kill -9`
- **Distributed & consistent (CP):** replication via a from-scratch implementation of the [Raft consensus algorithm](https://raft.github.io/raft.pdf) — leader election, log replication, snapshots
- **Linearizable:** reads via ReadIndex (optionally leases), exactly-once effects for client retries
- **Transactional:** MVCC snapshot-isolation transactions across keys, with an honest, documented account of which ACID properties hold and under what definitions
- **Verified:** Jepsen-style chaos testing with fault injection, histories checked with [porcupine](https://github.com/anishathalye/porcupine)

## What this is not

A production database. It's a gym. The goal is understanding: distributed architecture, consistency models, consensus, and Go's concurrency/memory semantics — earned by building and breaking things.

## Roadmap

See [docs/MILESTONES.md](docs/MILESTONES.md). Design decisions are recorded as they're made in [docs/DECISIONS.md](docs/DECISIONS.md); the target architecture is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## License

MIT
