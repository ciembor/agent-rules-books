# OBEY Design Patterns by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides

Canonical full source: [full.md](full.md)

## Compression decisions

- First run under `_rule-workbench/PROCESS.md`. The full source was written from the 1994 book: the design principles in chapter 1, the applicability, consequences, and implementation sections of the 23 patterns, the pattern comparisons closing chapters 3 to 5, and chapter 6.
- `mini.md` keeps decisions that change code: the restraint rule, selection by intent, interface and composition defaults, one line per group of patterns with the force that separates them, and triggers for both missing and unneeded patterns.
- `nano.md` keeps the restraint rule, the main defaults, and Singleton, because unneeded patterns are the most likely model shortcut. The other individual patterns are intentionally lost.
- `Testing Rules`, the function and language-feature alternatives, and the one-implementation review signal are applications of the book's interface, consequence, and restraint guidance to current code. The book has no chapter on testing.

## Mini mapping

Decision rules:

- `M1` Apply a pattern only when its flexibility is needed now or by a known requirement. Source: `Primary Directive` (20-32), `Restraint Rules` (88-92), `Code Generation Rules` (362-383).
- `M2` Choose by intent: what varies, who must not know it, expected cause of redesign, applicability, consequences. Source: `Primary Directive` (20-32), `Selection Rules` (70-76), `Causes of Redesign` (78-86).
- `M3` Program to interfaces; name concrete classes where objects are created. Source: `Program to an Interface` (38-43).
- `M4` Favor composition for reuse; inherit for true subtypes, preferably from abstract classes. Source: `Favor Object Composition over Class Inheritance` (45-51).
- `M5` Use delegation only when the design as a whole becomes simpler. Source: `Use Delegation Deliberately` (53-58).
- `M6` Encapsulate the varying aspect and leave stable aspects alone. Source: `Encapsulate What Varies` (60-64).
- `M7` Choose Factory Method, Abstract Factory, Builder, or Prototype by creation force. Source: `Abstract Factory` (110-118), `Builder` (120-127), `Factory Method` (129-137), `Prototype` (139-147).
- `M8` Use Singleton only when exactly one instance is required and needs a well-known access point. Source: `Singleton` (149-156).
- `M9` Separate Adapter, Facade, and Bridge by intent. Source: `Adapter` (162-168), `Bridge` (170-177), `Facade` (198-206), `Telling Similar Patterns Apart` (340-348).
- `M10` Separate Decorator, Proxy, and Composite by intent; keep the interface and avoid identity assumptions. Source: `Composite` (179-186), `Decorator` (188-196), `Proxy` (220-229), `Telling Similar Patterns Apart` (340-348).
- `M11` Use Flyweight only when all of its conditions hold. Source: `Flyweight` (208-218).
- `M12` Choose Strategy, State, or Template Method by who selects the behavior and how much of the algorithm varies. Source: `State` (300-308), `Strategy` (310-319), `Template Method` (321-328), `Telling Similar Patterns Apart` (340-348).
- `M13` Use Command and Chain of Responsibility for concrete request needs, and define unhandled requests. Source: `Chain of Responsibility` (235-241), `Command` (243-253).
- `M14` Choose Observer or Mediator by communication shape and watch cascades and monoliths. Source: `Mediator` (272-279), `Observer` (290-298), `Telling Similar Patterns Apart` (340-348).
- `M15` Keep Visitor, Iterator, Memento, and Interpreter inside their narrow conditions. Source: `Interpreter` (255-261), `Iterator` (263-270), `Memento` (281-288), `Visitor` (330-336).
- `M16` Adapt the pattern to the language and name participants in application terms. Source: `Applying a Pattern` (96-104), `Code Generation Rules` (362-383).
- `M17` Treat patterns as refactoring targets and evolve when a change exposes rigidity. Source: `Refactoring Toward Patterns` (352-358), `Selection Rules` (70-76).

Trigger rules:

- `M18` One-implementation interfaces, factories, strategies, or wrappers must name what they protect or be removed. Source: `Restraint Rules` (88-92), `Code Generation Rules` (362-383), `Forbidden Patterns` (403-416).
- `M19` Subclasses that multiply per option trigger Bridge, Decorator, or Strategy. Source: `Causes of Redesign` (78-86), `Bridge` (170-177), `Decorator` (188-196), `Review Rules` (387-399).
- `M20` Subclasses that exist only for reuse trigger composition. Source: `Favor Object Composition over Class Inheritance` (45-51), `Forbidden Patterns` (403-416), `Review Rules` (387-399).
- `M21` Repeated state or algorithm conditionals trigger State or Strategy. Source: `State` (300-308), `Strategy` (310-319), `Code Generation Rules` (362-383), `Review Rules` (387-399).
- `M22` Clients that know concrete classes, storage, or location trigger an interface, factory, or proxy. Source: `Program to an Interface` (38-43), `Causes of Redesign` (78-86), `Review Rules` (387-399).
- `M23` Look-alike patterns trigger an intent comparison. Source: `Selection Rules` (70-76), `Telling Similar Patterns Apart` (340-348), `Forbidden Patterns` (403-416).
- `M24` Frequently changing element classes rule out Visitor. Source: `Visitor` (330-336), `Review Rules` (387-399).
- `M25` Untraceable updates trigger a documented order or central owner. Source: `Observer` (290-298), `Mediator` (272-279), `Review Rules` (387-399).

Final checklist:

- The `mini.md` checklist restates `M1`-`M25`; it adds no separate retained rule.

## Nano mapping

Decision rules:

- `N1` Apply a pattern only when its flexibility is needed. Source: `Primary Directive` (20-32), `Restraint Rules` (88-92).
- `N2` Isolate what varies and leave stable parts direct. Source: `Encapsulate What Varies` (60-64), `Code Generation Rules` (362-383).
- `N3` Program to interfaces; name concrete classes only at creation. Source: `Program to an Interface` (38-43).
- `N4` Favor composition over inheritance for reuse. Source: `Favor Object Composition over Class Inheritance` (45-51).
- `N5` Choose by intent, applicability, and consequences. Source: `Selection Rules` (70-76), `Telling Similar Patterns Apart` (340-348).
- `N6` Use Singleton only for a required single instance. Source: `Singleton` (149-156).
- `N7` Prefer a function, parameter, or language feature when it is enough. Source: `Applying a Pattern` (96-104), `Code Generation Rules` (362-383).

Trigger rules:

- `N8` Structures with one implementation must name what they protect or be removed. Source: `Restraint Rules` (88-92), `Code Generation Rules` (362-383), `Forbidden Patterns` (403-416).
- `N9` Options that multiply subclasses trigger composition. Source: `Causes of Redesign` (78-86), `Decorator` (188-196), `Bridge` (170-177).
- `N10` Repeated state or algorithm conditionals trigger State or Strategy. Source: `State` (300-308), `Strategy` (310-319).
- `N11` Hard-to-trace indirection triggers simplification or centralization. Source: `Use Delegation Deliberately` (53-58), `Observer` (290-298), `Mediator` (272-279).

Final checklist:

- The `nano.md` checklist restates `N1`-`N11`; it adds no separate retained rule.

## Section coverage review

- `Purpose` (3-16): covered by `M1`, `M3`, `M4`, `M6`, `N1`, and `N3`; binding-policy wording is intentionally lost because the compressed files are themselves rule artifacts.
- `Primary Directive` (20-32): covered by `M1`, `M2`, `N1`.
- `Core Design Principles` (36-64): covered by `M3`, `M4`, `M5`, `M6`, `M20`, `M22`, `N2`, `N3`, `N4`, `N11`.
- `Choosing a Pattern` (68-92): covered by `M1`, `M2`, `M17`, `M18`, `M19`, `M22`, `M23`, `N1`, `N5`, `N8`, `N9`.
- `Applying a Pattern` (96-104): covered by `M16`, `N7`.
- `Creational Patterns` (108-156): covered by `M7`, `M8`, `N6`; per-pattern implementation advice is collapsed into the force that selects the pattern.
- `Structural Patterns` (160-229): covered by `M9`, `M10`, `M11`, `M19`, `N9`; per-pattern implementation advice is collapsed into the force that selects the pattern.
- `Behavioral Patterns` (233-336): covered by `M12`, `M13`, `M14`, `M15`, `M21`, `M24`, `M25`, `N10`, `N11`; per-pattern implementation advice is collapsed into the force that selects the pattern.
- `Telling Similar Patterns Apart` (340-348): covered by `M9`, `M10`, `M12`, `M14`, `M23`, `N5`.
- `Refactoring Toward Patterns` (352-358): covered by `M17`.
- `Code Generation Rules` (362-383): covered by `M1`, `M16`, `M18`, `M21`, `N2`, `N7`, `N8`.
- `Review Rules` (387-399): covered by `M19`, `M20`, `M21`, `M22`, `M24`, `M25`.
- `Forbidden Patterns` (403-416): covered by `M18`, `M20`, `M23`, `N8`.
- `Testing Rules` (420-425): intentionally lost from both compressed files to keep them focused on pattern choice; `M13` keeps the unhandled-request case.
- `Review Checklist` (429-441): covered by the `mini.md` and `nano.md` final checklists.
- `Final Instruction` (445-454): covered by `M1`, `M3`, `M4`, `M16`, `N1`, `N3`, and `N4`.
