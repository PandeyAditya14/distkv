# distkv — Target Architecture

This documents the *destination*. The system is built incrementally (see MILESTONES.md); early milestones intentionally ship simpler versions of each layer.

## One-sentence design

A RESP-speaking in-memory KV store, single-writer-per-shard engine, WAL + snapshot durability, replicated via hand-built Raft, exposing linearizable reads/writes and MVCC snapshot-isolation transactions.

## Layer diagram

```
 clients (redis-cli, redis-benchmark, custom)
        │  RESP2 over TCP
 ┌──────▼───────────────────────────────┐
 │ protocol layer   parse → dispatch    │  net, bufio; goroutine per conn
 ├──────────────────────────────────────┤
 │ session layer    client IDs, seqnos, │  exactly-once effects,
 │                  dedup, redirects    │  leader hints for followers
 ├──────────────────────────────────────┤
 │ consensus        Raft: election, log │  one Raft group (v1);
 │                  replication, snaps  │  persists via WAL machinery
 ├──────────────────────────────────────┤
 │ engine           sharded in-memory   │  TTL, LRU eviction, MVCC
 │                  store (state machine│  versions keyed by log index
 │                  applied from log)   │
 ├──────────────────────────────────────┤
 │ storage          WAL (CRC-framed,    │  fsync policies: always /
 │                  group commit) +     │  everysec / no
 │                  snapshots           │
 └──────────────────────────────────────┘
```

## Key decisions (rationale in DECISIONS.md as they're made)

| Area | Choice | Why (short) |
|---|---|---|
| Language | Go, stdlib only (no frameworks) | Continue Go depth from the HTTP-server project; goroutines/channels map cleanly to distsys; race detector + pprof are teachers |
| Wire protocol | RESP2 subset | Free tooling: redis-cli, redis-benchmark; protocol parsing by hand is part of the curriculum |
| Consistency stance | CP (linearizable by default) | The learning goal is *consistency*; AP trade-offs studied, demonstrated, and documented instead of built |
| Consensus | Raft, implemented from the paper | Designed for understandability; the labs' centerpiece |
| Engine concurrency | Decided by benchmark in Lab 3 (global lock vs sharded locks vs single-writer shards) | Evidence over aesthetics |
| Reads | ReadIndex default; log-reads and lease-reads as modes | Teaches the consistency/latency dial explicitly |
| Transactions | OCC + MVCC, snapshot isolation; versions = Raft log index | One total order already exists — use it; SI's write-skew gap documented, SSI as stretch |
| TTL semantics | Leader-proposed timestamps in log entries | Apply-time wall clocks diverge across replicas; all nondeterminism enters via the log |
| Cluster scope (v1) | Single Raft group, static 3–5 node membership | Multi-group sharding is a future cycle; membership change is a stretch goal |

## ACID stance (to be finalized in Lab 13)

- **Atomicity:** transaction = one log entry; applies entirely or not at all.
- **Consistency:** application-level invariants; the store provides the isolation and atomicity to maintain them.
- **Isolation:** snapshot isolation (write skew permitted — documented with a reproducing test); serializable as possible future work (SSI).
- **Durability:** committed = replicated to a majority + fsync per policy; `fsync=always` for strict D.

## Non-goals

Production hardening, security/auth, multi-datacenter, Redis data types beyond strings (+ maybe basic hashes as stretch), cluster resharding, CRDTs (a future gym cycle for the AP side).
