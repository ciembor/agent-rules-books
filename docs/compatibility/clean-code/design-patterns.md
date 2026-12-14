# Clean Code vs Design Patterns

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 20%
Overlap: 36%
Complementarity: 70%

## Loading Decision

Use together when a class is being cleaned up and its conditionals or subclasses hide a real variation: Clean Code makes the code readable locally, and Design Patterns decides whether the variation deserves its own object.

## Book A Pressure

- `clean-code/clean-code.mini.md` line 16: keeps functions small, focused, and at one level of abstraction.
- `clean-code/clean-code.mini.md` line 25: lets design emerge with minimal structure and no needless abstractions.

## Book B Pressure

- `design-patterns/design-patterns.mini.md` line 13: requires direct code unless flexibility is needed.
- `design-patterns/design-patterns.mini.md` line 24: separates Strategy, State, and Template Method.

## Complementary Forces

- Claim: Clean Code notices the symptom inside a class; Design Patterns gives the conditions for a treatment that spans several classes.
- Evidence:
  - `clean-code/clean-code.mini.md` line 33: names a concept when repeated switches appear and lists polymorphism as one option.
  - `design-patterns/design-patterns.mini.md` line 36: narrows that option to conditionals repeated across operations and leaves single ones alone.

## Overlap

- Claim: Both prefer narrow interfaces, revealing names, and construction separated from use.
- Evidence:
  - `clean-code/clean-code.mini.md` line 21: keeps construction and vendor details outside business behavior.
  - `design-patterns/design-patterns.mini.md` line 28: names participants in application terms and accepts a plain function when it is enough.

## Conflicts

- Claim: Behavior spread over collaborating objects can weaken the local reading that Clean Code asks for.
- Evidence:
  - `clean-code/clean-code.mini.md` line 14: wants a path understood without wide jumps.
  - `design-patterns/design-patterns.mini.md` line 17: admits that behavior assembled at run time is harder to follow and limits delegation for that reason.

## Use Together When

- Use together when repeated switches or long subclasses are being cleaned up in a feature that gains new variants.

## Prefer One When

- Prefer Clean Code for naming, function shape, comments, and small edits; prefer Design Patterns when several classes must change how they collaborate.

## Source Basis

- `clean-code/clean-code.mini.md` line 16: keeps functions small, focused, and at one level of abstraction.
- `clean-code/clean-code.mini.md` line 25: lets design emerge with minimal structure and no needless abstractions.
- `clean-code/clean-code.mini.md` line 33: names a concept when repeated switches appear and lists polymorphism as one option.
- `clean-code/clean-code.mini.md` line 21: keeps construction and vendor details outside business behavior.
- `clean-code/clean-code.mini.md` line 14: wants a path understood without wide jumps.
- `design-patterns/design-patterns.mini.md` line 13: requires direct code unless flexibility is needed.
- `design-patterns/design-patterns.mini.md` line 24: separates Strategy, State, and Template Method.
- `design-patterns/design-patterns.mini.md` line 36: narrows that option to conditionals repeated across operations and leaves single ones alone.
- `design-patterns/design-patterns.mini.md` line 28: names participants in application terms and accepts a plain function when it is enough.
- `design-patterns/design-patterns.mini.md` line 17: admits that behavior assembled at run time is harder to follow and limits delegation for that reason.

## Review Notes

- The usual criticism that patterns reduce readability was considered; both mini files already gate abstraction, so it only raised the conflict score slightly.
