# Decision Log

Append-only. One entry per real decision, made *when it's made*, with the evidence. Template:

```
## ADR-NNN: Title
Date · Status: accepted/superseded
Context: (2-3 sentences)
Decision:
Evidence/numbers:
Consequences (incl. what this makes harder):
```

## ADR-001: Language & dependencies
Status: accepted
Context: Learning project targeting distributed systems + language semantics depth, continuing prior Go work (HTTP server from scratch).
Decision: Go (latest stable), standard library only for the data path. Allowed deps: porcupine (test-only, linearizability checking). No RPC/consensus/storage frameworks.
Consequences: More code by hand (the point); no gRPC ergonomics; transport is net + encoding/gob or hand-rolled.

## ADR-002: Wire protocol
Status: accepted
Context: Want the store to be immediately usable with existing tooling while keeping protocol implementation as a learning exercise.
Decision: RESP2 subset on port 6380.
Consequences: Free clients and benchmark tools; constrained to Redis command semantics where commands overlap.

## ADR-003: Consistency stance
Status: accepted
Context: Primary learning goal is consistency; CAP/PACELC trade-offs should be experienced, not just chosen.
Decision: CP system — linearizable by default via Raft. AP behaviors (stale reads etc.) exist only as explicitly-labeled demonstrations (Lab 7) and optional read modes with documented contracts.
Consequences: Minority partitions refuse writes; availability sacrificed knowingly; latency cost of consensus measured and reported rather than hidden.
