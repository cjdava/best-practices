# PE IT Engineering Standards (POC)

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

* IOrderService
* IProcessHandler

Incorrect:

* OrderService (if interface)

---

## 1.2 Classes

Severity: MEDIUM

* Class names must use PascalCase.
* Class names should clearly describe responsibility.
* Avoid generic names such as `Helper`, `Manager`, or `Processor`.

---

## 1.3 Methods

Severity: MEDIUM

* Public and protected methods must use PascalCase.
* Private methods must use camelCase.
* Method names must clearly describe behavior.
* Avoid ambiguous names such as `HandleData()` or `Process()` without context.

Examples:

Public:

* CreateOrder()
* ValidateRequest()

Private:

* validateInput()
* mapToDomain()

---

## 1.4 Variables

Severity: LOW

* Variables must use camelCase.
* Avoid single-letter variable names (except in loops).
* Boolean variables should be prefixed with `is`, `has`, or `can`.

Example:

* isActive
* hasPermission

---

# 2. Exception Handling

## 2.1 No Silent Catch Blocks

Severity: HIGH

Empty catch blocks are not allowed.

Incorrect:

```
try
{
    // logic
}
catch (Exception)
{
}
```

Exceptions must be logged or handled properly.

---

## 2.2 Do Not Swallow Exceptions

Severity: HIGH

Exceptions must not be swallowed without logging.

If rethrowing, use:

```
throw;
```

Not:

```
throw ex;
```

---

## 2.3 Use Specific Exceptions

Severity: MEDIUM

Avoid throwing generic Exception.

Incorrect:

```
throw new Exception("Error");
```

Correct:

```
throw new InvalidOperationException("Invalid order state.");
```

---

# 3. Null Reference Safety

## 3.1 Validate Method Inputs

Severity: HIGH

Public methods must validate input parameters.

Example:

```
if (request == null)
    throw new ArgumentNullException(nameof(request));
```

---

## 3.2 Use Null-Coalescing Where Appropriate

Severity: LOW

Use the `??` operator to provide safe defaults where applicable.

Example:

```
var name = inputName ?? "Unknown";
```

---

## 3.3 Avoid Unchecked Null Usage

Severity: HIGH

* Public methods must validate input parameters.
* Use the null-coalescing operator (`??`) where appropriate.
* Validate injected dependencies in constructors.
* Collections must be properly instantiated before use.

---

# 4. Logging Best Practices

## 4.1 Do Not Log Sensitive Data

Severity: CRITICAL

Never log:

* Passwords
* Tokens
* Personal identifiable information (PII)

---

## 4.2 Use Structured Logging

Severity: MEDIUM

Use parameterized logging instead of string concatenation.

Incorrect:

```
logger.LogInformation("User " + userId + " created.");
```

Correct:

```
logger.LogInformation("User {UserId} created.", userId);
```

---

## 4.3 Log Exceptions Properly

Severity: MEDIUM

Always pass the exception object to the logger.

Correct:

```
logger.LogError(ex, "Order processing failed.");
```

---

# 5. Controller Best Practices (APIs)

## 5.1 Controllers Must Be Thin

Severity: HIGH

Controllers should:

* Validate input
* Call application layer
* Return response

Controllers must NOT:

* Contain business logic
* Access databases directly
* Contain complex conditional logic

---

# 6. Dependency Injection

Severity: HIGH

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

