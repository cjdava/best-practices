# .NET Engineering Standards

Version: 1.1.0
Scope: .NET Services

This document defines enforceable engineering standards for .NET services and serves as the canonical backend dotnet checklist for the review agent.

These rules prioritize clarity, consistency, maintainability, and runtime safety.

---

## Severity Levels

Each rule includes a severity classification.

| Severity | Meaning |
| --- | --- |
| CRITICAL | Must never occur. Causes immediate review failure. |
| HIGH | Serious engineering violation. Causes review failure. |
| MEDIUM | Improvement recommended but does not block merge. |
| LOW | Style or maintainability suggestion. |

---

## 1. Naming Conventions

### 1.1 Interfaces

Severity: LOW

All interfaces must start with the letter `I`.

### 1.2 Dependency Injection

Dependency injection must be used for application services and external dependencies.

The following types of dependencies must be injected using constructor injection:

- Application services
- Domain services
- Repository classes
- Database contexts
- HTTP clients
- External API clients
- Logging services
- Caching services
- Messaging clients
- Configuration providers

Example:

```csharp
public class OrderController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrderController(IOrderService orderService)
    {
        _orderService = orderService;
    }
}
```

### 1.3 Avoid Manual Instantiation of Services

Services must not be created using `new` inside controllers or application classes.

### 1.4 Allowed Inline Object Creation

Creating simple utility or value objects directly in code is acceptable.

Examples include `Random`, `Guid`, `DateTime`, `TimeSpan`, simple DTOs or value objects, and collections.

---

## 2. Controller Design

Controllers should depend only on application services and interfaces representing domain operations.

Controllers should not construct business services directly.

---

## 3. Unit Testing

### 3.1 Business Logic Must Be Tested

Severity: MEDIUM

Application layer logic should have unit tests.

### 3.2 No External Dependencies in Unit Tests

Severity: HIGH

Unit tests must not call databases, external APIs, or depend on environment configuration. Use mocks for dependencies.

---

## 4. Code Cleanliness

### 4.1 Remove Dead Code

Severity: MEDIUM

Unused methods, variables, and commented-out code must not be committed.

### 4.2 Avoid Large Methods

Severity: LOW

Methods should be small and focused. If a method exceeds roughly 40–50 lines, consider refactoring.
