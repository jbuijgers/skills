---
name: architecture
description: Decide which folder or layer code belongs in and what may depend on what, using Clean Architecture and DDD layering. Use when starting a codebase, laying out a new package or module, defining boundaries, or deciding where code should live.
---

# Architecture

Guidance for designing and implementing software architecture in any codebase. Use this skill whenever a task involves defining module boundaries, laying out a new package, or deciding where code should live.

## Related skills

- **`domain-driven-design`** -- use when modeling the business domain itself: naming entities/value objects, defining aggregates and invariants, drawing bounded-context boundaries, or deciding how contexts talk to each other (context maps, anti-corruption layers). Reach for this before writing any domain-layer code.
- **`clean-architecture`** -- use when moving business rules out of a controller, view, framework or database, sharing one rule between several entry points, or designing the use cases and adapters inside the layers.
- **`coding-style`** -- use when writing the classes themselves: method signatures, error handling, optional values and async code. The `Result`, `Task` and `Maybe` types it uses count as part of the language, so every layer may use them, including `domain/`.

In short: use `domain-driven-design` to decide *what the model should be*, and this `architecture` skill for the concrete, prescriptive answer to *which folder/layer a piece of code belongs in and what may depend on what*. Where they differ, the folder layout and dependency rule below win: `clean-architecture`, for example, lets shared operations use libraries directly, but here `application/` still goes through a port.

## Template

Three variants of the template exist, depending on the size and complexity of the package being built. Start with the simplest one that fits.

The paths below assume a monorepo with three top-level folders:

- `contexts/` -- one folder per bounded context, holding its domain, application and infrastructure code.
- `libs/` -- technical libraries that know nothing about the business, such as logging, an HTTP client, database helpers or a design system. Code that uses a term from the domain belongs in a context, not here.
- `apps/` -- the deployable applications that deliver the contexts to users.

Keep the layers and the dependency rule, but adapt the rest to the codebase: in a single-package repo use `src/contexts/<bounded-context>/`, `src/libs/` and `src/app/`, follow the language's own file and folder naming (the `.ts` files are only an example), and when the codebase already has a consistent convention for the same layers, follow that.

### Simple variant

Keep only the three concerns that matter, flattened into one folder, and split further only once a folder outgrows a single file:

```
contexts/<bounded-context>/
├── domain.ts          # Entities, value objects, invariants -- pure, no I/O
├── use-cases.ts       # Application logic calling the domain
└── repository.ts      # The one adapter (DB, API, etc.) this package needs
```

The dependency rule still applies (`domain.ts` has zero imports from the other two files) -- only the file count changes. Graduate to the intermediate template once a single file starts mixing multiple aggregates, multiple adapters, or ports need more than one implementation.

### Intermediate variant

One aggregate or a small cluster of closely related ones, still a single adapter per port, but enough logic that each concern deserves its own folder instead of a flat file. Split by concern, not yet by sub-concept:

```
contexts/<bounded-context>/
├── domain/            # Entities, value objects, invariants -- pure, no I/O
├── application/       # Use cases and DTOs calling the domain
└── infrastructure/    # Adapters implementing whatever the application needs (DB, API, etc.)
```

The same dependency rule applies (`domain/` -> nothing, `application/` -> `domain/` only, `infrastructure/` -> implements `application`'s needs). Graduate to the full template once `application/` needs separate `use-cases`/`dtos`/`ports` boundaries, or `infrastructure/` grows more than one kind of adapter.

### Full variant

This is the complete Clean Architecture + DDD layering, from innermost (no dependencies) to outermost (depends on everything inside it):

```
contexts/<bounded-context>/
├── domain/                  # Pure domain layer -- no framework, no I/O
│   ├── <aggregate-name>/    # One folder per aggregate, named after the domain concept
│   │   ├── <aggregate-name>.ts        # The aggregate root/entity + its invariants
│   │   ├── <value-object-name>.ts     # Value objects that only make sense within this aggregate
│   │   ├── <aggregate-name>-events.ts # Domain events this aggregate raises
│   │   └── errors.ts                  # Errors specific to this aggregate's invariants
│   └── shared/              # Value objects/events genuinely shared across multiple aggregates
├── application/              # Use cases orchestrating the domain layer
│   ├── use-cases/            # One class/function per use case, calling the domain
│   ├── dtos/                 # Data transfer objects crossing the application boundary
│   └── ports/                # Interfaces the domain/application needs (repositories, gateways)
└── infrastructure/            # Adapters implementing the ports
    ├── persistence/           # DB/repository implementations
    └── gateways/              # External services: payment, email, third-party APIs, etc.

libs/<technical-library>/          # Domain-agnostic code: logging, HTTP client, DB helpers, etc.

apps/<app-name>/
└── src/
    ├── api/ or ui/            # Delivery mechanism (HTTP routes, CLI, React components)
    └── composition/           # Wires infrastructure adapters into application ports (DI root)
```

For example, in an online store's `ordering` context, `domain/` would read `domain/order/`, `domain/cart/`, `domain/discount/` -- one folder per domain concept -- rather than a generic `entities/`, `value-objects/` split. Reach for `domain-driven-design` to name these folders; they should match the ubiquitous language, not implementation categories.

**Dependency rule:** dependencies only point inward. `domain/` depends on nothing else in the project. `application/` depends only on `domain/`. `infrastructure/` implements `application`'s ports. `apps/` composes infrastructure and application together at the edge -- it is the only layer allowed to know about both. `infrastructure/` and `apps/` may use `libs/`; `domain/` and `application/` may not. `libs/` never depends on `contexts/` or `apps/`.

**When applying this template:**
1. Start in `domain/` -- use `domain-driven-design` to name the aggregate, its invariants, and the ubiquitous language before writing a single class.
2. Define `application/ports` as interfaces from the domain's point of view (e.g. `OrderRepository`), not the database's. `domain-driven-design` shows repository interfaces inside the domain layer; with this template, put them in `application/ports` unless the domain itself calls them.
3. Implement `infrastructure/` adapters last, once the port shape is stable.
4. Keep `apps/` thin: composition and delivery only, no business logic.
