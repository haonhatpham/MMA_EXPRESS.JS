# Code Organization

This document explains how the codebase under `src/` is structured and the conventions used
throughout — useful before adding a new endpoint or module.

## 1. High-level shape

The project is a **modular monolith**: one deployable Express app, internally split into
independent **modules** (bounded contexts, e.g. `users`, `notiifcations`). Each module is
organized as **vertical slices** (a.k.a. feature folders) rather than horizontal layers — all the
code needed for one use case (`createUsers`, `signIn`, `deactivateUser`, ...) lives together in a
single folder instead of being spread across `controllers/`, `services/`, `repositories/` etc.

```
src/
├── app.ts              # Express app wiring: middlewares, routing-controllers, swagger, error handler
├── server.ts            # Process entrypoint: env validation, DB init, cluster mode, RabbitMQ consumers
├── config/               # Environment variable loading (dotenv)
├── middlewares/          # Express-level middlewares (auth, hmac, validation, error, rate-limit, trace, logging)
├── modules/               # One folder per bounded context ("module federation")
│   ├── index.ts            # Aggregates every module's controllers/consumers for app.ts & server.ts
│   ├── users/
│   └── notiifcations/
├── shared/                # Cross-module "shared kernel" (see §5)
└── zone/                  # Scratch/experimental area (ad-hoc tools & test scaffolding, not part of the app)
```

## 2. Anatomy of a module

Each module under `src/modules/<module>/` follows the same skeleton:

```
modules/users/
├── index.ts               # Registers the module's controllers -> exported as `userModule`
├── apps/
│   └── features/
│       └── v1/                    # API version
│           ├── createUsers/       # One folder per feature/use case (vertical slice)
│           ├── signIn/
│           ├── deactivateUser/
│           └── ...
├── shared/                # Code shared *within this module only* (cache, cross-feature services, types)
└── tests/
    └── integration/v1/<feature>/index.test.ts
```

`modules/index.ts` is the composition root that federates all modules together:

```ts
export const modulesFederation = [...userModule];               // routing-controllers controllers
export const modulesFederationPubSubConsumers = [];               // RabbitMQ pub/sub consumers
export const modulesFederationRequestReplyConsumers = [];         // RabbitMQ request/reply consumers
```

`server.ts` feeds these into `App` (`app.ts`), which registers the controllers with
`routing-controllers`, generates the Swagger spec from the same decorators, and boots the
RabbitMQ consumers.

## 3. Anatomy of a feature (vertical slice)

Every feature folder (e.g. `apps/features/v1/createUsers/`) follows the same internal shape:

```
createUsers/
├── index.ts                       # Barrel: re-exports contracts + endpoint
├── contracts/
│   └── index.ts                   # Request/Response DTOs (class-validator + class-transformer)
├── endpoint/
│   ├── index.ts                   # Controller + Command + CommandHandler (CQRS, see §4)
│   └── services/                  # Small, single-purpose steps used only by this feature
│       ├── decryptRequest/
│       ├── validationRequest/
│       ├── hashPassword/
│       ├── keys/
│       ├── mapEntity/
│       ├── db/
│       ├── mapResponse/
│       └── encryptResponse/
└── events/
    ├── domain/<eventName>/        # Raised after this feature's core action succeeds
    └── integration/                # Reacts to another module's domain event
```

Not every feature has every folder — e.g. `getUsers` has no `events/`, `isVerificationEmailUpdate`
has only an `events/integration/` (it exists purely to react to an event, with no HTTP endpoint).

Each `services/<name>/index.ts` is a tiny class implementing `IServiceHandlerAsync<TParams, TResult>`
(`src/shared/utils/helpers/services/index.ts`) with a single `handleAsync()` method returning a
[`neverthrow`](https://github.com/supermacro/neverthrow) `Result<T, ResultError>` — never throwing
for expected/business errors. This keeps each step independently testable and composable.

## 4. Request pipeline (CQRS via `mediatr-ts`)

Controllers don't contain business logic — they just decrypt/validate the transport and dispatch a
Command through an in-process mediator (`src/shared/medaitR/index.ts`, backed by `mediatr-ts`):

```
HTTP request
  → routing-controllers Controller (@JsonController)
  → mediatR.send(new XCommand(request))
  → @requestHandler(XCommand) CommandHandler.handle()
       1. decrypt request        (AES, see §6)
       2. validate DTO           (class-validator, via DtoValidation base class)
       3. business/service steps (hash password, generate keys, map entity, ...)
       4. DB write inside a TypeORM QueryRunner transaction
       5. map + encrypt response
       6. update Redis cache
       7. commit transaction, publish domain event / enqueue background job
  → DataResponseFactory.Response(...) / .error(...)
  → res.status(...).json(response)
```

Every step's failure is checked explicitly (`result.isErr()`) and short-circuits the handler with a
rollback + `DataResponseFactory.error(...)`, so the handler reads as a linear, fully-logged pipeline
(`logConstruct` + Winston logger at each step).

Example: [`createUsers/endpoint/index.ts`](src/modules/users/apps/features/v1/createUsers/endpoint/index.ts)
defines `CreateUserController` (HTTP), `CreateUserCommand` (the request wrapper) and
`CreateUserCommandHandler` (the orchestration) side by side.

## 5. Events: domain vs. integration

Two kinds of `mediatr-ts` **notifications** (`NotificationData` / `@notificationHandler`) drive
async, decoupled behavior after a command completes:

- **Domain event** (`events/domain/<name>/`) — published by the feature that owns the change
  (e.g. `UserCreatedDomainEventService` after a user is created). Lives inside the same module.
- **Integration event** (`events/integration/`) — consumed by a *different* module reacting to
  another module's domain event (e.g. `notiifcations`'s `UserVerificationTokenEmailIntegrationEventService`
  reacts to `users`' `UserCreatedDomainEventService`, sends the email, then publishes another
  integration event back into `users` — `IsVerificationEmailSendIntegrationEventService` — to flip
  the "email sent" flag).

Both are handled **in-process** by the same `mediatR` instance — handlers self-register via the
`@notificationHandler` decorator as soon as their file is imported (which happens transitively
through each feature's barrel `index.ts`). This is what keeps the app a *monolith*: modules call
each other through events, never by importing each other's DB/services layer directly.

For work that shouldn't block the HTTP response (e.g. sending an email), the domain event is
published onto a **BullMQ** queue (`setQueues` / `publishQueuesAsync` / `runWorkers`,
`src/shared/utils/helpers/bullMq/`) and a worker picks it up asynchronously, then republishes it
into `mediatR` from the worker callback.

`src/shared/utils/helpers/rabbitmq/{pubsub,requestReply}` and
`src/shared/utils/helpers/saga/` provide the same pub/sub, request/reply, and saga-with-compensation
patterns over RabbitMQ, ready to use if/when a module needs to talk to an **external** service
instead of an in-process one — the module federation in `modules/index.ts` already has dedicated
slots (`modulesFederationPubSubConsumers`, `modulesFederationRequestReplyConsumers`) for this.

## 6. Shared kernel (`src/shared/`)

Code used by more than one module:

| Folder | Purpose |
|---|---|
| `medaitR/` | Singleton `Mediator` instance used for all commands/events |
| `models/request`, `models/response` | `AesRequestDto`/`AesResponseDto` (encrypted transport envelope), `DataResponse`/`DataResponseFactory` (uniform API envelope) |
| `models/enums`, `models/constant`, `models/types` | Shared enums (`StatusEnum`, `RoleEnum`), pagination/order/JSON value types |
| `services/users/` | Cross-feature user services (password hashing, JWT issuing/verification) |
| `utils/exceptions/` | `HttpException`, `ResultError`/`ResultExceptionFactory` — the `neverthrow`-based error type every service returns |
| `utils/helpers/services/` | `IServiceHandlerAsync`/`IServiceHandler` interfaces every small service implements |
| `utils/helpers/{aes,hmac}` | Request/response encryption and HMAC signing helpers |
| `utils/helpers/{redis,bullMq,rabbitmq,saga}` | Caching, background jobs, messaging, and saga/compensation infrastructure |
| `utils/helpers/loggers` | Winston logger + `logConstruct` for consistent structured log lines |
| `utils/decorators/sealed` | `@sealed` — freezes command/handler/event classes against further extension |
| `utils/validations/dto` | `DtoValidation` base class (class-validator + class-transformer) used by every `.../services/validations/index.ts` |
| `utils/validations/decorators` | Custom validators (e.g. `@IsSafeString`) |
| `utils/validations/env` | Startup environment variable validation (`envalid`) |
| `utils/miscellaneous/` | Node clustering, delay, pagination helpers, lazy init, background job runner |

Database entities/services themselves live in an external package,
[`@kishornaik/mma_db`](https://github.com/KishorNaik/Modular_Monolithic_Architecture_Db_Library)
(TypeORM-based), imported into feature `db` services and registered with `typedi`'s `Container` in
each module's `index.ts`.

## 7. Cross-cutting middlewares (`src/middlewares/`)

Applied in `app.ts` / per-route via `@UseBefore(...)`:

- `validation.middleware.ts` — validates the raw `AesRequestDto` envelope shape before decryption
- `auth.middleware.ts` — JWT verification + role-based access
- `hmac.middlware.ts` — HMAC signature verification for request integrity
- `rateLimit.middleware.ts`, `trace.middleware.ts`, `httpLogger.middleware.ts` — rate limiting, request tracing, HTTP access logs
- `error.middleware.ts` — global error handler (last middleware registered)

## 8. Security conventions

- All request bodies and response payloads for sensitive endpoints are wrapped in
  `AesRequestDto`/`AesResponseDto` and encrypted/decrypted via the AES helper
  (`ENCRYPTION_KEY` env var) inside the command handler pipeline (§4).
- HMAC signing is available as an additional integrity layer (`hmac.middlware.ts`).
- Auth is JWT (access + refresh token, see `signIn`/`refreshToken` features) with role-based checks.

## 9. Testing

Integration tests live next to the module they test, mirroring the feature structure:

```
modules/users/tests/integration/v1/<feature>/index.test.ts
```

Run via `npm test` (Node's built-in test runner + `ts-node`, see `package.json`).

## 10. Adding a new feature — checklist

1. Create `modules/<module>/apps/features/v1/<featureName>/`.
2. Add `contracts/index.ts` with request/response DTOs.
3. Add `endpoint/index.ts` with `Controller` + `Command` + `CommandHandler`, decomposing the
   handler's steps into small `services/<step>/index.ts` classes implementing
   `IServiceHandlerAsync`.
4. If other modules need to react, add `events/domain/<eventName>/index.ts` (publish via `mediatR`)
   and, in the consuming module, `events/integration/index.ts`.
5. Export everything through the feature's `index.ts` barrel.
6. Register the controller in the module's `index.ts` (e.g. `userModule`).
7. Add an integration test under `modules/<module>/tests/integration/v1/<featureName>/`.
