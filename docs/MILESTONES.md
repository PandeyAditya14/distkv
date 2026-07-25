# Milestones

Maps 1:1 to the labs in the private gym repo. Each milestone lists the user-visible capability; the gym holds the prep notes, reading, and retros.

| # | Milestone | Capability when done |
|---|---|---|
| M1 | Concurrency foundations | (no product code — scratch exercises; race detector fluency) |
| M2 | RESP server | `redis-cli -p 6380` works: PING, ECHO, GET, SET, DEL, EXISTS |
| M3 | Engine chosen by benchmark | Sharded engine; benchmark table + pprof evidence in DECISIONS.md |
| M4 | TTL & bounded memory | EXPIRE/TTL/PERSIST; max-memory with approximated LRU |
| M5 | Durability | WAL + snapshots; survives `kill -9` with zero acked-write loss (fsync=always) |
| M6 | Consistency vocabulary | (reading milestone) porcupine harness seed; consistency cheat sheet |
| M7 | Primary/replica | REPLICAOF; streaming replication + resync; anomalies demonstrated & documented |
| M8 | Failure detection study | Split brain reproduced; partition harness in tools/; failover requirements spec |
| M9 | Raft: elections | Single leader per term under crash/partition torture tests (5000+ seeds) |
| M10 | Raft: log replication | Committed entries never lost; identical applies; Figure-8 test passes |
| M11 | Raft: snapshots | Log compaction; lagging follower catch-up via InstallSnapshot |
| M12 | Linearizable KV | Cluster serves linearizable reads/writes; exactly-once retries; leader redirects |
| M13 | Transactions | BEGIN/COMMIT with MVCC snapshot isolation; anomaly test suite; ACID doc |
| M14 | Verification & bench | Chaos rig + porcupine checks green across fault matrix; RESULTS.md published |

**Cadence assumption:** ~10–14 h/week, one milestone ≈ one week, Raft milestones (M9–M10) ≈ two weeks each → roughly a 2–3 month horizon. No dates on purpose.
