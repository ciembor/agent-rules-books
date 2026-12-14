# Design Patterns vs Domain-Driven Design Distilled

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 14%
Overlap: 18%
Complementarity: 62%

## Loading Decision

Use together when a Core Domain has real variation in behavior: DDD Distilled decides where modeling effort is justified, and Design Patterns decides how that effort is structured in objects.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 13: writes direct code unless flexibility is needed.
- `design-patterns/design-patterns.mini.md` line 20: limits Singleton to a required single instance.

## Book B Pressure

- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 14: puts most modeling effort into the Core Domain.
- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 15: avoids full tactical design for simple CRUD and generic subsystems.

## Complementary Forces

- Claim: The subdomain classification adds a business reason to a pattern decision that would otherwise be only technical.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 45: checks that applicability holds and that the pattern's costs are accepted.
  - `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 13: classifies the subdomain before choosing tactical patterns that earn their cost.

## Overlap

- Claim: Both are selective about structure and prefer named concepts to flags.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 36: considers State when operations repeat a conditional over state.
  - `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 43: promotes a flag or status code that carries rules to a richer concept.

## Conflicts

- Claim: A pattern can be justified technically in a Supporting or Generic Subdomain where DDD Distilled wants little investment.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 34: recommends Bridge or composition wherever options multiply subclasses, regardless of business value.
  - `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 35: reassesses investment when supporting complexity hides the core.

## Use Together When

- Use together when a status or policy in the Core Domain grows rules that differ by case.

## Prefer One When

- Prefer DDD Distilled to decide context, subdomain, and investment; prefer Design Patterns when those are settled and behavior varies across objects.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 13: writes direct code unless flexibility is needed.
- `design-patterns/design-patterns.mini.md` line 20: limits Singleton to a required single instance.
- `design-patterns/design-patterns.mini.md` line 45: checks that applicability holds and that the pattern's costs are accepted.
- `design-patterns/design-patterns.mini.md` line 36: considers State when operations repeat a conditional over state.
- `design-patterns/design-patterns.mini.md` line 34: recommends Bridge or composition wherever options multiply subclasses, regardless of business value.
- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 14: puts most modeling effort into the Core Domain.
- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 15: avoids full tactical design for simple CRUD and generic subsystems.
- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 13: classifies the subdomain before choosing tactical patterns that earn their cost.
- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 43: promotes a flag or status code that carries rules to a richer concept.
- `domain-driven-design-distilled/domain-driven-design-distilled.mini.md` line 35: reassesses investment when supporting complexity hides the core.

## Review Notes

- The two files use the word pattern at different levels: tactical model elements in one, object collaboration in the other.
