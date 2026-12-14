# Design Patterns vs Patterns of Enterprise Application Architecture

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 15%
Overlap: 34%
Complementarity: 76%

## Loading Decision

Use together when an enterprise boundary is already chosen and its classes need an internal structure. PoEAA covers application layers, persistence, and remote access; Design Patterns covers collaboration between individual objects.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 14: chooses by intent and then checks applicability and consequences.
- `design-patterns/design-patterns.mini.md` line 22: separates Decorator, Proxy, and Composite.

## Book B Pressure

- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 13: makes responsibility ownership explicit before naming patterns.
- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 27: uses base patterns only for concrete pressure.

## Complementary Forces

- Claim: The two catalogs work at different sizes: a PoEAA pattern names a role in the application, and a GoF pattern can implement part of that role.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 22: offers Proxy as a structure that controls access, which is one way to load on demand.
  - `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 20: uses Lazy Load only where hidden database access will not surprise callers.

## Overlap

- Claim: Both choose a pattern by force and reject structure that only forwards calls.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 33: removes a wrapper that cannot name what it protects.
  - `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 43: treats forwarding layers and generic repositories as review blockers.

## Conflicts

- Claim: Following both can stack two catalogs on a simple flow. Each file sets its own gate, but neither counts the structure that the other adds.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 19: offers four creation patterns that such a script rarely needs.
  - `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 15: accepts Transaction Script for short, independent, simple flows.

## Use Together When

- Use together when implementing gateways, mappers, lazy loading, or plugins with interchangeable object collaborators.

## Prefer One When

- Prefer PoEAA for layering, persistence, transactions, sessions, and remote boundaries; prefer Design Patterns when the problem stays inside one process and one layer.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 14: chooses by intent and then checks applicability and consequences.
- `design-patterns/design-patterns.mini.md` line 22: separates Decorator, Proxy, and Composite.
- `design-patterns/design-patterns.mini.md` line 22: offers Proxy as a structure that controls access, which is one way to load on demand.
- `design-patterns/design-patterns.mini.md` line 33: removes a wrapper that cannot name what it protects.
- `design-patterns/design-patterns.mini.md` line 19: offers four creation patterns that such a script rarely needs.
- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 13: makes responsibility ownership explicit before naming patterns.
- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 27: uses base patterns only for concrete pressure.
- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 20: uses Lazy Load only where hidden database access will not surprise callers.
- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 43: treats forwarding layers and generic repositories as review blockers.
- `patterns-of-enterprise-application-architecture/patterns-of-enterprise-application-architecture.mini.md` line 15: accepts Transaction Script for short, independent, simple flows.

## Review Notes

- Both are pattern catalogs, so substitution was considered. They share few patterns and work at different sizes, so overlap stays below complementarity.
