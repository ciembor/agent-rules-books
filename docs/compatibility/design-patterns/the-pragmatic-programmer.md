# Design Patterns vs The Pragmatic Programmer

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 13%
Overlap: 28%
Complementarity: 66%

## Loading Decision

Use together when a volatile decision must stay replaceable: The Pragmatic Programmer judges whether reversibility is worth the effort, and Design Patterns provides a structure for the parts that vary.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 17: uses delegation only when the design as a whole becomes simpler.
- `design-patterns/design-patterns.mini.md` line 18: encapsulates the aspect that varies.

## Book B Pressure

- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 13: chooses practices by real outcomes rather than dogma.
- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 17: keeps components independent and interfaces narrow.

## Complementary Forces

- Claim: Pragmatic feedback tests whether the expected variation is real before a pattern becomes permanent.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 29: starts simple and evolves when a change exposes rigidity.
  - `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 42: reduces uncertainty with a tracer, a prototype, or a delayed commitment.

## Overlap

- Claim: Both limit knowledge between components so that one change stays in one place.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 37: puts an interface, factory, or proxy between clients and concrete classes.
  - `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 40: repairs the missing boundary when one change needs many edits.

## Conflicts

- Claim: Reversibility can invite flexibility for decisions that nobody expects to change, while Design Patterns asks for a need first. The Pragmatic file limits this to cases where it is practical.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 13: keeps direct code unless flexibility is needed now or by a known requirement.
  - `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 18: keeps volatile decisions reversible where practical.

## Use Together When

- Use together when isolating a vendor, policy, or platform choice that evidence says may change.

## Prefer One When

- Prefer The Pragmatic Programmer for automation, estimation, feedback, and ownership; prefer Design Patterns for the object structure of a confirmed variation.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 17: uses delegation only when the design as a whole becomes simpler.
- `design-patterns/design-patterns.mini.md` line 18: encapsulates the aspect that varies.
- `design-patterns/design-patterns.mini.md` line 29: starts simple and evolves when a change exposes rigidity.
- `design-patterns/design-patterns.mini.md` line 37: puts an interface, factory, or proxy between clients and concrete classes.
- `design-patterns/design-patterns.mini.md` line 13: keeps direct code unless flexibility is needed now or by a known requirement.
- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 13: chooses practices by real outcomes rather than dogma.
- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 17: keeps components independent and interfaces narrow.
- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 42: reduces uncertainty with a tracer, a prototype, or a delayed commitment.
- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 40: repairs the missing boundary when one change needs many edits.
- `the-pragmatic-programmer/the-pragmatic-programmer.mini.md` line 18: keeps volatile decisions reversible where practical.

## Review Notes

- Shared state is another contact point: the Pragmatic file treats globals as a cost, and the Singleton rule here requires a reason for one instance.
