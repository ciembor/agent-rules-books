# OBEY Design Patterns by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides

## When to use

Use when designing or reviewing object collaboration, choosing or removing a design pattern, replacing inheritance, isolating variation, or reducing dependence on concrete classes.

## Primary bias to correct

A pattern is not proof of good design. It buys one kind of flexibility with extra indirection, so name the variation it isolates before adding it.

## Decision rules

- Apply a pattern only when its flexibility is needed now or by a known requirement; otherwise write the direct code.
- Choose by intent, not by class diagram: start from what varies, who must not know it, and the expected cause of redesign, then check applicability and consequences.
- Program to interfaces. Keep concrete class names where objects are created, and make clients depend on behavior that every implementation honors.
- Favor composition over inheritance for reuse. Inherit for a true subtype, preferably from an abstract class, because a subclass depends on its parent's implementation.
- Use delegation only when the design as a whole becomes simpler; behavior assembled at run time is harder to follow than static code.
- Encapsulate the aspect that varies in its own object, and leave stable aspects alone.
- Creation: use Factory Method when subclasses decide what to create, Abstract Factory for families used together, Builder for stepwise construction with different representations, and Prototype for classes known only at run time.
- Use Singleton only when exactly one instance is a requirement and clients need a well-known access point; a second harmless instance means no Singleton.
- Interfaces: use Adapter to fit an existing incompatible interface, Facade to define a simpler entry to a subsystem, and Bridge when abstraction and implementation must vary independently.
- Wrapping: use Decorator to add or combine responsibilities, Proxy to control access, and Composite to treat parts and wholes uniformly; keep the wrapped interface and do not rely on object identity.
- Use Flyweight only when object count and storage cost are high, most state can be external, few shared objects suffice, and identity does not matter.
- Algorithms: use Strategy when clients choose between whole algorithms, State when behavior follows an object's own state, and Template Method when fixed steps have a few overridable parts.
- Requests: use Command when requests are queued, logged, undone, or passed around, and Chain of Responsibility when the handler is found at run time; define what happens to an unhandled request.
- Communication: use Observer when dependents are unknown or changing, and Mediator when interactions are complex; watch for update cascades and for a mediator that becomes a monolith.
- Use Visitor only over a stable set of element classes, Iterator to hide representation during traversal, Memento to restore state without exposing it, and Interpreter only for simple grammars.
- Adapt the pattern to the language: a function, parameter, or built-in protocol may be enough. Name participants in application terms.
- Treat patterns as refactoring targets: start simple and evolve when a real change exposes rigidity.

## Trigger rules

- When adding an interface, factory, strategy, or wrapper with one implementation, name the variation or boundary it protects, or remove it.
- When each new option multiplies subclasses, split the dimensions with Bridge or compose options with Decorator or Strategy.
- When a subclass exists only to reuse code, hold the reused object instead of inheriting from it.
- When several operations repeat the same conditional over state or algorithm, consider State or Strategy; leave a single local conditional alone.
- When clients name concrete classes or know how objects are stored or located, put an interface, factory, or proxy between them.
- When two patterns look alike, compare intents: access or responsibility, existing or planned interface, own state or client choice.
- When element classes change often, do not use Visitor; keep the operations in the elements.
- When an update has effects nobody can trace, document the dependency order or centralize it.

## Final checklist

- Can each pattern be justified by a variation that exists or is required?
- Do the pattern's applicability conditions hold, and are its costs accepted?
- Would direct code, a function, or a parameter be clearer?
- Do clients depend on interfaces, with concrete classes named only at creation?
- Is inheritance used for subtyping rather than only for reuse?
- Was the pattern chosen by intent and named in application terms?
