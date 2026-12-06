---
name: spira
description: Build and debug Orbit APIs using Spira, including modules, controllers, constructor injection, Koa middleware, Zod request validation and AppError. Also use when changing the Spira framework itself. Not for unrelated TypeScript backends.
---

# Spira

Spira composes HTTP APIs over Koa. Factories compose the app; decorators describe metadata; Koa executes requests. Keep business rules out of the HTTP adapter.

## Establish the installed contract

Read the project's AGENTS.md, package.json, TypeScript configuration and relevant existing modules. Determine whether the task changes an application consuming Spira or the framework itself.

The package is `@froggydev/spira`. Check the installed version and public declarations before using an API. Import from the package entrypoint, not `dist/` internals. The local framework README and tests describe implemented behavior; the [design manual](https://linear.app/orbit-retail/document/manual-de-spira-orbit-backend-framework-7a7762710bcf) describes intent and can lag implementation. Do not treat its pending-work list as current status. If the manual is inaccessible, state that limitation when design decisions depend on it.

This skill was checked against framework tag `v1.3.0` (commit `c5053540441fd3b796c5647179eab58d275a1ed8`). Features added after 1.0.0 are marked with the version that introduced them. Check the consumer's installed version before using one, and do not silently upgrade it.

## Compose an application

- Use `spira.module.create({ name, controllers, middlewares? })`, then `spira.create({ modules, middlewares?, onError?, validation?, bodyParser? })`.
- Register controllers explicitly in the module. Services are inferred from constructor metadata; no duplicate provider registration.
- `name` identifies a module; it does not prefix URLs. URLs combine `@Controller` and the HTTP method decorator's path.
- `app.listen(port, host?, cb?)` returns a Node HTTP server (the `host` argument exists since 1.1.0). Close it in integration tests.
- Since 1.1.0, `app.handler()` returns the Node request listener `(req, res)` of the same app, without opening a port. Use it for runtimes that pass `IncomingMessage`/`ServerResponse`, such as Vercel Functions or `http.createServer`. Load code compiled by `tsc`, because a transpiler that drops `design:paramtypes` breaks injection. There is no Express-style `app.use` and no per-platform adapter.
- Since 1.1.0, `bodyParser: { jsonLimit }` sets the JSON body limit as a positive integer of bytes (default 1 MB; larger bodies get 413). Any other value stops `spira.create`.
- Follow the application's existing folder structure. A new business module can separate controllers, application services, domain and infrastructure; do not impose that structure on unrelated code.

## Dependency injection

Use legacy TypeScript decorators with `experimentalDecorators` and `emitDecoratorMetadata`. The public entrypoint loads `reflect-metadata` and must evaluate before decorated classes. Verify that the actual compiler emits constructor metadata; TypeScript options alone do not make every transpiler emit it.

Controllers use `@Controller()`. Concrete services and repositories use `@Injectable()`. Constructor dependencies must be runtime class values, not type-only imports, interfaces, primitives or generic tokens.

Each class has one shared instance per app. Never store request-specific user, auth, body or context state on controller/service fields. Pass request values through method arguments. Circular dependencies and missing metadata are bootstrap errors, not dependencies to skip.

There is no public provider/scope/token configuration in this version. Do not invent `@Inject`, `@Module`, `@Use`, `@Ctx`, `@Aeon`, queues or cron APIs.

## HTTP arguments and responses

Use `@Get`, `@Post`, `@Put`, `@Patch` and `@Delete` on controller methods.

- `@Body(schema?)` extracts the whole body.
- `@Query(name, schema?)` extracts one query value.
- `@Param(name, schema?)` extracts one route parameter.
- `@Auth(schema?)` (since 1.3.0) extracts `ctx.auth`, the value an authentication middleware left there. With a schema, the method receives the parsed and transformed output. When `ctx.auth` is missing or fails the schema, the response is 401 `UNAUTHORIZED` with the generic message `Not signed in` and no `details`, even with `exposeMessages`, and the method does not run.
- Without a schema, values are not converted. Query values are not automatically numbers or booleans.
- With a Zod schema, the runtime awaits validation and passes the parsed/transformed value. Type arguments according to the schema output, e.g. `z.infer<typeof Schema>`.
- With any parameter decorators, decorate every declared argument. The runtime supplies only those values, without an extra context argument.
- Arguments are resolved in index order and the first invalid one decides the response: 400 `VALIDATION_ERROR` with Zod `path` and `code` in `details` (401 for `@Auth`).
- Since 1.1.0, `spira.create({ validation: { exposeMessages: true } })` also adds the source, the `@Query`/`@Param` name and the schema message to each detail. Enable it only when the schema messages are public.
- With no parameter decorators, the method receives `SpiraContext` as its sole argument. Use this mode when manual response control is needed; there is no `@Ctx()`. To read auth data next to other arguments, use `@Auth`.

Return the response value from the controller. Promises are awaited; a non-undefined result becomes `ctx.body`. Returning undefined preserves an explicitly written context response. Koa determines default statuses, including 204 for null; set status/headers through context when the endpoint requires it.

## Middleware and errors

A middleware is a function or, since 1.2.0, a class.

- **Function:** app and module `middlewares` take factories `() => Middleware`; `@Controller({ path, middlewares })` takes direct functions `(ctx, next)`. Do not confuse these signatures.
- **Class:** a class with `@Injectable()` and a `use(ctx, next)` method, described by the exported `SpiraMiddleware` interface. Pass the class itself, with no factory or `new`, in any of the three lists. `spira.create` builds it with the app container, so it receives constructor dependencies and shares one instance per class and app with controllers and services. Prefer this over building repositories or services by hand inside a middleware. Like any shared instance, it must not keep request data in its fields: use `ctx.auth` or `ctx.state`.
- Spira treats a middleware as a class when it has `@Injectable()` or a `use` method on its prototype. A class with `use` but no `@Injectable()` (`[NotInjectable]`), an injectable class without `use` (`[InvalidMiddleware]`), and cycles or invalid metadata in its dependencies stop `spira.create`.

Entry order: Spira error boundary, body parser, app middleware, module middleware, controller middleware, argument validation, controller method. Within each level, functions and classes run in array order. Respect Koa's `await next()` onion flow. Module middleware applies only to matching module routes. Route-level middleware (`@Get({ path, middlewares })`) is not in 1.3.0; do not use it unless the consumer's installed version documents it.

Authentication belongs to application middleware. Populate `ctx.auth` there; Spira does not verify JWTs for you. Controllers read it with `@Auth(schema)`. Keep authorization at the appropriate module or controller boundary, as an injectable middleware class when it needs a repository.

Throw `new AppError({ code, status, message, details? })` for expected failures. Status must be an integer from 400 to 599. Message/details are public: never include credentials, raw database errors or sensitive request payloads. `HTTP_ERRORS[409]` provides a semantic code; business codes are also supported. The global boundary formats errors as `{ error: { code, message, details? } }`. Unexpected failures produce a generic 500 and are logged through the app error event / configured `onError`. Avoid repetitive controller try/catch blocks that swallow failures.

Read [the example](references/example.ts) when creating a module or explaining the composition flow.

## Verify the requested change

Use the repository's actual scripts. For the framework, the current checks are `npm exec -- prettier --check .`, `npm run typecheck`, `npm test -- --runInBand`, and `npm run build`; do not edit generated dist files. A consumer may use a different runner.

Framework changes branch from `dev` and their PRs target `dev`. Releases are automatic: semantic-release publishes `@froggydev/spira` when `dev` reaches `main`, computing the version from the Conventional Commits that land on `main`. Do not edit `version` in `package.json` or create `v*` tags by hand. If a release PR is squash-merged, its squash subject must be a releasable `feat:`/`fix:` message. A subject such as `Release: Spira 1.3.0` publishes nothing. A squash also leaves `main` with commits `dev` lacks, so the next `dev` → `main` PR needs `main` merged into a release branch first.

For HTTP behavior, exercise a request through the app, including the relevant invalid-input or authorization case. Confirm validation prevents controller execution and that middleware does not affect another module when isolation changes. For DI changes, check reuse, app isolation and cycles as relevant. Keep tests focused on the change rather than copying the entire framework suite.

When teaching, start from the user's code and explain one mechanism at a time. Provide a full implementation when requested; avoid replacing a learning exercise with unsolicited abstractions.
