# OBEY Design Patterns by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides

## When to use

Use as a compact guide when structuring object collaboration or considering a design pattern.

## Primary bias to correct

A pattern is a cost paid for flexibility. No real variation means no pattern.

## Decision rules

- Apply a pattern only when its flexibility is needed now or by a known requirement.
- Find what varies, isolate it behind an interface, and leave stable parts direct.
- Program to interfaces; name concrete classes only where objects are created.
- Favor composition over inheritance for reuse; inherit only for true subtypes.
- Choose by intent and check applicability and consequences; similar class diagrams solve different problems.
- Use Singleton only when exactly one instance is a requirement.
- Prefer a function, parameter, or language feature when it isolates the variation well enough.

## Trigger rules

- If an interface, factory, strategy, or wrapper has one implementation, name what it protects or remove it.
- If options multiply subclasses, compose them.
- If the same state or algorithm conditional repeats across operations, consider State or Strategy.
- If indirection makes behavior hard to trace, simplify or centralize it.

## Final checklist

- Real variation named?
- Applicability checked and costs accepted?
- Simpler direct code rejected for a reason?
- Composition and interfaces used where reuse and change need them?
