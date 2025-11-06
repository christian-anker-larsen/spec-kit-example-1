<!--
SYNC IMPACT REPORT
==================
Version Change: [Initial] → 1.0.0
Modified Principles: N/A (initial constitution)
Added Sections:
  - All 5 SOLID principles
  - Code Quality Standards
  - Development Workflow
  - Governance
Removed Sections: N/A
Templates Status:
  ✅ plan-template.md - Constitution Check section compatible
  ✅ spec-template.md - User story requirements align with SRP/ISP
  ✅ tasks-template.md - Task organization supports principle compliance
  ⚠️ Command templates - No command/*.md files found to update
Follow-up TODOs:
  - Set RATIFICATION_DATE when constitution is formally adopted
-->

# my-app Constitution

## Core Principles

### I. Single Responsibility Principle (SRP)

Each class, module, or function MUST have one and only one reason to change.

**Rules**:
- Every class/module addresses exactly one concern or abstraction
- If describing a component requires "and", it likely violates SRP
- Separate business logic from infrastructure concerns (data access, I/O, etc.)
- Split large modules by responsibility axis, not just size

**Rationale**: SRP ensures maintainability by preventing ripple effects. When business
rules change, only business logic modules need updates. When storage mechanisms change,
only data access layers are affected. This principle is the foundation of clean architecture.

### II. Open/Closed Principle (OCP)

Software entities MUST be open for extension but closed for modification.

**Rules**:
- Use abstractions (interfaces, protocols) to define contracts
- Extend behavior via inheritance, composition, or strategy patterns—not by editing existing code
- New requirements should add new classes, not modify existing stable ones
- Prefer dependency injection over hardcoded dependencies

**Rationale**: Modifying working code introduces regression risk. OCP enables adding
features by composing new implementations without touching battle-tested code. This is
achieved through polymorphism and abstraction layers.

### III. Liskov Substitution Principle (LSP)

Subtypes MUST be substitutable for their base types without altering correctness.

**Rules**:
- Derived classes must honor all contracts (preconditions, postconditions, invariants) of base classes
- Do not strengthen preconditions or weaken postconditions in subclasses
- Avoid overriding methods to throw exceptions the base type doesn't declare
- If you cannot use a subclass everywhere the base class is expected, redesign the hierarchy

**Rationale**: LSP ensures polymorphism works correctly. Violating LSP forces clients
to perform type-checking or special-casing, defeating the purpose of abstraction and
leading to fragile code.

### IV. Interface Segregation Principle (ISP)

Clients MUST NOT be forced to depend on interfaces they do not use.

**Rules**:
- Split large interfaces into smaller, client-specific contracts
- A class should implement only the methods it actually needs
- Prefer multiple focused interfaces over one monolithic interface
- If an interface has optional methods, it's a design smell—split it

**Rationale**: Fat interfaces create unnecessary coupling. A client depending on
methods it doesn't use is vulnerable to changes in those methods. ISP promotes
cohesion and minimizes the blast radius of changes.

### V. Dependency Inversion Principle (DIP)

High-level modules MUST NOT depend on low-level modules; both MUST depend on abstractions.

**Rules**:
- Depend on interfaces/protocols, not concrete implementations
- Inject dependencies via constructors or setters (Dependency Injection)
- Business logic should never import infrastructure libraries directly
- Use adapters/ports to isolate external dependencies (databases, APIs, file systems)

**Rationale**: DIP inverts control flow to match semantic dependency flow. It enables
testability (mock implementations), flexibility (swap implementations), and adherence
to clean architecture (core logic isolated from frameworks and tools).

## Code Quality Standards

**Testability**:
- All business logic MUST be unit-testable in isolation
- Test doubles (mocks, stubs, fakes) MUST be trivial to create due to DIP
- Aim for >80% code coverage on core logic; 100% on critical paths

**Readability**:
- Code MUST be self-documenting; comments explain "why", not "what"
- Function/method length SHOULD NOT exceed 20–30 lines
- Cyclomatic complexity SHOULD remain below 10 per function

**Immutability**:
- Prefer immutable data structures and pure functions where feasible
- Side effects MUST be isolated and clearly marked (e.g., I/O operations)

## Development Workflow

**Code Reviews**:
- All changes require review by at least one peer
- Reviewers MUST verify adherence to all five SOLID principles
- Reject changes that violate SRP, OCP, LSP, ISP, or DIP unless exceptional justification is documented

**Refactoring Discipline**:
- Red-Green-Refactor cycle: write failing test, make it pass, refactor while tests stay green
- Refactoring MUST NOT change observable behavior (validated by existing test suite)

**Documentation**:
- Public APIs require examples and contract documentation (pre/post-conditions)
- Architectural Decision Records (ADRs) MUST be created for principle trade-offs

## Governance

**Amendment Procedure**:
- Proposed changes to this constitution require a written rationale
- Changes affecting core principles (I-V) require approval from project maintainers
- All amendments MUST include a migration plan if existing code is non-compliant

**Versioning Policy**:
- MAJOR version: removal or redefinition of a core principle
- MINOR version: new sections or expanded guidance added
- PATCH version: clarifications, wording improvements, typo fixes

**Compliance Review**:
- Constitution compliance MUST be checked during code reviews
- Violations require either code correction or a documented exception with ADR
- Quarterly audits to identify systemic violations and update guidance

**Version**: 1.0.0 | **Ratified**: 2025-11-06 | **Last Amended**: 2025-11-06
