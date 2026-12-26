# TypeScript

Use [True Myth](https://true-myth.js.org) (`npm install true-myth`). It has `Result`, `Task`, `Maybe` and `Unit` as types with methods, which fits code built from classes. It needs `strict: true`, `moduleResolution: "Node16"` or later (or `"bundler"`), and ES modules. The code here was checked with True Myth 9.4 on TypeScript 6.0 and 7.1.

Always use True Myth for these types in TypeScript. Don't add another functional library next to it or write your own versions. If the codebase already uses a different one, ask the owner whether to migrate before mixing the two.

## Example

An order that can be placed once. The domain classes return `Result` and accept `Maybe`:

```ts
// domain/order.ts
import { Maybe, Result } from 'true-myth';

export class EmptyOrder {
  readonly kind = 'EmptyOrder';
}

export class OrderAlreadyPlaced {
  readonly kind = 'OrderAlreadyPlaced';
  constructor(readonly placedAt: Date) {}
}

export class InvalidQuantity {
  readonly kind = 'InvalidQuantity';
  constructor(readonly quantity: number) {}
}

export class OrderLine {
  private constructor(
    readonly sku: string,
    readonly quantity: number,
  ) {}

  static create(sku: string, quantity: number): Result<OrderLine, InvalidQuantity> {
    return Number.isInteger(quantity) && quantity > 0
      ? Result.ok(new OrderLine(sku, quantity))
      : Result.err(new InvalidQuantity(quantity));
  }
}

export class Order {
  private constructor(
    readonly id: string,
    readonly lines: readonly OrderLine[],
    readonly note: Maybe<string>,
    readonly placedAt: Maybe<Date>,
  ) {}

  static draft(id: string, lines: readonly OrderLine[], note: Maybe<string>): Order {
    return new Order(id, lines, note, Maybe.nothing());
  }

  place(now: Date): Result<Order, EmptyOrder | OrderAlreadyPlaced> {
    if (this.placedAt.isJust) {
      return Result.err(new OrderAlreadyPlaced(this.placedAt.value));
    }
    if (this.lines.length === 0) {
      return Result.err(new EmptyOrder());
    }
    return Result.ok(new Order(this.id, this.lines, this.note, Maybe.just(now)));
  }
}
```

The port declares what can go wrong, in its own terms:

```ts
// application/ports/order-repository.ts
import type { Maybe, Task, Unit } from 'true-myth';
import type { Order } from './order.js';

export class OrderStoreUnavailable {
  readonly kind = 'OrderStoreUnavailable';
  constructor(readonly cause: unknown) {}
}

export interface OrderRepository {
  find(id: string): Task<Maybe<Order>, OrderStoreUnavailable>;
  save(order: Order): Task<Unit, OrderStoreUnavailable>;
}
```

The use case chains the steps. The error type is the union of what each step can return:

```ts
// application/use-cases/place-order.ts
import type { Task } from 'true-myth';
import { toOkOrErr } from 'true-myth/toolbelt';
import type { EmptyOrder, Order, OrderAlreadyPlaced } from './order.js';
import type { OrderRepository, OrderStoreUnavailable } from './order-repository.js';

export class OrderNotFound {
  readonly kind = 'OrderNotFound';
  constructor(readonly id: string) {}
}

export type PlaceOrderError =
  | OrderNotFound
  | EmptyOrder
  | OrderAlreadyPlaced
  | OrderStoreUnavailable;

export class PlaceOrder {
  constructor(
    private readonly orders: OrderRepository,
    private readonly now: () => Date,
  ) {}

  execute(id: string): Task<Order, PlaceOrderError> {
    return this.orders
      .find(id)
      .andThen((found) => toOkOrErr(new OrderNotFound(id), found))
      .andThen((order) => order.place(this.now()))
      .andThen((placed) => this.orders.save(placed).map(() => placed));
  }
}
```

The adapter is the only place that sees promises, nulls and driver exceptions:

```ts
// infrastructure/persistence/sql-order-repository.ts
import { Maybe, Task, Unit } from 'true-myth';
import { tryOrElse } from 'true-myth/task';
import type { Order } from './order.js';
import { type OrderRepository, OrderStoreUnavailable } from './order-repository.js';

export interface OrderTable {
  selectById(id: string): Promise<Order | null>;
  upsert(order: Order): Promise<void>;
}

export class SqlOrderRepository implements OrderRepository {
  constructor(private readonly table: OrderTable) {}

  find(id: string): Task<Maybe<Order>, OrderStoreUnavailable> {
    return this.attempt(() => this.table.selectById(id)).map((row) => Maybe.of(row));
  }

  save(order: Order): Task<Unit, OrderStoreUnavailable> {
    return this.attempt(() => this.table.upsert(order)).map(() => Unit);
  }

  private attempt<T>(query: () => Promise<T>): Task<T, OrderStoreUnavailable> {
    return tryOrElse((cause) => new OrderStoreUnavailable(cause), query);
  }
}
```

The presenter accepts the whole `Result`, because handling both outcomes is its job:

```ts
// apps/shop/src/api/place-order-presenter.ts
import type { Result } from 'true-myth';
import type { Order } from './order.js';
import type { PlaceOrderError } from './place-order.js';

export interface HttpResponse {
  readonly status: number;
  readonly body: unknown;
}

export class PlaceOrderPresenter {
  present(outcome: Result<Order, PlaceOrderError>): HttpResponse {
    return outcome.match({
      Ok: (order) => ({
        status: 200,
        body: { id: order.id, note: order.note.unwrapOr(null) },
      }),
      Err: (error) => this.presentError(error),
    });
  }

  private presentError(error: PlaceOrderError): HttpResponse {
    switch (error.kind) {
      case 'OrderNotFound':
        return { status: 404, body: { error: error.kind } };
      case 'EmptyOrder':
      case 'OrderAlreadyPlaced':
        return { status: 409, body: { error: error.kind } };
      case 'OrderStoreUnavailable':
        return { status: 503, body: { error: error.kind } };
    }
  }
}
```

The route handler awaits the task, which gives a `Result`, and passes it on:

```ts
const response = presenter.present(await placeOrder.execute(id));
```

For brevity the example puts related classes in one file and shortens import paths. In a real codebase, follow the `architecture` skill.

## Traps

- **A `Task` starts right away**, like a promise. It isn't a description of work to run later. To delay or repeat work, pass a function that returns a `Task`. `withRetries` from `true-myth/task` takes one.
- **Never throw inside a `Task` callback.** If a function passed to `map` or `andThen` throws, the task never settles, and Node reports an unhandled rejection, which ends the process by default. Return a `Result` or `Task` from `andThen`, and wrap calls that may throw with `tryOrElse`.
- **Awaiting a `Task` never throws for a rejection.** It gives a `Result`, so `try`/`catch` around it doesn't catch the failure. Check the `Result`.
- **Return `Task<T, E>`, not `Promise<Result<T, E>>`.** An `async` method always returns a promise, so use `async` only at the edge.
- **Pass arrow functions, not bare methods.** `andThen(this.save)` loses `this`. Write `andThen((order) => this.save(order))`.
- **`Maybe` can't hold null or undefined.** Use `Maybe.of(value)` for a value that may be null and `Maybe.just(value)` for one that can't be.
- **`JSON.stringify` on a `Maybe` or `Result`** writes the library's own shape, such as `{"variant":"Just","value":1}`. Convert with `match` or `unwrapOr` first.
- **Give each error class a different `kind`.** TypeScript compares classes by shape, so without it two error classes with the same fields are interchangeable. Switch on `kind` in a function with an explicit return type and no `default`, and the compiler reports a missing case.

## Converting

| From | To | Use |
|------|----|-----|
| `T \| null \| undefined` | `Maybe<T>` | `Maybe.of(value)` |
| Function returning a promise that may reject | `Task<T, E>` | `tryOrElse(toError, fn)` from `true-myth/task` |
| Function that may throw | `Result<T, E>` | `tryOrElse(toError, fn)` from `true-myth/result` |
| `Maybe<T>` | `Result<T, E>` | `toOkOrErr(error, maybe)` from `true-myth/toolbelt` |
| `Result<T, E>` | `Task<T, E>` | `fromResult(result)` from `true-myth/task`, or return it from `andThen` |
| Several tasks | One task | `all([...])` from `true-myth/task`; it rejects on the first failure |

## Lint

True Myth has an ESLint plugin that reports ignored `Result` and `Task` values. In a project with typed linting set up, add its recommended config:

```js
import trueMyth from 'true-myth/eslint-plugin';

export default [
  // ...the project's own config
  trueMyth.configs.recommended,
];
```
