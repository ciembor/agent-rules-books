# A Philosophy of Software Design vs Design Patterns

Status: reviewed
Research basis: mini-plus-external

Verdict: ✅ Complementary

Conflict: 28%
Overlap: 36%
Complementarity: 72%

## Loading Decision

Use together when shaping module interfaces that may need a pattern: Design Patterns identifies which variation a structure isolates, and APoSD checks that the resulting interface hides more than it adds. Both ask for the same proof before a wrapper or pattern is added, so neither has to overrule the other.

## Book A Pressure

- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 15: prefers deep modules and rejects wrappers that add names without reducing reader burden.
- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 25: admits patterns only when they reduce complexity or evidence supports the tradeoff.

## Book B Pressure

- `design-patterns/design-patterns.mini.md` line 9: treats a pattern as a purchase of flexibility paid for with indirection.
- `design-patterns/design-patterns.mini.md` lines 21-22: separates the interface and wrapper patterns by purpose.

## Complementary Forces

- Claim: Design Patterns supplies named structures and their conditions; APoSD supplies the depth test for the interface that results.
- Evidence:
  - `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 17: moves volatile decisions into the owning module, the same place a pattern should isolate them.
  - `design-patterns/design-patterns.mini.md` line 14: starts selection from what varies and who must not know it, which gives APoSD's hiding rule a concrete subject.

## Overlap

- Claim: Both block structure added out of habit.
- Evidence:
  - `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 30: asks every wrapper, facade, pattern, or option to prove that it hides more than it adds.
  - `design-patterns/design-patterns.mini.md` line 33: asks a one-implementation interface, factory, or wrapper to name what it protects.

## Conflicts

- Claim: The tension is many small collaborating objects against few deep modules. Decorators, strategies, and commands split behavior, which APoSD can read as shallow. The gates on both sides keep this from becoming opposite advice: a pattern without real variation fails both tests.
- Evidence:
  - `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 20: keeps related behavior together unless a new boundary is deeper and independently understandable.
  - `design-patterns/design-patterns.mini.md` line 22: recommends combining responsibilities through Decorator, which adds objects that share one interface.

## Use Together When

- Use together when a module must support interchangeable behavior and its public interface is being designed at the same time.

## Prefer One When

- Prefer APoSD for interface depth, comments, and information hiding with no variation in play; prefer Design Patterns when the open question is which collaboration fits a known variation.

## Source Basis

- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 15: prefers deep modules and rejects wrappers that add names without reducing reader burden.
- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 25: admits patterns only when they reduce complexity or evidence supports the tradeoff.
- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 17: moves volatile decisions into the owning module, the same place a pattern should isolate them.
- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 30: asks every wrapper, facade, pattern, or option to prove that it hides more than it adds.
- `a-philosophy-of-software-design/a-philosophy-of-software-design.mini.md` line 20: keeps related behavior together unless a new boundary is deeper and independently understandable.
- `design-patterns/design-patterns.mini.md` line 9: treats a pattern as a purchase of flexibility paid for with indirection.
- `design-patterns/design-patterns.mini.md` lines 21-22: separates the interface and wrapper patterns by purpose.
- `design-patterns/design-patterns.mini.md` line 14: starts selection from what varies and who must not know it, which gives APoSD's hiding rule a concrete subject.
- `design-patterns/design-patterns.mini.md` line 33: asks a one-implementation interface, factory, or wrapper to name what it protects.
- `design-patterns/design-patterns.mini.md` line 22: recommends combining responsibilities through Decorator, which adds objects that share one interface.
- External context: John Ousterhout's *A Philosophy of Software Design* has a design patterns section in chapter 19 that names over-application as their main risk ([reader excerpt](https://www.goodreads.com/notes/43701534-a-philosophy-of-software-design/74224520-gustavo-bicalho/2c0b05e8-a0ed-4d0a-acca-66ffbd6ce72c)). This matches the restraint rule in the Design Patterns mini and lowers the conflict score.

## Review Notes

- The external point was checked through a published reader excerpt, not a copy of the APoSD book. The verdict rests on the two mini files.
