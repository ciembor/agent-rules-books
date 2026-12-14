# Code Complete vs Design Patterns

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 14%
Overlap: 26%
Complementarity: 66%

## Loading Decision

Use together when a construction task includes choosing how variants are represented: Code Complete controls routines, data, errors, and verification, and Design Patterns controls collaboration between objects.

## Book A Pressure

- `code-complete/code-complete.mini.md` line 13: checks requirements, risks, and conventions before large construction work.
- `code-complete/code-complete.mini.md` line 24: keeps classes cohesive and bounded by clear contracts.

## Book B Pressure

- `design-patterns/design-patterns.mini.md` line 14: selects structure by intent, applicability, and consequences.
- `design-patterns/design-patterns.mini.md` lines 24-25: assigns algorithm and request patterns to specific needs.

## Complementary Forces

- Claim: Code Complete makes the participants of a pattern well built; Design Patterns gives its class guidance a set of tested arrangements.
- Evidence:
  - `code-complete/code-complete.mini.md` line 27: matches reviews and tests to defect risk, which patterns leave open.
  - `design-patterns/design-patterns.mini.md` line 25: requires a defined result for an unhandled request, which such tests can verify.

## Overlap

- Claim: Both hide representation and treat added structure as something to justify.
- Evidence:
  - `code-complete/code-complete.mini.md` line 41: restores the abstraction boundary when a class exposes its representation.
  - `design-patterns/design-patterns.mini.md` line 37: intervenes when clients know how objects are stored or located.

## Conflicts

- Claim: Repeated branching can be answered by a lookup table or by polymorphic objects. The choice depends on whether branches differ in data or in behavior.
- Evidence:
  - `code-complete/code-complete.mini.md` line 40: considers a validated table for stable categories, dispatch, and configuration-like rules.
  - `design-patterns/design-patterns.mini.md` line 36: considers State or Strategy when a conditional repeats across operations.

## Use Together When

- Use together when building a class family whose variants need contracts, error policy, and tests as well as a structure.

## Prefer One When

- Prefer Code Complete for routines, control flow, data types, debugging, and tuning; prefer Design Patterns for replaceable behavior across objects.

## Source Basis

- `code-complete/code-complete.mini.md` line 13: checks requirements, risks, and conventions before large construction work.
- `code-complete/code-complete.mini.md` line 24: keeps classes cohesive and bounded by clear contracts.
- `code-complete/code-complete.mini.md` line 27: matches reviews and tests to defect risk, which patterns leave open.
- `code-complete/code-complete.mini.md` line 41: restores the abstraction boundary when a class exposes its representation.
- `code-complete/code-complete.mini.md` line 40: considers a validated table for stable categories, dispatch, and configuration-like rules.
- `design-patterns/design-patterns.mini.md` line 14: selects structure by intent, applicability, and consequences.
- `design-patterns/design-patterns.mini.md` lines 24-25: assigns algorithm and request patterns to specific needs.
- `design-patterns/design-patterns.mini.md` line 25: requires a defined result for an unhandled request, which such tests can verify.
- `design-patterns/design-patterns.mini.md` line 37: intervenes when clients know how objects are stored or located.
- `design-patterns/design-patterns.mini.md` line 36: considers State or Strategy when a conditional repeats across operations.

## Review Notes

- Table-driven logic against State or Strategy is the only shared trigger found. A table is the simpler first choice when branches differ only in values.
