# Clean Architecture vs Design Patterns

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 18%
Overlap: 32%
Complementarity: 76%

## Loading Decision

Use together when a policy boundary needs an object structure behind it: Clean Architecture decides where the boundary is and which way dependencies point, and Design Patterns decides how objects collaborate at that boundary.

## Book A Pressure

- `clean-architecture/clean-architecture.mini.md` line 14: requires source dependencies to point toward higher-level policy.
- `clean-architecture/clean-architecture.mini.md` line 18: puts interfaces with inner policy and concrete wiring in the composition root.

## Book B Pressure

- `design-patterns/design-patterns.mini.md` line 15: keeps concrete class names at the place where objects are created.
- `design-patterns/design-patterns.mini.md` line 19: chooses the creation pattern by the force that applies.

## Complementary Forces

- Claim: Clean Architecture gives direction to the interfaces that Design Patterns only says to depend on.
- Evidence:
  - `clean-architecture/clean-architecture.mini.md` line 17: lists ports, gateways, presenters, and adapters as the outer layer without describing their object structure.
  - `design-patterns/design-patterns.mini.md` line 21: separates Adapter, Facade, and Bridge, which is the choice an outer layer faces.

## Overlap

- Claim: Both hide concrete dependencies behind interfaces and keep construction out of the code that uses the objects.
- Evidence:
  - `clean-architecture/clean-architecture.mini.md` line 33: introduces a policy-owned port when a use case instantiates infrastructure.
  - `design-patterns/design-patterns.mini.md` line 37: puts an interface, factory, or proxy between clients and concrete classes.

## Conflicts

- Claim: A port often has one implementation, while Design Patterns challenges structures with one implementation. The challenge accepts a named boundary as an answer, so a real policy port passes and a decorative one does not.
- Evidence:
  - `clean-architecture/clean-architecture.mini.md` line 21: weighs a boundary by volatility, policy importance, substitution value, testability, and cost.
  - `design-patterns/design-patterns.mini.md` line 33: asks for the variation or boundary that a one-implementation structure protects.

## Use Together When

- Use together when implementing adapters, factories, or replaceable gateways around use cases.

## Prefer One When

- Prefer Clean Architecture for layer placement and dependency direction; prefer Design Patterns for object collaboration inside one layer.

## Source Basis

- `clean-architecture/clean-architecture.mini.md` line 14: requires source dependencies to point toward higher-level policy.
- `clean-architecture/clean-architecture.mini.md` line 18: puts interfaces with inner policy and concrete wiring in the composition root.
- `clean-architecture/clean-architecture.mini.md` line 17: lists ports, gateways, presenters, and adapters as the outer layer without describing their object structure.
- `clean-architecture/clean-architecture.mini.md` line 33: introduces a policy-owned port when a use case instantiates infrastructure.
- `clean-architecture/clean-architecture.mini.md` line 21: weighs a boundary by volatility, policy importance, substitution value, testability, and cost.
- `design-patterns/design-patterns.mini.md` line 15: keeps concrete class names at the place where objects are created.
- `design-patterns/design-patterns.mini.md` line 19: chooses the creation pattern by the force that applies.
- `design-patterns/design-patterns.mini.md` line 21: separates Adapter, Facade, and Bridge, which is the choice an outer layer faces.
- `design-patterns/design-patterns.mini.md` line 37: puts an interface, factory, or proxy between clients and concrete classes.
- `design-patterns/design-patterns.mini.md` line 33: asks for the variation or boundary that a one-implementation structure protects.

## Review Notes

- The common claim that both produce too many interfaces was considered. The cited cost and boundary checks answer it locally, so no external source was needed.
