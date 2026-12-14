# Design Patterns vs Working Effectively with Legacy Code

Status: reviewed
Research basis: mini-only

Verdict: ✅ Complementary

Conflict: 24%
Overlap: 24%
Complementarity: 70%

## Loading Decision

Use together when legacy code needs a lasting structure after it has tests: WELC creates control and seams first, and Design Patterns then judges which of those seams deserve to stay.

## Book A Pressure

- `design-patterns/design-patterns.mini.md` line 29: evolves toward a pattern when a real change exposes rigidity.
- `design-patterns/design-patterns.mini.md` line 33: asks a one-implementation structure to name what it protects.

## Book B Pressure

- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 9: gains control before improving design.
- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 15: follows the legacy loop from change point to local refactoring.

## Complementary Forces

- Claim: WELC makes structural change safe, and Design Patterns gives the cleanup step a possible destination.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 22: separates the wrapper patterns such a fold can end in.
  - `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 21: folds temporary sprouts and wraps into better design when tests support it.

## Overlap

- Claim: Both separate construction from use and replace hard-coded collaborators with interfaces.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 15: keeps concrete class names where objects are created.
  - `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 32: breaks the first real barrier, such as hidden allocation or a factory call.

## Conflicts

- Claim: A testing seam often has one production implementation, and extracting by subclass uses inheritance for convenience. Design Patterns could remove such a seam too early; the protected boundary is the missing test, and the cleanup duty belongs to WELC.
- Evidence:
  - `design-patterns/design-patterns.mini.md` line 35: replaces a subclass that exists only to reuse code.
  - `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 23: extracts interfaces and overrides factories or calls to break dependencies.

## Use Together When

- Use together when characterization tests are in place and repeated edits show that one behavior varies.

## Prefer One When

- Prefer WELC while behavior is unclear or untested; prefer Design Patterns when tests exist and the remaining question is collaboration.

## Source Basis

- `design-patterns/design-patterns.mini.md` line 29: evolves toward a pattern when a real change exposes rigidity.
- `design-patterns/design-patterns.mini.md` line 33: asks a one-implementation structure to name what it protects.
- `design-patterns/design-patterns.mini.md` line 22: separates the wrapper patterns such a fold can end in.
- `design-patterns/design-patterns.mini.md` line 15: keeps concrete class names where objects are created.
- `design-patterns/design-patterns.mini.md` line 35: replaces a subclass that exists only to reuse code.
- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 9: gains control before improving design.
- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 15: follows the legacy loop from change point to local refactoring.
- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 21: folds temporary sprouts and wraps into better design when tests support it.
- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 32: breaks the first real barrier, such as hidden allocation or a factory call.
- `working-effectively-with-legacy-code/working-effectively-with-legacy-code.mini.md` line 23: extracts interfaces and overrides factories or calls to break dependencies.

## Review Notes

- Order matters for this pair: characterization and seams come first. Each file leads a different phase, so neither overrules the other on the same trigger.
