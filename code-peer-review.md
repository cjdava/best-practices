# IT Engineering Standards (POC)

Version: 1.1.0
Scope: IT (.NET Services)

This document defines enforceable engineering standards for IT services as part of the AI-assisted code review POC.

These rules prioritize clarity, consistency, maintainability, and runtime safety.

---

# Severity Levels

Each rule includes a **severity classification**.

| Severity | Meaning                                               |
| -------- | ----------------------------------------------------- |
| CRITICAL | Must never occur. Causes immediate review failure.    |
| HIGH     | Serious engineering violation. Causes review failure. |
| MEDIUM   | Improvement recommended but does not block merge.     |
| LOW      | Style or maintainability suggestion.                  |

The AI review pipeline uses these severities to determine whether the pull request should fail.

---

# 1. Naming Conventions

## 1.1 Interfaces

Severity: LOW

All interfaces must start with the letter `I`.

Correct:

# Deprecated Compatibility Shim

The canonical .NET checklist now lives at [backend/dotnet/engineering-standards.md](backend/dotnet/engineering-standards.md).

Keep this file only if you need to preserve older links while the repository is being reorganized.

Dependency injection must be used for **application services and external dependencies**.

The following types of dependencies must be injected using **constructor injection**:

* Application services
* Domain services
* Repository classes
* Database contexts
* HTTP clients
* External API clients
* Logging services
* Caching services
* Messaging clients
* Configuration providers

Example (Correct):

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

---

## Avoid Manual Instantiation of Services

Services must **not be created using `new` inside controllers or application classes.**

Incorrect:

```csharp
var orderService = new OrderService();
```

Services must be resolved via dependency injection instead.

---

## Allowed Inline Object Creation

Creating simple **utility or value objects** directly in code is acceptable.

These objects **do not require dependency injection**.

Examples of allowed inline instantiation:

* `Random`
* `Guid`
* `DateTime`
* `TimeSpan`
* simple DTOs or value objects
* collections (`List`, `Dictionary`, etc.)

Example (Allowed):

```csharp
var random = new Random();
var id = Guid.NewGuid();
var now = DateTime.UtcNow;
```

These are considered **lightweight runtime utilities**, not application dependencies.

---

## Controller Dependency Rule

Controllers should depend only on:

* application services
* interfaces representing domain operations

Controllers should **not construct business services directly**.

Incorrect:

```csharp
var service = new OrderService();
```

Correct:

```csharp
public OrderController(IOrderService orderService)
{
    _orderService = orderService;
}
```

---

# 7. Unit Testing

## 7.1 Business Logic Must Be Tested

Severity: MEDIUM

Application layer logic should have unit tests.

---

## 7.2 No External Dependencies in Unit Tests

Severity: HIGH

Unit tests must not:

* Call databases
* Call external APIs
* Depend on environment configuration

Use mocks for dependencies.

---

# 8. Code Cleanliness

## 8.1 Remove Dead Code

Severity: MEDIUM

Unused methods, variables, and commented-out code must not be committed.

---

## 8.2 Avoid Large Methods

Severity: LOW

Methods should be small and focused.

If a method exceeds ~40–50 lines, consider refactoring.

