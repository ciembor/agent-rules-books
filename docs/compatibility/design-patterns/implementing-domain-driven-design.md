# Design Patterns vs Implementing Domain-Driven Design

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 15%
Overlap: 19%
Complementarity: 64%

## Loading Decision

Use together when implementing Aggregates and translation layers that need replaceable parts: IDDD fixes ownership and consistency, and Design Patterns shapes collaborators around them without changing those limits.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 21: separates Adapter, Facade, and Bridge.
- `design-patterns/design-patterns.mini.md` line 26: compares Observer and Mediator.

## Book B Pressure

- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 18: routes invariant-changing behavior through one Aggregate root.
- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 23: provides Repositories for Aggregate Roots rather than tables.

## Complementary Forces

- Claim: IDDD requires translation at boundaries, and Design Patterns separates the structures used to build it.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 21: offers Adapter for an incompatible interface and Facade for a simpler entry to a subsystem.
  - `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 37: adds an Anticorruption Layer when a foreign shape appears in domain code.

## Overlap

- Claim: Both hide internals and expose behavior that clients can rely on.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 15: makes clients depend on behavior that every implementation honors.
  - `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 39: moves operations behind the root when outside code reads or changes internals.

## Conflicts

- Claim: Observer and Domain Events look alike but differ. Direct notification between Aggregates can pull several into one transaction.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 26: warns about cascades but says nothing about transaction boundaries.
  - `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 19: defaults to one Aggregate per transaction and uses events when consistency can be eventual.

## Use Together When

- Use together when building an Anticorruption Layer, interchangeable Domain Services, or publishers of Domain Events.

## Prefer One When

- Prefer IDDD for Aggregate size, transactions, repositories, and events; prefer Design Patterns for collaborators that hold no invariant of their own.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 21: separates Adapter, Facade, and Bridge.
- `design-patterns/design-patterns.mini.md` line 26: compares Observer and Mediator.
- `design-patterns/design-patterns.mini.md` line 21: offers Adapter for an incompatible interface and Facade for a simpler entry to a subsystem.
- `design-patterns/design-patterns.mini.md` line 15: makes clients depend on behavior that every implementation honors.
- `design-patterns/design-patterns.mini.md` line 26: warns about cascades but says nothing about transaction boundaries.
- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 18: routes invariant-changing behavior through one Aggregate root.
- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 23: provides Repositories for Aggregate Roots rather than tables.
- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 37: adds an Anticorruption Layer when a foreign shape appears in domain code.
- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 39: moves operations behind the root when outside code reads or changes internals.
- `implementing-domain-driven-design/implementing-domain-driven-design.mini.md` line 19: defaults to one Aggregate per transaction and uses events when consistency can be eventual.

## Review Notes

- Aggregate means a consistency boundary in IDDD. In the Design Patterns book it means an object that owns its parts, so the term should not be mixed.
