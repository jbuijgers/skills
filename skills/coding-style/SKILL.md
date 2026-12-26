---
name: coding-style
description: Write code as classes that take and return functional types such as Result, Task and Maybe. Use when writing or reviewing classes, method signatures, error handling, optional values or async code, or when choosing between throwing, returning null and returning a Result.
---

# Coding style

Classes give the code its structure. Functional types carry the outcomes between them. A method signature tells the whole story: what it needs, what it returns, how it can fail, and whether it takes time.

```ts
class PlaceOrder {
  constructor(private readonly orders: OrderRepository) {}

  execute(id: OrderId): Task<Order, OrderNotFound | OrderAlreadyPlaced | OrderStoreUnavailable>;
}
```

For TypeScript, read [references/typescript.md](references/typescript.md) before writing code: it has the library, a complete example and the traps.

## Related skills

- **`architecture`** -- which folder or layer a class belongs in.
- **`domain-driven-design`** -- which classes the domain needs and what they are called. Where its examples throw on invalid input, return a `Result` instead.

## Which type to use

| Situation | Type |
|-----------|------|
| Always succeeds, right away | The plain value |
| May be absent, and that is normal | `Maybe<T>` |
| Can fail in a way the caller should handle | `Result<T, E>` |
| Takes time (I/O, timers), and may fail | `Task<T, E>` |
| Lookup that takes time and may find nothing | `Task<Maybe<T>, E>` |
| Succeeds with nothing to return | `Unit` as the `T` |

Use the weakest type that is true. A method that cannot fail does not return a `Result`. If the caller needs to know why a value is missing, that is a `Result`, not a `Maybe`.

In TypeScript, use True Myth (`true-myth`). In other languages, use what is built in (such as Rust's `Result` and `Option`), or one established library. Don't write your own and don't mix two libraries. These types count as part of the language, so every layer may use them, including `domain/`.

## Classes

- **Behavior lives in classes**, next to the data it works on. Entities, value objects, use cases, repositories and presenters are all classes. Lambdas are for the small steps inside a chain, and a named step is a private method.
- **Dependencies come in through the constructor**, typed as interfaces. That includes the clock, randomness and id generation.
- **Constructors only assign.** When input can be invalid, make the constructor private and add a static factory that returns a `Result`, so an invalid instance can't exist.
- **Fields are read-only.** A method that changes state returns a new instance, wrapped in a `Result` if the change can be refused.
- **Prefer composition.** Inherit only to implement an interface.

## Functional types in signatures

**Returning them** is the default for anything that can be absent, fail or take time. Never return null, and never declare a failure only in a comment.

**Accepting them** is right when the method has something to do with the wrapper itself:

- `Maybe<T>` for an input that is really optional: `draft(lines, note: Maybe<string>)`.
- `Result<T, E>` when the method handles both outcomes: `present(outcome: Result<Order, PlaceOrderError>)`.
- `Task<T, E>` when the method controls how work runs, such as a timeout or running several together. For retries, accept a function that returns a `Task`, because each attempt needs a new one.

If the method would only unwrap the argument to reach the value, take the plain value and let the caller use `map` or `andThen`.

**Storing them** in a field is fine for `Maybe`. Don't store a `Result` or `Task`: handle the outcome first, then store the value.

## Errors

- **Expected failures are values.** Broken business rules, invalid input, missing records and unavailable services go in the `E` of a `Result` or `Task`.
- **Bugs throw.** For a state that should be impossible, throw, and let one handler at the edge of the application log it. Don't turn bugs into error values and don't catch them on the way.
- **Each failure is its own small class**, named after what went wrong, with the data needed to act on it and a `kind` to switch on. Don't use strings, or a generic `Error`, as `E`.
- **List the errors in the signature** as a union, so the compiler points out unhandled cases.
- **Translate at boundaries.** An adapter turns a database exception into an error its port declares. Outer layers never see the driver's exception, but the original stays attached as the cause.

## Composing

- Chain with `map` (the step can't fail), `andThen` (the step can fail) and `mapErr` or its `Task` equivalent (translate the error).
- **Unwrap once, at the edge**: the HTTP handler, CLI command or UI component calls `match` and handles both sides. Code in between passes the wrapper on.
- Don't unwrap with a default only to get rid of an error. Use a default when it is the right answer for the business.
- Never ignore a returned `Result` or `Task`. Handle it or return it.
- Early returns with `isOk` or `isErr` are fine inside a method when they read better than a chain. The signature is what matters.
- When a chain nests more than two levels deep, move the inner part to a private method.

## At the edges

Functional types stay inside the program. Convert when data crosses the boundary:

- **Coming in:** wrap nullable values, throwing calls and promises where they enter, in the adapter. Code further in never checks for null or catches library exceptions.
- **Going out:** map to plain data before writing JSON, a database row or a message. A serialized `Maybe` or `Result` leaks the library's internals into your contract.
- **Frameworks** that expect a thrown error or a promise get one from a thin adapter in `apps/`.

## Checking a change

1. Does each signature show absence, failure and async work, with specific errors?
2. Does anything return null, or throw for a failure the caller should expect?
3. Is anything unwrapped before the edge, or a returned outcome ignored?
4. Does a parameter take a wrapper that the method only unwraps?
5. Can an invalid instance be constructed?

In a codebase that already has another consistent convention, follow it, and apply this style to new modules only when the owner agrees.
