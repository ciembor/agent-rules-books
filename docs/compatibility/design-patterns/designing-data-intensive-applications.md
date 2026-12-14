# Design Patterns vs Designing Data-Intensive Applications

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 9%
Overlap: 8%
Complementarity: 54%

## Loading Decision

Use together when a data component has both distributed semantics and an object structure inside a process. DDIA owns every guarantee about data; Design Patterns only shapes the code that carries it.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 22: uses Proxy to control access to another object.
- `design-patterns/design-patterns.mini.md` line 26: uses Observer for dependents that are unknown or changing.

## Book B Pressure

- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 9: rejects treating reads, writes, and queues as local, ordered, and exactly once.
- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 22: separates commands, events, logs, streams, and views.

## Complementary Forces

- Claim: DDIA defines storage and replay behavior; Design Patterns isolates the storage or codec choice from the code that uses it.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 18: gives the varying aspect its own object and leaves stable aspects alone.
  - `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 17: matches storage engines and indexes to the workload, a choice that can vary behind one interface.

## Overlap

- Claim: The only real overlap is keeping clients unaware of where and how data is kept.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 37: keeps clients from knowing how objects are stored or located.
  - `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 18: gives derived data explicit propagation and rebuild paths.

## Conflicts

- Claim: Shared vocabulary is the risk. A Command or Observer object inside a process carries no durability, ordering, or delivery guarantee, and a Proxy can make a remote read look local.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 25: describes Command as a queued, logged, or undoable request without any delivery guarantee.
  - `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 20: requires commands and jobs to be safe under retry and replay.

## Use Together When

- Use together when writing replaceable storage adapters, codecs, or consumers whose failure and replay rules are already defined.

## Prefer One When

- Prefer DDIA for consistency, replication, schemas, streams, and replay; prefer Design Patterns for in-process structure with no shared data guarantee.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 22: uses Proxy to control access to another object.
- `design-patterns/design-patterns.mini.md` line 26: uses Observer for dependents that are unknown or changing.
- `design-patterns/design-patterns.mini.md` line 18: gives the varying aspect its own object and leaves stable aspects alone.
- `design-patterns/design-patterns.mini.md` line 37: keeps clients from knowing how objects are stored or located.
- `design-patterns/design-patterns.mini.md` line 25: describes Command as a queued, logged, or undoable request without any delivery guarantee.
- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 9: rejects treating reads, writes, and queues as local, ordered, and exactly once.
- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 22: separates commands, events, logs, streams, and views.
- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 17: matches storage engines and indexes to the workload, a choice that can vary behind one interface.
- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 18: gives derived data explicit propagation and rebuild paths.
- `designing-data-intensive-applications/designing-data-intensive-applications.mini.md` line 20: requires commands and jobs to be safe under retry and replay.

## Review Notes

- The words command and event mean different things in the two rule sets. No published comparison was needed because the cited lines already separate the scopes.
