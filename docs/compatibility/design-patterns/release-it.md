# Design Patterns vs Release It!

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 11%
Overlap: 9%
Complementarity: 55%

## Loading Decision

Use together when a dependency needs both failure handling and a clean object boundary. Release It! decides limits and failure behavior; Design Patterns decides how that behavior wraps the dependency.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 21: separates interface patterns by purpose.
- `design-patterns/design-patterns.mini.md` line 22: uses Proxy to control access and Decorator to combine responsibilities.

## Book B Pressure

- `release-it/release-it.mini.md` line 16: puts explicit time limits on outbound calls and waits.
- `release-it/release-it.mini.md` line 18: isolates failures with circuit breakers, bulkheads, and fast failure.

## Complementary Forces

- Claim: Timeouts, breakers, and metrics are responsibilities that can wrap a client without changing its callers.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 22: keeps the wrapped interface while responsibilities are combined.
  - `release-it/release-it.mini.md` line 31: defines timeout, retry, fallback, and validation for an outbound call.

## Overlap

- Claim: Both care about keeping a dependency's details away from its callers, for failure isolation in one case and change isolation in the other.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 15: makes clients depend on interfaces.
  - `release-it/release-it.mini.md` line 14: prefers limited blast radius to designs that maximize coupling.

## Conflicts

- Claim: A proxy that preserves a local-looking interface can hide latency and partial failure, and the order of retry and timeout wrappers changes behavior.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 22: keeps the same interface, which does not show those costs by itself.
  - `release-it/release-it.mini.md` line 35: makes failure modes and timeout expectations explicit in the contract.

## Use Together When

- Use together when wrapping a remote client with timeouts, retries, circuit breaking, or metrics.

## Prefer One When

- Prefer Release It! for overload, deployment, and recovery behavior; prefer Design Patterns for collaboration with no production failure mode.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 21: separates interface patterns by purpose.
- `design-patterns/design-patterns.mini.md` line 22: uses Proxy to control access and Decorator to combine responsibilities.
- `design-patterns/design-patterns.mini.md` line 22: keeps the wrapped interface while responsibilities are combined.
- `design-patterns/design-patterns.mini.md` line 15: makes clients depend on interfaces.
- `design-patterns/design-patterns.mini.md` line 22: keeps the same interface, which does not show those costs by itself.
- `release-it/release-it.mini.md` line 16: puts explicit time limits on outbound calls and waits.
- `release-it/release-it.mini.md` line 18: isolates failures with circuit breakers, bulkheads, and fast failure.
- `release-it/release-it.mini.md` line 31: defines timeout, retry, fallback, and validation for an outbound call.
- `release-it/release-it.mini.md` line 14: prefers limited blast radius to designs that maximize coupling.
- `release-it/release-it.mini.md` line 35: makes failure modes and timeout expectations explicit in the contract.

## Review Notes

- A Circuit Breaker is a stability pattern, not one of the 23 GoF patterns. Wrapping it as a Decorator or Proxy is an implementation choice.
