# Design Patterns vs Refactoring.Guru

Status: reviewed
Research basis: mini-plus-external

Verdict: ✅ Complementary

Conflict: 26%
Overlap: 35%
Complementarity: 72%

## Loading Decision

Use together when a diagnosed smell may need a structural treatment: Refactoring.Guru diagnoses it and picks the smallest step, and Design Patterns checks whether a larger structure has real variation to isolate.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 16: prefers composition when inheritance is used for reuse.
- `design-patterns/design-patterns.mini.md` line 38: compares intents when patterns look alike.

## Book B Pressure

- `refactoring-guru/refactoring-guru.mini.md` line 14: records symptom, cost, scope, and stop condition before choosing a technique.
- `refactoring-guru/refactoring-guru.mini.md` line 15: prefers the smallest treatment and escalates only when it is blocked.

## Complementary Forces

- Claim: The smell diagnosis filters pattern candidates, and the applicability check rejects the ones that only look right.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 45: verifies the pattern's conditions and accepts its costs.
  - `refactoring-guru/refactoring-guru.mini.md` line 23: allows state or strategy only for stable and repeated variation.

## Overlap

- Claim: Both replace misused inheritance and reject abstractions without a client.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 35: holds the reused object instead of inheriting from it.
  - `refactoring-guru/refactoring-guru.mini.md` line 50: replaces inheritance with delegation after refused bequest or intimacy.

## Conflicts

- Claim: Refactoring.Guru states that refactoring is not pattern application and treats larger structures as an escalation. Read without its gates, Design Patterns could skip the smaller treatment.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 34: goes directly to Bridge, Decorator, or Strategy when options multiply subclasses.
  - `refactoring-guru/refactoring-guru.mini.md` line 9: rejects general cleanup and pattern application as a description of refactoring.

## Use Together When

- Use together when type codes, parallel subclasses, or refused bequest remain after the smaller treatments have been tried.

## Prefer One When

- Prefer Refactoring.Guru for smell-driven cleanup; prefer Design Patterns when new collaboration is being designed and no smell is being treated.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 16: prefers composition when inheritance is used for reuse.
- `design-patterns/design-patterns.mini.md` line 38: compares intents when patterns look alike.
- `design-patterns/design-patterns.mini.md` line 45: verifies the pattern's conditions and accepts its costs.
- `design-patterns/design-patterns.mini.md` line 35: holds the reused object instead of inheriting from it.
- `design-patterns/design-patterns.mini.md` line 34: goes directly to Bridge, Decorator, or Strategy when options multiply subclasses.
- `refactoring-guru/refactoring-guru.mini.md` line 14: records symptom, cost, scope, and stop condition before choosing a technique.
- `refactoring-guru/refactoring-guru.mini.md` line 15: prefers the smallest treatment and escalates only when it is blocked.
- `refactoring-guru/refactoring-guru.mini.md` line 23: allows state or strategy only for stable and repeated variation.
- `refactoring-guru/refactoring-guru.mini.md` line 50: replaces inheritance with delegation after refused bequest or intimacy.
- `refactoring-guru/refactoring-guru.mini.md` line 9: rejects general cleanup and pattern application as a description of refactoring.
- External context: The Refactoring.Guru site also has a design patterns catalog, with a [criticism of patterns](https://refactoring.guru/design-patterns/criticism) page that has a section on unjustified use. The local `refactoring-guru` rule set covers only the site's refactoring process, smells, and techniques, so it does not replace the pattern catalog.

## Review Notes

- A future rule set based on the site's pattern catalog would probably overlap with Design Patterns and should be compared again.
