# Design Patterns vs Domain-Driven Design

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 13%
Overlap: 22%
Complementarity: 68%

## Loading Decision

Use together when a rich domain model has behavior that varies: DDD decides which concept exists and what it is called, and Design Patterns decides whether its variation needs a separate object.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 18: encapsulates the aspect that varies.
- `design-patterns/design-patterns.mini.md` line 28: names participants in application terms.

## Book B Pressure

- `domain-driven-design/domain-driven-design.mini.md` line 13: keeps a model only when it organizes domain knowledge and reaches the code.
- `domain-driven-design/domain-driven-design.mini.md` line 25: uses design patterns only when they clarify the current model.

## Complementary Forces

- Claim: DDD supplies the meaning that a pattern lacks; Design Patterns supplies a structure for policies, part-whole concepts, and creation.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 24: offers Strategy for such a policy when clients choose between whole algorithms.
  - `domain-driven-design/domain-driven-design.mini.md` line 19: makes policies, calculations, and allocation rules explicit.

## Overlap

- Claim: Both hide complex creation and protect clients from internal structure.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 19: chooses a creation pattern by what varies in creation.
  - `domain-driven-design/domain-driven-design.mini.md` line 17: manages lifecycle through Aggregates, Factories, and Repositories.

## Conflicts

- Claim: Pattern names can replace domain terms, and a pattern may introduce classes that mean nothing to domain experts. Both files answer this the same way, which keeps the tension low.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 14: selects from technical forces such as variation and coupling, which say nothing about domain meaning.
  - `domain-driven-design/domain-driven-design.mini.md` line 14: keeps one Ubiquitous Language across names, tests, and discussion.

## Use Together When

- Use together when modeling interchangeable business policies, domain part-whole structures, or state-dependent rules.

## Prefer One When

- Prefer DDD for language, Aggregates, contexts, and invariants; prefer Design Patterns for technical collaboration outside the model.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 18: encapsulates the aspect that varies.
- `design-patterns/design-patterns.mini.md` line 28: names participants in application terms.
- `design-patterns/design-patterns.mini.md` line 24: offers Strategy for such a policy when clients choose between whole algorithms.
- `design-patterns/design-patterns.mini.md` line 19: chooses a creation pattern by what varies in creation.
- `design-patterns/design-patterns.mini.md` line 14: selects from technical forces such as variation and coupling, which say nothing about domain meaning.
- `domain-driven-design/domain-driven-design.mini.md` line 13: keeps a model only when it organizes domain knowledge and reaches the code.
- `domain-driven-design/domain-driven-design.mini.md` line 25: uses design patterns only when they clarify the current model.
- `domain-driven-design/domain-driven-design.mini.md` line 19: makes policies, calculations, and allocation rules explicit.
- `domain-driven-design/domain-driven-design.mini.md` line 17: manages lifecycle through Aggregates, Factories, and Repositories.
- `domain-driven-design/domain-driven-design.mini.md` line 14: keeps one Ubiquitous Language across names, tests, and discussion.

## Review Notes

- A DDD Factory protects Aggregate construction and is not automatically an Abstract Factory or a Factory Method.
