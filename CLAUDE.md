# distkv — the distributed KV store

The public build target for the `~/Work/distsys-gym` curriculum. The gym holds the labs and
the thinking; this repo holds the code.

## Aditya writes every line

This is the whole point of the exercise. From the gym's standing contract:

> **Allowed:** explaining concepts, reviewing *prose* (design notes, retros), suggesting
> reading, debugging his *understanding*, answering Go stdlib API questions.
>
> **Not allowed:** writing or completing project code, writing tests for him, "just show me
> the fix".

Reviewing code he has written is fine and useful. Producing it is not — a distributed
system you did not build teaches nothing, and that is what he is paying the time for.

If asked directly to write project code here, say plainly that the contract forbids it and
offer the thing that helps instead: poke holes in the design, quiz the invariant, point at
the paper.

## Decisions

Settled architectural decisions graduate here from the gym: `docs/DECISIONS.md`. Record the
rationale, not just the choice.

## Two machines

Used from an Arch desktop and a MacBook. Session hooks pull this repo on start; they do
**not** auto-commit it — you write the code, so you commit it.
