# OBEY Design Patterns by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides

## Purpose

This repository follows the practical style of **Design Patterns: Elements of Reusable Object-Oriented Software**:
isolate what varies behind stable interfaces, assemble behavior from cooperating objects, and use a pattern only when its flexibility is needed.

All code generation, edits, and reviews must optimize for:
- clients that depend on interfaces instead of concrete classes
- variation that is isolated in one place
- reuse by composition before reuse by inheritance
- patterns chosen by intent and consequences, not by familiar structure
- indirection that pays for itself
- designs that can absorb the changes that are actually expected

This file is a binding engineering policy: `MUST` is binding, `SHOULD` is a strong default, and `MUST NOT` is forbidden.

---

## Primary Directive

A design pattern trades simplicity for a specific kind of flexibility.
Name the flexibility first. If nothing needs it, do not apply the pattern.

When uncertain, answer these questions in order:
1. What varies now, or is expected to vary?
2. Who must not know about that variation?
3. Which pattern has that variation as its purpose?
4. Do the pattern's applicability conditions hold here?
5. Are its liabilities acceptable here?

If the first question has no concrete answer, write the direct code.

---

## Core Design Principles

### Program to an Interface
Rules (MUST unless marked SHOULD or MUST NOT):
- clients commit to an interface, not to a concrete class
- concrete classes are named in as few places as possible, usually where objects are created
- subclasses that share an interface add or override operations; they do not hide operations of the parent
- two objects are interchangeable only when both honor the same interface, not because they share code

### Favor Object Composition over Class Inheritance
Rules (MUST unless marked SHOULD or MUST NOT):
- prefer assembling objects through their interfaces when the goal is to reuse behavior
- use inheritance when the subclass is a true subtype, not only to borrow implementation
- treat a subclass as coupled to its parent's implementation; a change in the parent can force a change in the subclass
- when inheriting, SHOULD inherit from abstract classes that carry little or no implementation
- do not treat inheritance as forbidden; inheritance and composition work together

### Use Delegation Deliberately
Rules (MUST unless marked SHOULD or MUST NOT):
- use delegation when behavior must be composed or replaced at run time
- prefer "has a" over "is a" when the relationship can change
- use delegation only when the design as a whole becomes simpler
- SHOULD use delegation in recognizable forms, such as State, Strategy, or Visitor, so readers can follow it

### Encapsulate What Varies
Rules (MUST unless marked SHOULD or MUST NOT):
- find the aspect that changes and give it its own object
- keep the rest of the program dependent on that object's interface
- do not encapsulate an aspect that has no reason to change

---

## Choosing a Pattern

### Selection Rules
Rules (MUST unless marked SHOULD or MUST NOT):
1. Start from the problem or the expected cause of redesign, not from a pattern name.
2. Compare intents before comparing class diagrams; several patterns share a structure and differ in purpose.
3. Check the applicability conditions against this code.
4. Read the consequences as costs to accept or reject.
5. Consider the simplest candidate first and evolve toward a more flexible pattern when more flexibility is needed.

### Causes of Redesign
- USE a creational pattern when code is tied to the explicit class of the objects it creates.
- USE Chain of Responsibility or Command when code is tied to one hard-coded way of satisfying a request.
- USE Abstract Factory or Bridge when code is tied to a hardware or software platform.
- USE Abstract Factory, Bridge, Memento, or Proxy when clients know how an object is represented, stored, or located.
- USE Builder, Iterator, Strategy, Template Method, or Visitor when an algorithm is likely to change.
- USE Abstract Factory, Bridge, Chain of Responsibility, Command, Facade, Mediator, or Observer when tightly coupled classes cannot change or be reused alone.
- USE Bridge, Chain of Responsibility, Composite, Decorator, Observer, or Strategy when extension by subclassing causes many subclasses.
- USE Adapter, Decorator, or Visitor when a class must change but cannot be modified conveniently.

### Restraint Rules
Rules (MUST unless marked SHOULD or MUST NOT):
- do not apply patterns indiscriminately
- count added indirection, extra objects, and performance cost against the benefit
- leave a simple design alone when the flexibility is not needed

---

## Applying a Pattern

Rules (MUST unless marked SHOULD or MUST NOT):
1. Understand the participants and how they collaborate before writing classes.
2. Name participants in application terms; SHOULD include the pattern role when it helps readers recognize the pattern.
3. Name operations by their application responsibility and keep the naming consistent.
4. Change existing classes only where the pattern touches them.
5. Use the pattern name in design discussion and documentation so the intent is explicit.
6. Adapt the implementation to the language; a pattern fixes intent and collaboration, not a class diagram.

---

## Creational Patterns

### Abstract Factory
Use when:
- the system must be configured with one of several families of related products
- products of one family must be used together

Rules (MUST unless marked SHOULD or MUST NOT):
- choose the concrete factory in one place
- clients use only the abstract product interfaces
- expect new kinds of products to be expensive, because the factory interface and every factory must change

### Builder
Use when:
- the steps that construct a complex object should be independent of its parts
- the same construction process must produce different representations

Rules (MUST unless marked SHOULD or MUST NOT):
- keep the product's internal structure hidden behind the builder interface
- retrieve the product only when construction is finished

### Factory Method
Use when:
- a class cannot anticipate which class it must create
- subclasses should decide what is created

Rules (MUST unless marked SHOULD or MUST NOT):
- do not add a factory method when the created class never changes
- do not force clients to subclass a creator only to change one product
- SHOULD start here when some creation flexibility is needed, and move to another creational pattern when more is required

### Prototype
Use when:
- the classes to instantiate are known only at run time
- a factory hierarchy would only mirror the product hierarchy
- instances have few combinations of state and cloning is simpler than configuring

Rules (MUST unless marked SHOULD or MUST NOT):
- define whether a clone is shallow or deep
- check circular references and members that cannot be copied before choosing this pattern

### Singleton
Use when:
- there must be exactly one instance, and clients need a well-known access point

Rules (MUST unless marked SHOULD or MUST NOT):
- justify why more than one instance would be wrong, not only unnecessary
- keep access behind one operation so the number of instances can change later
- MUST NOT use Singleton when a second instance would be harmless

---

## Structural Patterns

### Adapter
Use when:
- an existing class is useful but its interface does not match what clients need

Rules (MUST unless marked SHOULD or MUST NOT):
- keep the adapter focused on the target interface; it may supply functionality that interface promises and the adaptee lacks
- SHOULD prefer an object adapter when the adaptee has subclasses that must also be adapted

### Bridge
Use when:
- an abstraction and its implementation must vary independently
- a class hierarchy is multiplying because it mixes two dimensions of variation

Rules (MUST unless marked SHOULD or MUST NOT):
- split the two dimensions into separate hierarchies
- keep implementation details out of the client-facing abstraction

### Composite
Use when:
- objects form part-whole hierarchies
- clients should treat single objects and groups the same way

Rules (MUST unless marked SHOULD or MUST NOT):
- keep client code free of type checks between leaf and composite
- enforce restrictions on allowed children explicitly, because the type system will not do it for you

### Decorator
Use when:
- responsibilities must be added to individual objects, combined freely, or withdrawn
- subclassing every combination would cause too many classes

Rules (MUST unless marked SHOULD or MUST NOT):
- a decorator keeps the interface of the object it decorates
- do not rely on object identity through a decorator
- keep the order and number of decorators understandable, because many small similar objects are hard to learn and debug

### Facade
Use when:
- most clients need a simple view of a complex subsystem
- clients depend on too many subsystem classes
- subsystems are layered and need one entry point per layer

Rules (MUST unless marked SHOULD or MUST NOT):
- define a simpler, higher-level interface instead of forwarding every subsystem operation
- allow clients with special needs to use the subsystem directly unless isolation is the goal

### Flyweight
Use only when all of these hold:
- the application uses a very large number of objects
- storage cost is high because of that number
- most state can be moved outside the object
- few shared objects can replace many separate ones
- the application does not depend on object identity

Rules (MUST unless marked SHOULD or MUST NOT):
- separate shared intrinsic state from extrinsic state passed in by clients
- compare the storage saved with the cost of finding or computing extrinsic state

### Proxy
Use when access to an object needs a stand-in:
- a remote proxy represents an object in another address space
- a virtual proxy creates an expensive object on demand
- a protection proxy controls access rights
- a smart reference does extra work on access, such as loading or locking

Rules (MUST unless marked SHOULD or MUST NOT):
- keep the interface of the real subject
- document costs the proxy hides, such as remote access or delayed creation

---

## Behavioral Patterns

### Chain of Responsibility
Use when:
- several objects could take a request, and which one will is decided at run time

Rules (MUST unless marked SHOULD or MUST NOT):
- define what happens when no handler accepts the request
- check that the chain is configured correctly

### Command
Use when requests must be:
- passed as parameters
- queued, scheduled, or logged
- undone or replayed
- grouped into one higher-level operation

Rules (MUST unless marked SHOULD or MUST NOT):
- keep the sender independent of the receiver
- store enough state to reverse the effect when undo is required
- use a plain function or callback when none of these needs exist

### Interpreter
Use when:
- the language has a simple grammar and efficiency is not critical

Rules (MUST unless marked SHOULD or MUST NOT):
- use a parser generator or another tool when the grammar is complex
- consider Visitor when new interpretations keep being added

### Iterator
Use when:
- clients need to traverse an aggregate without knowing its representation
- several traversals must be supported or active at once

Rules (MUST unless marked SHOULD or MUST NOT):
- use the language's iteration protocol when it already provides this pattern
- define behavior when the aggregate changes during traversal

### Mediator
Use when:
- a set of objects communicates in well-defined but complex ways
- objects are hard to reuse because they refer to many others

Rules (MUST unless marked SHOULD or MUST NOT):
- colleagues communicate through the mediator, not directly
- watch the mediator's size; it trades complex interaction for complexity in one class and can become a monolith

### Memento
Use when:
- state must be saved and restored without exposing the object's internals

Rules (MUST unless marked SHOULD or MUST NOT):
- only the originator reads the contents of a memento
- check the cost of copying and keeping state before choosing this pattern
- define who discards saved states

### Observer
Use when:
- a change in one object must update others, and their number or types are not known in advance

Rules (MUST unless marked SHOULD or MUST NOT):
- the subject knows only the observer interface
- check for cascades of updates before adding an observer to a subject that others observe
- tell observers what changed when finding out would be expensive
- define when observers are attached and detached

### State
Use when:
- an object must act differently in each of its states
- several operations repeat the same conditional over state

Rules (MUST unless marked SHOULD or MUST NOT):
- put the behavior of one state in one place
- make transitions explicit and decide who owns them
- accept more classes only when the number of states or repeated conditionals justifies them

### Strategy
Use when:
- related classes differ only in behavior
- several variants of an algorithm are needed
- a conditional selects between whole algorithms

Rules (MUST unless marked SHOULD or MUST NOT):
- use it only when the variation matters to clients, because clients must know how strategies differ
- keep the interface between context and strategy small
- keep shared strategies free of state between calls

### Template Method
Use when:
- the steps of an algorithm are fixed and only some of them vary
- duplicated behavior in subclasses can be moved to one place

Rules (MUST unless marked SHOULD or MUST NOT):
- state which operations must be overridden and which are optional hooks
- keep the number of operations that subclasses must override small

### Visitor
Use when:
- many unrelated operations must run over a stable object structure

Rules (MUST unless marked SHOULD or MUST NOT):
- MUST NOT use Visitor when element classes are added often; define the operations in the elements instead
- check whether visitors would force elements to expose internal state

---

## Telling Similar Patterns Apart

- USE Adapter to make two existing interfaces work together; USE Bridge to plan for an abstraction with several implementations; USE Facade to define a new, simpler interface.
- USE Decorator to add responsibilities; USE Composite to represent structure; USE Proxy to control access to a subject.
- USE State when behavior follows the object's own state; USE Strategy when a client or configuration chooses an algorithm.
- USE Strategy to replace a whole algorithm by composition; USE Template Method to vary steps of an algorithm by inheritance.
- USE Observer to distribute communication; USE Mediator to centralize it. Observers are easier to reuse, and a mediator's flow is easier to understand.
- USE Factory Method when a subclass decides what is created; USE Abstract Factory, Builder, or Prototype when an object passed to the system decides.
- USE Command to bind one sender to one receiver; USE Observer when one sender has a changing number of receivers; USE Chain of Responsibility when the receiver is found at run time.

---

## Refactoring Toward Patterns

Rules (MUST unless marked SHOULD or MUST NOT):
- treat patterns as targets for reorganizing a design when a real change exposes rigidity
- SHOULD replace reuse by inheritance with composition when class hierarchies stop matching the problem
- separate changing behavior from stable behavior before introducing a pattern
- use a pattern early only when the changing requirement is already known

---

## Code Generation Rules

When generating code, apply this order:
1. write the direct solution
2. identify variation that exists now or is a stated requirement
3. isolate that variation behind an interface
4. compare the pattern's applicability and consequences with the direct solution
5. apply the smallest pattern that isolates the variation
6. name the participants in application terms

Default choices:
- one algorithm -> plain function or method
- several algorithms selected at run time -> Strategy or a function parameter
- combinations of optional responsibilities -> Decorator
- incompatible existing interface -> Adapter
- two independent dimensions of variation -> Bridge
- repeated conditionals over the same state -> State

Avoid by default:
- one interface with one implementation and no boundary to protect
- a factory for a class that never varies
- a class hierarchy for behavior that a parameter can express

---

## Review Rules

When reviewing code, actively look for:
- concrete classes named throughout client code that should know only an interface
- subclasses that exist only to reuse code
- subclass counts that multiply with each new option
- the same state or type conditional repeated across operations
- patterns whose variation does not exist
- pattern names used for code that does not have the pattern's intent
- a Singleton without a reason for exactly one instance
- a Mediator or Facade that absorbs unrelated behavior
- an Observer chain with updates nobody can trace
- a Visitor over element classes that keep changing

---

## Forbidden Patterns

### Pattern Theater
- patterns added to make code look designed
- class names that list several patterns and no application meaning

### Speculative Flexibility
- factories, strategies, or bridges for variants nobody has asked for

### Inheritance as a Toolbox
- subclassing to reach useful methods of an unrelated class

### Structure without Intent
- choosing a pattern because its class diagram looks similar

---

## Testing Rules

1. Test clients against the interface, so any conforming implementation can be used.
2. Run the same behavioral checks against every interchangeable implementation.
3. Test the conditions a pattern leaves open: unhandled requests in a chain, update order in observers, and nesting order in decorators.
4. Test undo and restore through observable behavior, not through stored internals.

---

## Review Checklist

Before finalizing any change, verify:
- Can we name the variation that each pattern isolates?
- Do the pattern's applicability conditions hold in this code?
- Did we accept its liabilities knowingly?
- Would direct code be clearer today?
- Do clients depend on interfaces rather than concrete classes?
- Is inheritance used for subtyping and not only for code reuse?
- Did we choose by intent rather than by similar structure?
- Are the participants named in application terms?

If any answer is wrong for this code, revise before shipping.

---

## Final Instruction

When uncertain, choose the design that:
1. isolates the variation that really exists
2. keeps clients dependent on interfaces
3. composes objects before extending classes
4. adds the least indirection
5. uses a pattern's name only when its intent applies

Reject patterns applied for their own sake and rigid designs that a known change will break.
