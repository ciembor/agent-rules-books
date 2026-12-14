# Design Patterns vs Refactoring

Status: reviewed
Research basis: mini-plus-external

Verdict: ✅ Complementary

Conflict: 22%
Overlap: 36%
Complementarity: 76%

## Loading Decision

Use together when existing code must gain flexibility for a known change: Refactoring controls the path and the safety of each step, and Design Patterns describes a possible destination. Both stop before speculative structure.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 29: treats patterns as refactoring targets that follow a real change.
- `design-patterns/design-patterns.mini.md` lines 34-36: names the structural symptoms that justify a pattern.

## Book B Pressure

- `refactoring/refactoring.mini.md` line 14: works in small, reversible, testable steps.
- `refactoring/refactoring.mini.md` line 26: stops when the change is easy and the blocking smell is gone.

## Complementary Forces

- Claim: One file explains how to move and the other where the structure could end up.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 24: separates Strategy, State, and Template Method once that variation is confirmed.
  - `refactoring/refactoring.mini.md` line 22: uses state, strategy, or polymorphism only when they clarify variation.

## Overlap

- Claim: Both start from present evidence and remove unused abstraction.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 13: keeps direct code when flexibility is not needed.
  - `refactoring/refactoring.mini.md` line 23: removes just-in-case interfaces and unused hierarchy.

## Conflicts

- Claim: Design Patterns allows a pattern for a known requirement before the code shows a smell, while Refactoring waits for friction in existing code.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 13: accepts flexibility that a known requirement needs.
  - `refactoring/refactoring.mini.md` line 36: introduces State or Strategy only when the variation is real.

## Use Together When

- Use together when a second or third variant arrives and a conditional, subclass tree, or concrete dependency blocks it.

## Prefer One When

- Prefer Refactoring for small cleanups and behavior-preserving steps; prefer Design Patterns when designing new collaboration with a known variation.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 29: treats patterns as refactoring targets that follow a real change.
- `design-patterns/design-patterns.mini.md` lines 34-36: names the structural symptoms that justify a pattern.
- `design-patterns/design-patterns.mini.md` line 24: separates Strategy, State, and Template Method once that variation is confirmed.
- `design-patterns/design-patterns.mini.md` line 13: keeps direct code when flexibility is not needed.
- `design-patterns/design-patterns.mini.md` line 13: accepts flexibility that a known requirement needs.
- `refactoring/refactoring.mini.md` line 14: works in small, reversible, testable steps.
- `refactoring/refactoring.mini.md` line 26: stops when the change is easy and the blocking smell is gone.
- `refactoring/refactoring.mini.md` line 22: uses state, strategy, or polymorphism only when they clarify variation.
- `refactoring/refactoring.mini.md` line 23: removes just-in-case interfaces and unused hierarchy.
- `refactoring/refactoring.mini.md` line 36: introduces State or Strategy only when the variation is real.
- External context: Martin Fowler, [Is Design Dead?](https://martinfowler.com/articles/designDead.html), section Patterns and XP, describes the tension between patterns and simple evolutionary design. Joshua Kerievsky's [Refactoring to Patterns](https://www.martinfowler.com/books/r2p.html) joins the two by moving to, towards, or away from patterns through refactoring. Both support a shared workflow.

## Review Notes

- The external sources support the pairing but do not set its limits. The cited stop conditions do.
