# PupaLib.Core — Option types

> Lightweight, allocation-friendly result types for representing success or failure without throwing exceptions.
> Both structs are `readonly record struct`s — stack-allocated, zero-overhead wrappers.

**Namespace:** `PupaLib.Core`

---

## Quick start

```csharp
using PupaLib.Core;

Option TrySave(Document doc)
{
    if (!doc.IsValid) return Option.Fail();
    db.Save(doc);
    return Option.Ok();
}

Option<User> FindUser(int id)
{
    var user = db.Find(id);
    return user is null
        ? Option<User>.Fail()
        : Option<User>.Ok(user);
}

if (FindUser(42).Out(out var user))
    Console.WriteLine(user.Name);
```

---

## Option (non-generic)

A value-only result type. Carries no payload — just success or failure.

```csharp
public readonly record struct Option(bool Success)
```

### Properties

| Name | Type | Description |
|------|------|-------------|
| `Success` | `bool` | `true` when the operation succeeded. |

### Static methods

| Signature | Description |
|-----------|-------------|
| `Option.Ok()` | Returns a successful option. |
| `Option.Fail()` | Returns a **cached** failure singleton — no allocation. Safe on hot paths. |
| `Option.OkTask()` | Returns a completed `Task<Option>` wrapping success. Use when an async return type is required but no actual async work is done. |
| `Option.OkVTask()` | Same as `OkTask()` but returns a `ValueTask<Option>`. Prefer this on hot-path async methods to avoid the `Task` heap allocation. |

### Operators

| Operator | Description |
|----------|-------------|
| `implicit operator bool` | Allows use in boolean context: `if (TrySave(doc)) { ... }`. Equivalent to reading `.Success`. |

---

## Option\<T\> (generic)

A result type that carries a value of type `T` on success.

```csharp
public readonly record struct Option<T>(bool Success, T Content)
```

### Properties

| Name | Type | Description |
|------|------|-------------|
| `Success` | `bool` | Indicates whether the operation succeeded. Always check before reading `Content`. |
| `Content` | `T` | The success payload. When `Success` is `false`, holds `default!` — accessing it is safe but semantically meaningless. |

### Static methods

| Signature | Description |
|-----------|-------------|
| `Option<T>.Ok(T content)` | Wraps a value in a successful option. |
| `Option<T>.Fail()` | Returns a **cached** per-type failure singleton (`default!` content). No heap allocation. |

### Instance methods

| Signature | Description |
|-----------|-------------|
| `Tuple()` | Returns `(bool success, T content)`. Useful for one-liner destructuring: `var (ok, user) = FindUser(id).Tuple();` |
| `Out(out T content)` | Writes `Content` to an `out` parameter and returns `Success`. Mirrors the BCL `TryGet` pattern: `if (result.Out(out var value)) { ... }` |

### Operators

| Operator | Description |
|----------|-------------|
| `implicit operator bool` | Same implicit boolean conversion as the non-generic variant. |

---

## Usage patterns

### Guard clause

```csharp
Option result = TrySave(doc);
if (!result) return;
// success path
```

### Out-parameter extraction

```csharp
if (!FindUser(id).Out(out var user))
    return Option.Fail();
// user is now in scope and guaranteed non-default
```

### Tuple deconstruction

```csharp
var (ok, user) = FindUser(id).Tuple();
Console.WriteLine(ok ? user.Name : "not found");
```

### Chaining

```csharp
if (!GetOrder(id).Out(out var order))   return Option<Invoice>.Fail();
if (!BuildInvoice(order).Out(out var invoice)) return Option<Invoice>.Fail();
return Option<Invoice>.Ok(invoice);
```

---

## Async support

`Option` provides two factory helpers for async scenarios where the result is synchronously known to succeed.

| Method | Returns | When to use |
|--------|---------|-------------|
| `Option.OkTask()` | `Task<Option>` | Implementing an interface that returns `Task<Option>` with a synchronous fast path |
| `Option.OkVTask()` | `ValueTask<Option>` | Same, but avoids the `Task` heap allocation — prefer for hot paths |

> **Note:** There is no `FailTask()` / `FailVTask()`. For async failure use `Task.FromResult(Option.Fail())` or `ValueTask.FromResult(Option.Fail())` directly.

```csharp
public async ValueTask<Option> InitAsync()
{
    if (_initialized) return Option.Ok();
    await SetupAsync();
    return Option.Ok();
}
```

---

## Option vs. exceptions

| Scenario | Recommended |
|----------|-------------|
| Lookup that might find nothing | `Option<T>` |
| Validation that might reject input | `Option` or `Option<T>` |
| Service call on a hot path | `Option` + `OkVTask()` |
| I/O or network failure | `Option` |
| Programming error / invariant violated | Exception (throw) |
| Unrecoverable runtime fault | Exception (throw) |

```csharp
// Exception style — caller must remember to catch
User user = userService.GetOrThrow(id);

// Option style — failure is part of the signature
if (!userService.Find(id).Out(out var user))
    return Option.Fail();
```

> If you need to propagate an error reason alongside failure, consider a richer `Result<T, TError>` type. `Option` is intentionally minimal.
