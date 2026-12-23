---
name: provide-layers-at-the-root
subject: Code that needs a service or resource provided by a `ZLayer`.
requirement: >-
  Declare what an effect needs in its type (`ZIO[OrderService & Server, E, A]`)
  or as a constructor parameter of the service that uses it, and let the
  composition root (`App`) `.provide` it once. Expose each implementation as a
  `ZLayer` on its companion (`val live`), built with `ZLayer.fromFunction` or
  `ZLayer.derive` when the constructor says everything. Do not call `.provide`,
  `.provideLayer` or `ZIO.service` inside business code or helpers to fetch a
  dependency the caller could have passed.
applicability: >-
  Tests provide their layers at the spec (`.provide(...)` on the suite or the
  test). `provideSome` to scope a resource to one request (a transaction, a
  span) is not wiring.
purpose: >-
  The dependency graph is visible in one place and in the types, a missing
  dependency is a compile error at the root, and a test swaps an
  implementation without touching the code that uses it.
---
```diff
- def run = Server.serve(routes).provide(Server.default, OrderService.live, ...) // inside ApiServer
+ val serve: ZIO[Server & Controllers, Nothing, Nothing] = ...                  // ApiServer
+ ApiServer.serve.provide(Server.live, Controllers.live, OrderService.live, ...) // App
```
